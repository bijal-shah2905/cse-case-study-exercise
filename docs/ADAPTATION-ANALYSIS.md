# Adaptation analysis: claims-processing-api

This is the required second-spec analysis: not a second working build, but a documented
answer to what would change, what stays the same, and what we'd need from the customer's
platform team to onboard `claims-processing-api` using the same pattern already proven on
`payment-refund-api`. Everything below is grounded in the actual spec text and in code-level
findings from building the first service - see `docs/FINDINGS.md` for the full evidence
trail behind each claim referenced here.

## Why this spec, not the third one

The exercise provides three specs; the instructions ask for a working build on one and an
adaptation analysis on a second with "meaningfully different characteristics." Of the two
unbuilt specs, `claims-processing-api` is the sharper contrast:

| | `payment-refund-api` (built) | `loan-origination-api` | `claims-processing-api` (this analysis) |
|---|---|---|---|
| Infra | Lambda/API Gateway | ECS/ALB | Mixed Lambda/ECS |
| CI/CD | GitHub Actions | GitHub Actions | **GitLab CI** |

`loan-origination-api` changes infrastructure but not the CI/CD system our entire pattern is
built on top of. `claims-processing-api` changes both, and its own spec text states the CI
difference outright: *"uses GitLab CI for deployments. CI/CD integration patterns differ
from the Payments and Lending domains which use GitHub Actions."* That's the one spec that
actually tests whether the pattern is a repeatable system or a GitHub-Actions-only trick -
directly the thing the evaluation criteria calls out: *"how do you handle the parts of the
environment where GitHub Actions don't apply?"*

## What stays universal - proven, not assumed

Everything that only talks to the Postman API, never to anything GitHub-specific, carries
over with zero changes:

- The 3-action chain (mint access token -> bootstrap -> repo-sync) and its input shape
- The generated artifact set: workspace, Spec Hub entry, 3 collections (baseline/Smoke/
  Contract), N environments, mock server, monitor
- The Contract collection's generation mechanism - it's driven entirely by what the spec
  declares, so it will correctly emit a different assertion set for claims' three domains
  (Claims/Adjudication/Settlements) and 7-state lifecycle without any of our code changing
- The `.postman/` bookkeeping files (`resources.yaml`, `workflows.yaml`, manifest, ledger)
  and the operational lessons already learned the hard way building the first service:
  `generate-ci-workflow: false` from day one, `monitor-cron` only takes effect at creation
  time, manually-created collections are invisible to sync forever (see `FINDINGS.md`
  sections 6, 8, 5)

## What changes - spec-shaped, not pattern-shaped

These are pure input/data differences; none of them require touching the pipeline's logic:

| | `payment-refund-api` | `claims-processing-api` |
|---|---|---|
| Servers/environments | 4: prod/uat/qa/dev | 3: prod/staging/dev - different count *and* naming |
| Auth scheme | OAuth2 + JWT bearer | ApiKey (`X-API-Key` header) + OAuth2 client_credentials - a different shape, not just a different token |
| Resource shape | One resource, single lifecycle | Three distinct domains (Claims, Adjudication, Settlements), each its own tag |
| State model | Simple | A real 7-state enum (`filed -> triaged -> under_investigation -> adjudicated -> settled/denied -> closed`) |

`environments-json`/`env-runtime-urls-json` get re-derived from claims' 3 servers instead of
4 - a data change. The environment file needs an `X-API-Key`-shaped credential variable in
addition to (or instead of) a bearer token - and per `FINDINGS.md` section 1, this is a real
candidate for Postman's `secret` variable type, since a claims system's actual key is
presumably real and rotatable, unlike our fictional placeholder setup.

## What changes architecturally - checked in the real code, not assumed

This is the part worth being precise about, because an unverified claim here is exactly
where a consulting answer loses credibility.

**The asset-creation half transfers with zero code changes.** The tool has a genuine,
documented `git-provider` input (`github`/`gitlab`/`bitbucket`/`azure-devops`),
auto-detected from CI environment variables (`GITLAB_CI`, `CI_PROJECT_PATH`,
`CI_COMMIT_REF_NAME`) when left unset. Bootstrap and repo-sync only ever call the Postman
API, so running the same action from inside a GitLab CI job would create the same
workspace, collections, environments, mock, and monitor, unchanged.

