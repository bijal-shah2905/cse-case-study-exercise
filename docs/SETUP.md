# Setup log

The one-time setup steps for this exercise, plus the build history: what broke on the
way to the first working run and how each problem was fixed. No secret values are
written here, only which secrets exist and where.

## 1. Repo

Private repo under the `bijal-shah2905` GitHub account, created from the exercise
repository so the original brief, specs and starter assets are kept intact (the brief
now lives in `docs/EXERCISE-BRIEF.md`):

```
https://github.com/bijal-shah2905/cse-case-study-exercise
```

## 2. Postman Enterprise trial

The pre-built actions use features gated behind an Enterprise plan, and service
accounts only exist on Enterprise. Steps:

1. Logged into the Postman web app for the team used for this exercise.
2. From the team dashboard, used the Enterprise Trial banner to start a 7-day Enterprise
   trial (self-serve, no sales call needed).
3. Confirmed active via the "Enterprise Trial" badge in the top nav.

## 3. Postman service account and API key

The token-minting action rejects personal API keys (see the build history below), so the
key comes from a **service account**, not a person:

1. Profile > team settings > **Service accounts** > **Create Service Account**, role
   **Developer** (can create workspaces).
2. Assigned the account to the team.
3. **Generate API Key**, copied immediately (shown once only, starts with `PMAK-`).

## 4. GitHub Actions secrets

Set on the repo (values never committed anywhere, only the names):

| Secret | Source | Used by |
|---|---|---|
| `POSTMAN_API_KEY` | the service-account key from step 3 | onboarding workflow, `ci.yml` |
| `GH_WORKFLOW_PAT` | a GitHub token allowed to write `.github/workflows/` | onboarding workflow (`gh-fallback-token`) |

Recommended token for `GH_WORKFLOW_PAT`: a **fine-grained** personal access token limited
to this one repository, with **Contents: Read and write** and **Workflows: Read and
write**. A classic token with `repo` + `workflow` scopes also works, but reaches every
repo on the account.

Not yet set (only needed by `postman-preview-gc.yml`, see `docs/FINDINGS.md` section 13):
the `POSTMAN_ACCESS_TOKEN` secret and the `POSTMAN_WORKSPACE_ID` repo variable (the
workspace ID recorded in `.postman/resources.yaml`).

## 5. First run in this repo

Run: https://github.com/bijal-shah2905/cse-case-study-exercise/actions/runs/50130923339

- Started manually (`workflow_dispatch`) on 2026-12-17 at 18:50:55Z; succeeded in
  1 min 15 s.
- Created the `payment-refund-api` workspace, the spec in Spec Hub, 3 collections
  (baseline / `[Smoke]` / `[Contract]`), 4 environments (prod/uat/qa/dev), a mock server
  and a monitor. Every ID is recorded in `.postman/resources.yaml`.
- Pushed 2 commits back to the repo (138 files): `postman/collections/`,
  `postman/environments/`, `postman/globals/`, `postman/exports/`, `.postman/`,
  `.github/workflows/ci.yml` and `.github/workflows/postman-preview-gc.yml`.
- Flagged the spec's own `full_refund` example on its own (annotation
  `SOURCE_AUTHORED_EXAMPLE_SCHEMA_MISMATCH` on `POST /refunds`): the example sends
  `amount: null`, which violates the schema. Non-fatal; bootstrap skips that one example.
- The run's push started `ci.yml` automatically at 18:51:41Z. Every request failed with
  `getaddrinfo ENOTFOUND api.payments.example.com`, the spec's placeholder domain. Expected;
  see `docs/FINDINGS.md` section 6.

## Build history: problems hit on the way to the first working run

The workflow in this repo already contains every fix below. They're recorded because each
one is a problem a customer team would hit too.

### Private repo: the spec URL returned 404

The action's `spec-url` input does a plain unauthenticated fetch at runtime.
`raw.githubusercontent.com` returns 404 for private repos without an auth header the action
has no way to supply, so the "use the raw GitHub URL" approach the exercise README suggests
silently breaks for a private repo. Confirmed by comparing an unauthenticated raw fetch
(404) against the same URL with a token (200).

Fix: `spec-path: specs/payment-refund-api-openapi.yaml` instead of `spec-url`. `spec-path`
reads the file already checked out on the runner, so there's no network fetch and no
private-repo visibility issue.

Also read `postman-resolve-service-token-action`'s own README before wiring it in, rather
than guessing its output names. Confirmed:
- its access-token output is named `token` (not `access-token`)
- it also has a separate `team-id` output
- the step needs an explicit `id:` so later steps can reference `steps.<id>.outputs.token`

### A personal API key was rejected

The first attempt used a key generated from a personal account. Token minting failed:

```
POST https://api.getpostman.com/service-account-tokens -> 401
"Personal API key detected, cannot mint a service-account access token."
```

Fix: a key from a Postman **service account** (step 3 above).

### GitHub refused the push of `ci.yml`

With a valid key, bootstrap ran and generated collections, then `repo-sync` failed at
commit-and-push:

```
! [remote rejected] HEAD -> main (refusing to allow a GitHub App to create or update
  workflow .github/workflows/ci.yml without `workflows` permission)
```

This is a hardcoded GitHub restriction, not something the job's own `permissions:` block
can fix: the default `GITHUB_TOKEN` can never create or modify files under
`.github/workflows/`. It needs a token with workflow write access. The action's own input
for exactly this is `gh-fallback-token`.

Fix: the `GH_WORKFLOW_PAT` secret passed as `gh-fallback-token`, leaving `github-token` as
the default `GITHUB_TOKEN` for the routine commits it can already do.

### `environments-json` alone left `baseUrl` empty

After the first successful run, the test results showed every request failing with
`Invalid URI "http:///refunds/rfnd_abc123def456/status"`: an empty host, because every
environment's `baseUrl` was `""`.

Root cause, confirmed by reading `postman-api-onboarding-action`'s `action.yml`:
`environments-json` only names the environments to create. A separate input,
`env-runtime-urls-json`, maps each environment to its base URL.

Fix: added `env-runtime-urls-json`, mapping each environment to the matching server URL
already declared in the spec's own `servers:` list:

```yaml
env-runtime-urls-json: >-
  {"prod":"https://api.payments.example.com/v2","uat":"https://api-uat.payments.example.com/v2","qa":"https://api-qa.payments.example.com/v2","dev":"https://api-dev.payments.example.com/v2"}
```

These are the spec's own example.com placeholder domains, not a real backend. So the
expected outcome is a DNS failure (`ENOTFOUND`), not a malformed URI. That's the correct
kind of failure: `baseUrl` is wired up properly, and the only thing stopping a real pass is
that the spec has no live server behind it. Verified in this repo:
`postman/environments/prod.postman_environment.json` has
`baseUrl: https://api.payments.example.com/v2`.

## Notes and gotchas

- The exercise README names 3 upstream actions (`postman-api-onboarding-action`,
  `postman-bootstrap-action`, `postman-repo-sync-action`). A 4th,
  `postman-resolve-service-token-action`, is required to mint the access token first. It's
  only discoverable by reading the onboarding action's own README.
- `starter-assets/actions/onboard-service/action.yml` has a real bug: it wires
  `spec-url: ${{ inputs.spec-path }}` instead of `inputs.spec-url`. The starter asset is
  bypassed entirely; the workflow calls `postman-api-onboarding-action@v3` directly.
- Installing the Postman CLI: `brew install postman/tap/postman-cli` does **not** work (the
  tap doesn't exist). Use `curl -o- "https://dl-cli.pstmn.io/install/unix.sh" | sh`.
