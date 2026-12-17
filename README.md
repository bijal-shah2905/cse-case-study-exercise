# From Spec to Self-Serve: Postman CSE case study

A working GitHub Actions workflow that onboards an OpenAPI spec into Postman end to end,
proven on the **Payment Refund API**, plus a documented adaptation analysis for the
**Claims Processing API** (GitLab CI) and a plan to scale the pattern to ~50 services.

The original exercise brief is kept in [`docs/EXERCISE-BRIEF.md`](docs/EXERCISE-BRIEF.md).

| Deliverable | Where |
|---|---|
| Working workflow (1 service, real workspace) | [`.github/workflows/onboard-payment-refund-api.yml`](.github/workflows/onboard-payment-refund-api.yml) |
| Successful run | [Actions run 50130923339](https://github.com/bijal-shah2905/cse-case-study-exercise/actions/runs/50130923339) |
| Collections as JSON exports | [`postman/exports/`](postman/exports/) |
| Collections and environments (repo-sync format) | [`postman/collections/`](postman/collections/), [`postman/environments/`](postman/environments/) |
| Continuous test pipeline | [`.github/workflows/ci.yml`](.github/workflows/ci.yml) |
| Adaptation analysis (2nd spec) | [`docs/ADAPTATION-ANALYSIS.md`](docs/ADAPTATION-ANALYSIS.md) |
| Findings, bugs and open questions | [`docs/FINDINGS.md`](docs/FINDINGS.md) |
| Trade-offs | [`docs/TRADE-OFFS.md`](docs/TRADE-OFFS.md) |
| Setup log and build history | [`docs/SETUP.md`](docs/SETUP.md) |
| Presentation | Exported separately as PDF/PPTX |

---

## 1. How I built it

**Choice of service.** `payment-refund-api` (Lambda / API Gateway, GitHub Actions): the
customer's most common pattern, and a money-moving API where contract testing matters.

**Workflow** (`workflow_dispatch`, one click):

1. **Check out the repo.** The spec is read from the checkout (`spec-path`), not fetched by
   URL, so the repo can stay private.
2. **Mint a short-lived access token** with `postman-resolve-service-token-action@v2`, from
   a **service-account** API key. Personal keys are rejected by design.
3. **Onboard** with `postman-api-onboarding-action@v3`, which runs bootstrap (creates the
   Postman assets), then repo-sync (writes them back to Git), then a warning-only test run.
4. **Export** the 3 collections as classic `.postman_collection.json` files into
   `postman/exports/`, read fresh from the Postman API using the IDs in
   `.postman/resources.yaml`.

**What one run creates.** A workspace, the spec in Spec Hub, 3 collections (baseline,
`[Smoke]`, `[Contract]`), 4 environments (prod/uat/qa/dev, each with its own `baseUrl`),
a mock server, a monitor every 6 hours, and a `ci.yml` that runs Smoke then Contract on
every push, PR and every 6 hours. The first run in this repo took 1 min 15 s and committed
138 files.

**Why the starter asset wasn't used.** `starter-assets/actions/onboard-service/action.yml`
wires `spec-url: ${{ inputs.spec-path }}` (a bug) and uses older action versions. The
workflow calls `postman-api-onboarding-action@v3` directly instead.

**Problems fixed during the build** (detail in [`docs/SETUP.md`](docs/SETUP.md)):

| Problem | Fix |
|---|---|
| Spec URL returned 404 on a private repo | Read the spec from the checkout (`spec-path`) |
| Token minting rejected a personal API key | Service-account key |
| GitHub refused the push of `ci.yml` | Token with workflow write access as `gh-fallback-token` |
| Every request hit `http:///refunds` | `env-runtime-urls-json` maps each environment to its URL |
| Reruns overwrote hand edits to `ci.yml` | `generate-ci-workflow: false` after the first run |

## 2. What's universal vs what changes per service

| Universal (build once) | Per service (inputs only) | Needs people (by design) |
|---|---|---|
| The workflow: mint token, onboard, export | `project-name`, `spec-path` | Business-rule tests |
| The `ci.yml` test job (Smoke, then Contract) | Environment names and base URLs | Async / polling flows |
| `.postman/resources.yaml` receipt and folder layout | Auth type and test credentials | Spec ownership and review |
| Pinned tool versions, operating rules | CI provider (GitHub or GitLab) | Services with no spec yet |
| Spec lint as a pre-flight gate | mTLS certificates, if any | Catalog governance |

In this workflow, only `project-name`, `spec-path`, `environments-json` and
`env-runtime-urls-json` are specific to Payments. For Claims on GitLab, the Postman-side
assets transfer unchanged; only the thin CI envelope changes (a small `.gitlab-ci.yml`
running the same two Postman CLI commands). See
[`docs/ADAPTATION-ANALYSIS.md`](docs/ADAPTATION-ANALYSIS.md).

## 3. What the generated checks infer from the spec vs what needs service knowledge

**Inferred automatically, on every onboarding run:**
- **Smoke (3 checks per request):** status is 2xx/3xx, body isn't empty, response time is
  under `RESPONSE_TIME_THRESHOLD` (2,000 ms).
- **Contract (37 checks per request):** status codes, bodies, headers and parameters
  against the spec; required credentials are sent; about 20 HTTP-standard rules (RFC 9110
  and others).
- **Spec self-consistency:** the run itself flagged the `full_refund` example sending
  `amount: null` against its own schema.

**Not inferable; needs someone who knows the service:**
- Business rules written in prose (Payments: max 5 refunds per transaction, 180-day window;
  Claims: 90-day filing window, one claim per incident).
- Multi-step and async flows (create, then poll `/status`).
- Real authentication (OAuth2 / JWT / API-key test credentials).
- Whether the spec itself is right; a missing `Idempotency-Key` header can't be tested until
  the spec declares it.

**Why it matters operationally:** a green Contract run means "matches the spec", not "the
business is safe". The generated suite is the broad safety net; a few hand-written tests
cover the rules that make money.

## 4. What the customer's platform team needs to provide

- **Postman:** an Enterprise plan (service accounts; API Catalog is not on the trial) and a
  service account per environment boundary, owned by the platform team.
- **GitHub:** a bot identity or GitHub App with workflow write access, instead of a person's
  token; secrets `POSTMAN_API_KEY` and `GH_WORKFLOW_PAT` per repo or at org level.
- **GitLab (Claims):** a project or group access token for the bot, runner access, and a
  decision on a shared `include:` template vs per-service `.gitlab-ci.yml`.
- **Environments:** reachable non-prod base URLs and test credentials for each service.
- **Network:** a route from CI runners (or Postman's monitors) to private APIs, and mTLS
  certificates where required.
- **Ownership:** a named spec owner per API team, and who rotates which keys.

## 5. How to run it

1. Add the repo secrets `POSTMAN_API_KEY` (service-account key) and `GH_WORKFLOW_PAT`
   (token with Contents and Workflows write access). See [`docs/SETUP.md`](docs/SETUP.md).
2. **Actions** > **Onboard payment-refund-api** > **Run workflow**.
3. When it finishes (about a minute), pull the repo to see the generated `postman/` and
   `.postman/` files. `ci.yml` starts on its own from the run's commit.

**To onboard another service:** copy the workflow and change `project-name`, `spec-path`,
`environments-json` and `env-runtime-urls-json`. Leave `generate-ci-workflow` at its
default (`true`) for the first run only, then set it to `false`.

## 6. Validation notes

- **Verified in this repo:** run 50130923339 succeeded; `.postman/resources.yaml` records
  the workspace, 3 collection, 4 environment and spec IDs; `prod` `baseUrl` is
  `https://api.payments.example.com/v2`; 138 files committed; the Contract export contains
  37 distinct checks and Smoke 3.
- **Verified during the original build:** 4 reruns kept every workspace, collection and
  environment ID unchanged (no duplicates); the monitor schedule only applies at creation;
  repo-sync 3.x depends on an npm package that doesn't exist (pinned to `2.11.2`). See
  [`docs/FINDINGS.md`](docs/FINDINGS.md).
- **Not proven:** a real pass. The spec's servers are placeholders, so `ci.yml` fails with
  `ENOTFOUND api.payments.example.com`. The Smoke and Contract steps are
  `continue-on-error: true` until a real backend exists; that should come off then.

## 7. Trade-offs (summary)

- `spec-path` over `spec-url`: private repo, but specs must live next to the workflow.
- `continue-on-error` in `ci.yml`: readable while there's no backend, but it hides real
  regressions until removed.
- `generate-ci-workflow: false`: hand edits survive, but upstream template improvements no
  longer arrive automatically.
- Pinned `@postman-cs/onboarding-repo-sync@2.11.2`: stable, but frozen until upstream fixes
  3.x.
- Claims chosen over Loans for the adaptation analysis: sharper GitLab contrast; Loans'
  mTLS and async patterns are noted in `FINDINGS.md` section 12 instead.

Full list with when to revisit each: [`docs/TRADE-OFFS.md`](docs/TRADE-OFFS.md).

## 8. How I used AI

I used an AI coding assistant (Claude) throughout, as the exercise encourages. What it did
and what I did:

**What AI did**
- Explained the Postman actions, their inputs and outputs, and GitHub Actions behaviour.
- Read the actions' READMEs and bundled source code to explain behaviour I then verified
  (for example `generate-ci-workflow`, `monitor-cron`, the GitLab CI template).
- Drafted the workflow file, the setup log, the findings and these docs.
- Ran CLI checks I asked for (`postman spec lint`, monitor state) and counted checks in the
  generated collections.

**What I did**
- Chose the service, the second spec for adaptation, and the scope.
- Set up the Postman trial, the service account, the GitHub secrets and the repos.
- Ran every workflow and read the actual results, not just the green tick.
- Decided what to fix, what to flag to API owners, and what to leave as a documented limit.

**Where AI was wrong and I caught it**
- It expected `monitor-cron` to turn on the existing monitor; it stayed paused until I
  checked with the CLI and resumed it.
- It sent me looking for an API Catalog filter; the Catalog isn't available on the trial.
- Its first workflow draft created environments without URLs, so every test hit
  `http:///refunds`.

**My rule:** no claim goes in these docs or the presentation unless I saw it in a run, a
file or the CLI. Where something is inferred rather than verified, the docs say so.
