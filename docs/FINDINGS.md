# Findings, bugs, and open questions

Everything below was discovered by actually reading the generated files, the real workflow
run history, and (where noted) the action's own bundled source code - not assumed from
documentation alone. Kept separate from `docs/SETUP.md`, which is the chronological
"what we did, in order" log. This file is the "what we found out about how it actually
behaves" log, including the two real bugs we fixed.

## 1. Credentials and config, clarified

- **`postman-region`** only accepts two values, confirmed from the action's own
  `action.yml`: `us` (default, `https://api.getpostman.com`) or `eu`
  (`https://api.eu.postman.com`). It's tied to whether the *target Postman team* has EU
  data residency enabled, not to our own location. `us` is correct for our team.
- **`postman-access-token` needs no GitHub secret.** It's `steps.postman_token.outputs.token`
  - a fresh, short-lived token minted on every single run by
  `postman-resolve-service-token-action`, using the `POSTMAN_API_KEY` secret (the
  service-account PMAK) as input. It only exists in that one job's memory.
- The generated `postman-preview-gc.yml` also expects a `POSTMAN_ACCESS_TOKEN` secret (a
  static token from a manual `postman login`). It is **only referenced by that cleanup
  job**, not by the main onboarding workflow or `ci.yml`, and it is not set in this repo
  yet. Any token used here should be treated like a password and rotated if it is ever
  exposed.