**The CI-template generation does not.** Tracing `renderCiWorkflow()` in the action's real
bundled source: it has exactly one special case, `if (inputs.provider === "azure-devops")`,
which emits genuine Azure Pipelines YAML. Every other provider, GitLab included, falls
through to the same GitHub-Actions-flavored template regardless of what `git-provider` is
set to. Left on, it would write `on:`/`uses:`/`steps:` syntax into a GitLab repo that
GitLab cannot execute. Azure DevOps got native support; GitLab didn't, despite the tool
clearly knowing GitLab exists as a git host.

**The concrete adaptation:** set `generate-ci-workflow: false` (same lever already proven
necessary on the first service, for a different reason), and hand-write a small
`.gitlab-ci.yml` running the exact same two commands our generated `ci.yml` already runs -
`postman login --with-api-key`, then `postman collection run <uid> -e <env-uid>` - in
GitLab's `stages:`/`script:` shape instead of GitHub's. The actual test-execution logic is
identical; only the YAML envelope around it needs rewriting per provider. This is a small,
one-time template to write once and reuse across every GitLab-deployed service in the pilot
- not a custom integration per service.

## Mixed Lambda/ECS infrastructure - open questions, not assumptions

The spec's own text states the backend runs on "mixed Lambda/ECS infrastructure" - a
different fact from the GitLab CI point, and one the exercise's own customer profile
describes as the norm, not the exception ("most services run on AWS Lambda behind API
Gateway, some on ECS behind ALBs"). Rather than assume this doesn't matter beyond deployment
mechanics, these are the operational questions worth raising with the platform team before
onboarding, because none of them are answerable from the spec alone:

- Does `/health` reflect both compute paths, or only one? If only one, a passing Smoke test
  proves less than it appears to.
- Is there a single ingress in front of both halves (so one `baseUrl` per environment is
  valid for every path), or could some paths resolve differently? The spec lists one server
  block, so a single front door is the likely answer - but that's an inference to state
  explicitly, not a fact to present as confirmed.
- Lambda cold starts and ECS scaling/rollout behave differently under load - a single
  `RESPONSE_TIME_THRESHOLD` tuned for one could cause false-positive alerts against the
  other.
- If the two halves deploy independently, should the test job be gated on both finishing,
  or triggered separately per half? A real dependency-chain question, not just another
  `on:` trigger.
- Are both halves owned by the same team, or does ownership split by compute type?

## What the generated checks can infer from the spec alone vs. what needs service-specific knowledge

This distinction matters operationally because it defines where automation's confidence
actually ends, and claims-processing-api draws the line more sharply than the first spec
did:

**Inferable from the spec, automatically, on every onboarding run:**
- Status codes, schemas, and headers the spec declares per operation (the Contract suite's
  core job)
- That `status` is one of the 7 declared enum values
- Generic HTTP/RFC compliance (the RFC-standards checks inside the 37-check Contract script
  already generated for the first service)

**Not inferable, and this spec makes the gap concrete rather than hypothetical:**
- The 90-day filing window and the one-claim-per-incident dedup rule are pure prose -
  temporal and cross-field business logic no JSON Schema can express. The Contract suite can
  validate "is this a legal status value," never "did this claim legally reach that status."
  Someone who understands claims adjudication has to write these as bespoke test scenarios.
- Rate limits (150/min standard, 20/min uploads) exist only as English text in
  `info.description` - never as a `429` response or `RateLimit-*` header anywhere in
  `paths:`, unlike `payment-refund-api`, which does model a 429 with an example. The
  Contract script's generic rate-limit check has nothing to assert here - not a bug in our
  pipeline, a documented gap in the spec worth raising with the claims team.
- `postman spec lint`, run for real against this spec, independently surfaced a related gap:
  "Operation should return a 5xx HTTP status code," flagged on both settlement endpoints and
  `/health`. The one operation that actually moves money never documents what a server
  error looks like to a caller. Lint is a different, additive check from the business-logic
  class above - it caught this, but it also never caught the `amount: null` example bug on
  the first spec. Neither lint nor the generated Contract suite alone is sufficient; a real
  onboarding pattern needs both plus a human spec review pass.
- No `Idempotency-Key` header anywhere, same gap category as `payment-refund-api`, but
  spread across three separate consequence-bearing mutations (file, adjudicate, settle)
  instead of one. A retried `POST .../settlement` after a timeout risks double-paying a
  claim.

## What we'd need from the customer's platform team

- A decision on where the GitLab test job lives: a per-service `.gitlab-ci.yml`, or a
  shared `include:`-based template, so this doesn't become 50 hand-maintained copies -
  directly feeds the "repeatable action template" requirement for scaling to ~50 services
- A GitLab Project/Group Access Token scoped for the bot's commits - the GitLab equivalent
  of the `GH_WORKFLOW_PAT` problem already hit and solved on the first service (the default
  CI token couldn't write `.github/workflows/`; GitLab's equivalent restriction, if any,
  needs the same kind of fix)
- Real backend URLs for claims' 3 environments - we have no claims backend to verify against
  at all, unlike the first service's at-least-fictional-but-present placeholder domains
- Confirmation of who owns and rotates the real `X-API-Key` value, and how it should be
  injected as a CI/CD variable rather than committed anywhere
- Answers to the mixed-infrastructure questions above, from whoever actually owns the
  Lambda and ECS halves of this service

## Beyond this one service - a pre-onboarding triage checklist

The exercise asks for one working build and one adaptation analysis, not a third. But a
brief review of the third provided spec (`loan-origination-api`, not formally analyzed
here - see `docs/FINDINGS.md` section 12 for the full detail) surfaced four categories of
spec drift worth generalizing, because none of them are facts about that one service -
they're gaps any of the ~50 services in a real rollout could hit, and each one is cheap to
check for automatically before onboarding even runs:

1. **Auth stated in the description, never declared in `securitySchemes`.** Catchable with
   a simple keyword check: does `info.description` mention "mTLS," "mutual TLS,"
   "certificate," or similar, with no matching scheme in `components.securitySchemes`? If
   so, flag for a required platform-team conversation before onboarding proceeds - a mock
   built from a spec like this is meaningfully less trustworthy than one built from a
   plain-bearer-token spec, since Postman's mock server cannot simulate mTLS at all.
2. **Async (`202`-style) operations.** A one-line grep across every spec's `responses:`
   blocks for `'202'` immediately produces a list of operations the generated Contract
   suite cannot meaningfully validate (its model is single-request-response; it can't
   express "wait, then poll, then check"). Track these explicitly as "needs a
   hand-written, service-specific polling test" rather than letting them silently count as
   covered.
3. **Non-trivial request fields (binary/multipart) with no worked example.** A schema check
   for any `multipart/form-data` or `format: binary` field lacking a sibling `examples:`
   block. Either require the spec owner to add one before onboarding, or explicitly
   document that endpoint's generated test as a placeholder, not real coverage.
4. **Dependencies named but never contracted** (e.g. a `/health` schema naming a
   third-party system with no corresponding schema anywhere). Flag for a manually
   maintained note from whoever owns that integration - permanently outside what
   spec-driven automation can ever infer.

The concrete scaling mechanism this implies: run `postman spec lint` *plus* this four-check
triage pass as a mandatory pre-flight gate on every spec before it's handed to the
onboarding pipeline, across all ~50 services. That turns "we found gaps by reading specs
carefully, once" into a repeatable, scriptable step that surfaces the same four categories
automatically every time - a concrete answer to how the 90-day rollout actually scales,
rather than "repeat the manual review for each service."

## Bottom line

The Postman-side pattern - workspace, Spec Hub, collections, environments, mock, monitor -
is proven to transfer to a structurally different service with zero code changes, because
it was built against the spec's content, not against GitHub Actions specifically. What
doesn't transfer automatically is the thin CI-orchestration layer around it (GitHub Actions
syntax, workflow-file write permissions, the specific triggers), and that's a small,
reusable, provider-specific template to write once - not a sign the pattern breaks down
outside of GitHub.