- The `CI` environment variable (`"false"` by default in every generated environment) is
  **never read by either generated test script** - confirmed by grepping both the Smoke
  and Contract collection scripts for literal `"CI"` references: zero hits. It's a
  conventional placeholder (same idea as Node's `process.env.CI`) that nothing currently
  branches on. Not a bug, just dead config today.
- The `postman/environments/*.json` files are safe to track in git **today** because every
  variable in them is Postman's plain `"type": "default"`, not `"type": "secret"` - none
  of them are sensitive right now (`baseUrl`, `CI`, `RESPONSE_TIME_THRESHOLD`). The rule
  going forward: before adding any real credential to a synced environment, mark it
  `"type": "secret"` in the Postman UI first, and verify (don't assume) that the next sync
  blanks its value in the committed file rather than writing it in plaintext.

## 2. Mock server path-matching gotcha

`https://<mock-id>.mock.pstmn.io/health` returns
`mockRequestNotFoundError`. The fix: call `/v2/health` instead. Reason, confirmed by
reading the baseline collection's own definition file: every request is stored as a
templated URL (`{{baseUrl}}/health`), and the mock engine resolves `{{baseUrl}}` using the
**collection's own built-in variable** (`{'baseUrl': 'https://api.payments.example.com/v2'}`),
not the mock's hostname and not whatever environment happens to be selected. So every mock
call needs the `/v2` prefix the spec's server URL carries - confirmed working for both
`/v2/health` and `/v2/refunds` (HTTP 200 on both after adding the prefix).

## 3. `ci.yml` does not sync anything, in either direction

Confirmed by reading the file: it only looks up collection/environment UIDs from
`.postman/resources.yaml` (a git-tracked file) and runs `postman collection run` against
whatever currently exists live in the cloud. It never reads the spec, never writes
anything back to git, never pushes anything to Postman. **The only thing that ever syncs
is `postman-repo-sync-action`**, bundled inside `postman-api-onboarding-action`, and that
only runs when someone manually triggers `onboard-payment-refund-api.yml`
(`workflow_dispatch`) - not on every push, not on a schedule.

**Real consequence:** if the spec changes in git but nobody re-triggers the onboarding
workflow, `ci.yml` keeps running forever against stale cloud collections (it never looks at
the spec). If someone edits a collection by hand in the Postman app, `ci.yml` picks that up
immediately (it always reads live cloud state) but that edit never flows back into git -
the repo silently disagrees with what's actually running in CI, with nothing to flag it.

**Possible enhancement, not yet implemented:** trigger the sync step itself (not just the
test step) on `push`/`pull_request` for changes under `specs/**`, so a spec change
auto-syncs before `ci.yml` tests it, instead of relying on a human to remember to
re-trigger the onboarding workflow.

## 4. Feature-branch preview collections - mechanism confirmed, currently inert for us

Verified directly in the action's real bundled source (`dist/action.cjs`, not just its
README): gated entirely behind one input, `branch-strategy` (default `legacy`; other
values `publish-gate`, `preview`). **We never set this**, so the creation half of this
feature is completely inert - `postman-preview-gc.yml` got generated anyway (gated on a
separate `generate-ci-workflow` flag), which is why we have a cleanup job with nothing to
clean up.

If `branch-strategy: preview` were set: on a non-canonical branch (not `main`, not matching
a configured `channels` pattern, not a forked-repo PR), the tool creates a separate cloud
collection named `<project-name> @<branch-slug>` (sanitized branch name, 30-char cap, 6-char
hash suffix if truncated) - git state on that branch pushed up to a new cloud object,
direction is still git -> cloud only. Preview runs explicitly disable environment creation
and all git-file writes. Retention: 30-day sliding TTL, refreshed per successful preview
sync; cleaned up by the GC job on branch delete, PR close, or its daily 2am sweep.
Turning this on for real would also need a `pull_request: [opened, synchronize]` trigger on
a workflow that runs the onboarding/repo-sync action - `ci.yml` alone never creates
anything.

## 5. Reverse sync (Postman cloud -> git) does not exist - confirmed in code, not just docs

Searched the entire bundled source (133k+ lines) for any code path that reads a live
collection from the Postman API and writes that content into a git-tracked file: none
found. All 12 `writeFileSync` call sites write locally-derived content only (metadata,
generated workflow templates, placeholder files). Direction is git/spec -> cloud, full stop.

**Consequence for a collection created by hand in the Postman app** (not generated from our
spec): it has no entry in `.postman/workflows.yaml` or `.postman/resources.yaml`, so the
sync tool has no reason to ever look at it - running `postman-repo-sync-action` again will
not pull it down into git. It also will not be deleted: the only deletion logic anywhere in
this pipeline is the preview-GC job, and its own job summary states its rule outright -
"Marker-guarded deletion only - strangers (no marker) are never deleted." A manually
created collection was never stamped with that marker, so it's explicitly classified as a
stranger and left alone. **Net effect: it becomes permanent, silent clutter in the
workspace** - not broken, just invisible to every piece of automation here, until a human
deletes it directly in the Postman app.

**Confirmed empirically, not just predicted from code:** manually created a throwaway
"feature branch collection" in the workspace specifically to test this. It's still there,
completely untouched, after 5+ onboarding reruns since (`postman collection list --workspace
<workspace-id>` still shows it alongside the 3 real collections, unchanged). It was never
synced to git, never renamed, never picked up by anything - exactly as the code predicted.

## 6. What actually happens on rerun

- **Resource identity is stable across reruns** - confirmed across 4 real runs: the
  workspace ID and all 3 collection IDs and 4 environment IDs never changed.
  `resources.yaml` is read first and existing cloud objects are reused, not recreated.
- **Open question, flagged honestly rather than guessed at:** `.postman/
  local-openapi-artifact-manifest.json` and `.postman/bootstrap-openapi-operation-ledger.json`
  were written exactly once, on the very first successful run, and were never rewritten on
  the second successful run even though that run genuinely changed other files
  (environment `baseUrl` values, several example files). This suggests they're one-time
  "fresh bootstrap" artifacts rather than an ongoing per-run digest-check cache we could
  fully explain from local evidence alone.
- **`ci.yml` self-triggers the instant it's created** - confirmed by timestamps in this
  repo: the onboarding run started at `18:50:55Z` and pushed its generated files; `ci.yml`'s
  own first-ever run fired via `push` at `18:51:41Z`, before the onboarding run had even
  finished its export step. This works because the commit was pushed using
  `GH_WORKFLOW_PAT` (a real PAT, needed anyway to get around GitHub's hardcoded
  `.github/workflows/` write restriction on the default token) - GitHub only suppresses
  workflow-triggers-workflow for the ephemeral default `GITHUB_TOKEN`, not for PAT-authored
  pushes.
- **`ci.yml` fails on every run**, push and scheduled alike, with the same cause: `GET https://api.payments.example.com/v2/... [errored]` /
  `getaddrinfo ENOTFOUND`. This is the spec's fictional placeholder domain having no real
  server behind it - expected, not a rerun regression, and not fixable from our side.
  Marked the Smoke/Contract steps `continue-on-error: true` so this doesn't sit as a
  permanent red X on a repo with no live backend to fix it against - the comment in
  `ci.yml` itself says so, and explicitly flags that this should come back OFF the moment
  there's a real backend behind the spec, since failing the build is the actual point of
  this job once that exists.

## 7. Idempotency-Key - spec gap, not a pipeline bug

Grepped the spec for `Idempotency-Key`: not declared anywhere, including on
`POST /refunds` (a real-money-moving mutation, where a client retry after a timeout could
create a duplicate refund without one). The Contract collection's generic 37-check script
does include an "Idempotency-Key handling" assertion category, but it's spec-conditional -
it only activates for an operation if the spec declares that header. Since this spec never
does, the check is dormant everywhere, not passing or failing. This is a spec-quality gap
for the backend/API team to own (same category as the `amount: null` example bug found
earlier) - the Contract suite is already capable of validating it the moment the spec adds
the header.

## 8. `monitor-cron` only applies when a monitor is first created, not on rediscovery

Set `monitor-cron: "0 */6 * * *"` on a rerun, expecting it to turn on the already-existing,
already-disabled Smoke monitor from the first run. It didn't - confirmed directly with
`postman monitor get <id>` after the run: still `State: Paused`, `Schedule: On demand`.

Root cause, confirmed in `postman-repo-sync-action`'s real source: when the action finds an
existing monitor for the same collection+environment (`findMonitorByCollection` succeeds -
our exact case, logged as "Discovered existing monitor..."), it just reuses that monitor's
ID and moves on. `effectiveCron` (built from the `monitor-cron` input) is only ever passed
into `createMonitor(...)` (a brand-new monitor) or a narrow "replace a stale monitor bound
to a different collection" rebind path - never into an update call against a monitor that
was simply discovered and reused. So **`monitor-cron` is a create-time-only setting**: it
has no effect on a rerun against a monitor that already exists, however many times you
change it in the workflow file.

This is the same shape of lesson as `generate-ci-workflow`/the manifest+ledger files from
section 6 - this tool is generally "bootstrap-and-leave-alone," not continuously
reconciling every input to the latest desired state on every run. Worth stating plainly as
an operating-model characteristic, not a one-off quirk: changing an input in this workflow
does not guarantee it's re-applied to an asset that already exists.

Fixed directly against the real monitor, using the already-authenticated local Postman CLI
(no raw key needed - it was already logged in from setup):
```
postman monitor update <monitor-id> --schedule "0 */6 * * *" --timezone UTC
postman monitor resume <monitor-id>
```
Setting `--schedule` alone was not sufficient either - the monitor stayed `active: false`
until explicitly resumed; pause/active is a separate flag from having a schedule at all.
Confirmed after both calls: `State: Active`, `Schedule: 0 */6 * * * (UTC)`, next run
scheduled. `Health: Unhealthy` is expected - same fictional backend as everywhere else in
this pipeline.

**In this repo**, `monitor-cron` was already set on the very first run, so the monitor was
created with its schedule. Because pause/active is a separate flag, check it once with
`postman monitor get <monitor-id>` and run `postman monitor resume <monitor-id>` if it shows
`Paused`.

## 9. `postman spec lint` catches a different class of issue than the bugs we found by hand

Ran the Postman CLI's `postman spec lint` against both `payment-refund-api-openapi.yaml`
and `claims-processing-api-openapi.yaml` to see whether a cheap, automated pre-flight check
would have caught the issues we found manually.

- **`payment-refund-api`**: 11 warnings, all one category - "A schema property should have
  a `$ref` referencing a reusable schema" (inline schemas instead of shared components).
  **It did not flag the `amount: null` example-vs-schema mismatch at all.**
- **`claims-processing-api`**: 17 warnings - the same `$ref` category, plus a new one not
  seen on the other spec: "Operation should return a 5xx HTTP status code," flagged on both
  `POST`/`GET /claims/{claimId}/settlement` and `/health`. Concretely: the one operation
  that actually moves money never documents what a server error looks like for callers.

**The honest conclusion, not an oversell:** `spec lint` is a governance/style linter
(reusability conventions, missing standard response codes) - a genuinely different,
additive check from the semantic bug we found by hand (an example violating its own
schema's `minimum` constraint), which lint never caught on either spec. A real onboarding
pattern for ~50 services needs both: automated lint as a cheap, consistent pre-flight gate,
and a human spec review step for the business-logic class of issues lint structurally
cannot see. Neither one alone is sufficient.

## 10. The onboarding tooling already has real multi-provider support - but it's uneven

Checked whether `postman-repo-sync-action` has any native GitLab-CI awareness, since
`claims-processing-api`'s spec explicitly states it deploys via GitLab CI, not GitHub
Actions. Grepped the same cached bundle used for every other code-level finding in this
file. Found more than expected, and then a real limit:

- There's a genuine, documented `git-provider` input (`'github', 'gitlab', 'bitbucket',
  'azure-devops'`), auto-detected from CI environment variables when left unset
  (`GITLAB_CI`, `CI_PROJECT_PATH`, `CI_COMMIT_REF_NAME` specifically for GitLab). The
  asset-creation half (bootstrap + repo-sync: workspace, Spec Hub, collections,
  environments, mock, monitor) only ever talks to the Postman API, so it would run
  correctly as-is from inside a GitLab CI job with zero code changes.
- But traced `renderCiWorkflow()` all the way through: it has exactly one special case -
  `if (inputs.provider === "azure-devops")`, which calls a genuinely separate function
  (`buildAdoCiWorkflowLines`) that emits real Azure Pipelines YAML. **Every other
  provider, GitLab included, falls straight through to the same plain
  GitHub-Actions-flavored template**, regardless of what `git-provider` is set to. Running
  this from a GitLab pipeline with `generate-ci-workflow` left on would write literal
  `on:`/`uses:`/`steps:` GitHub Actions syntax into the repo - syntax GitLab cannot execute.

**Conclusion:** Azure DevOps got real, native CI-template support; GitLab didn't, despite
the tool clearly being aware GitLab exists as a git host. The correct adaptation for a
GitLab customer: set `generate-ci-workflow: false` (same lever as section 6) and hand-write
a small `.gitlab-ci.yml` running the exact same two commands our own `ci.yml` already runs
(`postman login --with-api-key`, `postman collection run`) in GitLab's `stages:`/`script:`
shape instead. The actual test-execution logic transfers unchanged; only the thin YAML
envelope around it needs rewriting per provider.

## 11. API Catalog is unavailable on the Enterprise trial - not a UI-location problem

A run annotation warned: `system-env-map-json is empty while environment-sync-enabled is
true... Catalog system-environment filters (Prod/Stage/Dev) hide services until Postman
environments are associated.` Went looking for that Catalog filter in the Postman app to
wire it up and couldn't find it anywhere - turned out that was the wrong thing to chase.

Checked Postman's own Enterprise Trial FAQ directly: *"Some Enterprise capabilities aren't
available during the trial, including: API Catalog... available after upgrading to a paid
Enterprise plan."* **API Catalog is switched off entirely for the whole 7-day trial, by
design** - there's no setup or permission that makes it appear; it simply doesn't exist on
this account tier yet, regardless of what `system-env-map-json` is set to.

Also corrected two assumptions made while chasing this (from official docs, not guessed):
- It's not a per-workspace item - the docs describe it as reached from the global **Home**
  icon, a team/org-level surface, not something that would ever show up in a workspace's
  own sidebar (Collections/Environments/Specs/Mocks).
- There's no literal Prod/Stage/Dev button - the real control is a *system environment*
  selector, and a service's detail page has separate Overview/Development/Test/Production
  tabs. The "Prod/Stage/Dev" wording in the run annotation was a simplification of a more
  nuanced UI we can't currently open anyway.
- `system-env-map-json` itself isn't in Postman's official docs at all - only in
  third-party package mirrors - so even its exact admin-configuration path (where the
  "system environment ID" it expects actually comes from) is unverified.

**Practical conclusion:** this isn't something to fix or demo in this engagement - it's a
Day-90-and-beyond governance capability that requires the customer to be on a paid
Enterprise plan, not something a pilot on a trial can prove out. Worth stating exactly that
way rather than pretending it's solvable here: honest documentation of an account-tier
limitation is a stronger answer than a workaround that doesn't actually work.

## 12. Four spec-drift categories that generalize beyond any one service

Not a formal analysis of the third spec (`loan-origination-api`) - the exercise only
requires one working build plus one adaptation analysis, and that remains
`claims-processing-api` (see `docs/ADAPTATION-ANALYSIS.md`). But briefly reviewing it
surfaced four gaps worth generalizing, because none of them are facts specific to that one
spec - they're categories any of the ~50 services in a real rollout could hit:

1. **Auth declared in prose, never in `securitySchemes`.** `loan-origination-api`'s
   description states *"Service-to-service: mTLS (mutual TLS)"*, but grepping the file
   confirms no `mutualTLS` scheme (or equivalent) exists anywhere in `components
   .securitySchemes` or `security:`. Since our pipeline's environment/auth handling is
   driven entirely by parsing those fields, it would have zero visibility into the mTLS
   requirement - discoverable only by a human reading the free text. This is sharper than
   it first looks: even once known, **a Postman mock server cannot simulate mTLS at all**
   - it terminates TLS itself with its own certificate and has no mechanism to demand or
   validate a client certificate the way a real mTLS backend would. A bearer token is just
   a header value and trivial to fake for mock purposes; mTLS has no equivalent fake. The
   mock for a spec like this would be measurably less faithful to reality than for a
   plain-bearer-token spec, not just missing some config.

2. **Async (`202`-style) workflows the generated Contract suite cannot validate.**
   `loan-origination-api`'s `POST /applications` *"triggers async underwriting
   evaluation"* and `POST .../underwriting` returns `202 Accepted` - the real decision
   only appears later via a separate `GET`. The Contract script's entire model is
   single-request-response: it asserts things about the one response just received, with
   no way to express "wait, then poll a different endpoint, then check it changed." This is
   a different kind of gap from the business-rule-in-prose category already documented in
   section 7 - that one is about logic a schema can't express; this one is about an entire
   testing *shape* (synchronous single-call assertions) not fitting an asynchronous
   workflow at all.

3. **Missing examples on non-trivial request fields silently produce empty generated
   tests.** `loan-origination-api`'s `POST /applications/{applicationId}/documents`
   (`multipart/form-data`, a binary `file` field) has no `examples:` block anywhere -
   unlike the JSON endpoints in the same spec, which do. Since bootstrap generates baseline
   examples primarily from the spec's own documented examples, this endpoint would onboard
   with a request that's structurally present but practically empty - nothing flags this as
   a gap, including `postman spec lint`, which doesn't have a rule for "no example
   provided."

4. **Dependencies named but never contracted.** `loan-origination-api`'s `/health` schema
   explicitly names a `creditBureau` dependency, but nothing about that integration's data
   shape appears anywhere in the spec. Permanently outside the reach of spec-driven
   automation - it requires a human-maintained note from whoever owns that integration, not
   something onboarding tooling can ever infer.

See `docs/ADAPTATION-ANALYSIS.md`'s "Beyond this one service" section for the concrete,
scriptable triage checklist proposed to catch all four categories automatically across a
50-service rollout, rather than relying on finding them by hand each time.

## 13. Two real bugs found in `postman-preview-gc.yml`'s first scheduled run - both fixed

In the original build, this job's first scheduled run (the daily 2am cron) failed for two
unrelated reasons:

1. **`POSTMAN_WORKSPACE_ID` repo variable was never set** - confirmed empty in the job's
   own env dump. Fix: set the `POSTMAN_WORKSPACE_ID` repo variable to the workspace ID
   recorded in `.postman/resources.yaml` (in this repo, `3caccb89-6ec0-4322-8d13-968a3c924c2f`).
   The job also needs the `POSTMAN_ACCESS_TOKEN` secret (section 1).

2. **Upstream npm packaging bug, independent of anything we configured:**
   `npx @postman-cs/onboarding-repo-sync gc` (unpinned, resolves to whatever `latest` is)
   failed with `npm error 404 Not Found - @postman/fs-utils@0.3.1`. Checked directly
   against the public npm registry: `@postman/fs-utils` does not exist there at all (404,
   zero published versions, any version) - yet `@postman-cs/onboarding-repo-sync`'s own
   published `package.json` hard-depends on it. Checked every published version of that
   package: the dependency was introduced starting at `3.0.0` (currently `3.0.3`, the
   `latest` tag); every `2.x` release (`2.9.3` through `2.11.2`) has no such dependency.
   Downloaded `2.11.2`'s real tarball and confirmed its `dist/cli.cjs` still exposes the
   same `gc` subcommand with the same `--branch`/`--workspace-id`/`--repo-url` flags, so
   it's a safe, behavior-equivalent pin, not a workaround that changes what the command
   does. Fixed: pinned the two `npx` calls in `postman-preview-gc.yml` to
   `@postman-cs/onboarding-repo-sync@2.11.2`.

   This is a genuine defect in Postman's own published package, worth reporting upstream;
   our pin is a mitigation, not a real fix, and should be revisited (unpinned back to
   `latest`) once Postman either publishes the missing `fs-utils` package or removes the
   dependency in a later `3.x` release.

   **This drift risk was real, and it happened.** The very next onboarding rerun (adding
   the JSON-export step below) silently reverted *both* this pin and the `ci.yml`
   `continue-on-error` fix below, back to the tool's own generated template, with no
   warning. Confirmed in `postman-repo-sync-action`'s real source
   (`dist/action.cjs`, `commitAndPushGeneratedFiles`): whenever its `generate-ci-workflow`
   input is true (the default), it unconditionally `writeFileSync`s both `ci.yml` and
   `postman-preview-gc.yml` from fresh templates and stages them for commit, regardless of
   whatever is already on disk - there is no diff check, no sentinel/marker comment, no
   read-before-write. The one thing confirmed to stop this: setting
   `generate-ci-workflow: false` on the onboarding action once both files already exist -
   with it false, neither file is written, staged, or committed at all (confirmed in code,
   not just the docstring). In this repo, `onboard-payment-refund-api.yml` sets
   `generate-ci-workflow: false`, and both fixes (the `2.11.2` pin and
   `continue-on-error`) are applied. **Operational
   rule going forward: the moment you hand-edit a generated workflow file, flip
   `generate-ci-workflow` to `false` in the same commit, or the next run will silently
   discard your edit.**
