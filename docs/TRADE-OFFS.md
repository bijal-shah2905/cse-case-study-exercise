# Trade-offs

This covers the trade-offs part of the required README ("run instructions, validation
notes, and trade-offs"); the top-level `README.md` summarises it. Each entry is a real
decision made during the build, what we gave up by making it, and when it's worth
revisiting.

## `spec-path` over `spec-url`

Kept the repo private and read the spec from the checked-out file instead of fetching a
raw GitHub URL. Trade-off: gives up the exercise's suggested "just point at a raw URL"
approach - which would need the repo to be public, or extra auth plumbing to fetch
privately - in exchange for not having to make a submission repo public at all. Revisit if
a real customer repo's governance requires specs to be fetchable by URL across repos
(e.g. a shared central spec registry) rather than co-located with the onboarding workflow.

## `continue-on-error: true` on the CI test steps

Marked Smoke/Contract advisory rather than build-blocking, since there's no real backend
behind this spec to legitimately fail against. Trade-off: the pipeline stays green and
readable instead of permanently red, but this also means a genuine future regression
against a real backend would not fail the build unless this is reverted first. Revisit the
moment there's a real backend - at that point this should come off, since failing the build
on a real contract break is the actual point of this job.

## `generate-ci-workflow: false` after the first run

Set this to stop the tool from silently reverting our hand-edits to `ci.yml` and
`postman-preview-gc.yml` (confirmed happening once - see `FINDINGS.md` section 6).
Trade-off: we now permanently own maintaining both files by hand. Any future improvement
Postman ships to its own generated CI template will never reach us automatically again -
we'd have to notice it exists and port it over manually. Worth revisiting periodically
(e.g. diff against a disposable test repo's freshly-generated `ci.yml` every so often) to
see whether upstream has moved in a way worth adopting.

## Pinning `@postman-cs/onboarding-repo-sync@2.11.2`

Pinned the preview-GC job's npx call to avoid the broken `@postman/fs-utils@0.3.1`
dependency in `3.x`. Trade-off: frozen on an older CLI release until this is manually
revisited - we won't get any `3.x` fixes or features unless we explicitly re-check and
re-pin later. This is a mitigation for an upstream bug, not a permanent decision; worth
periodically checking whether Postman has published a working `3.x` patch and unpinning.

## Fixing the monitor's schedule by hand via the local Postman CLI

`monitor-cron` only applies at monitor creation time, never on rediscovery (`FINDINGS.md`
section 8), so the running monitor's schedule was set directly with
`postman monitor update`/`resume` rather than through the workflow. Trade-off: it works
right now, but it's a step outside the pipeline - if this monitor is ever deleted and
recreated by a future onboarding run, nothing in the workflow re-applies this, and someone
has to remember to redo it by hand (or we accept the action's default "disabled" behavior
again). A durable fix would mean asking Postman to patch the underlying rediscovery path,
not something we control from this repo.

## Exporting collections as v2.1 JSON in addition to repo-sync's native YAML format

Added a step that pulls each collection fresh from the Postman API into classic
`.postman_collection.json` files, on top of repo-sync's own per-request YAML format.
Trade-off: satisfies the literal submission wording and gives a reviewer something
immediately recognizable, but it's now a second representation of the same data generated
by a second mechanism - if repo-sync's YAML output ever changes shape, this export step
doesn't know about it and keeps working independently, so the two could in principle drift
in how they're produced (not in content, since both read the same live collection).

## Choosing `claims-processing-api` over `loan-origination-api` for the adaptation analysis

Picked claims for the sharper GitLab-CI contrast. Trade-off: we get a stronger "GitHub
Actions doesn't apply here" story, but never examine loan-origination's own distinct
characteristics (ECS/ALB-only infra, mTLS service-to-service auth) at all. If asked,
loan-origination's mTLS auth is worth a one-line mention as a third data point, not a reason
to treat the claims analysis as incomplete - the exercise only requires one.

## Leaving the fictional backend unresolved rather than standing up a mock server

Never stood up a real (or even a locally-hosted mock) backend for `payment-refund-api`'s
placeholder domains, so Smoke/Contract have never genuinely passed end-to-end - only ever
proven that assertions get generated and executed correctly, not that they pass against a
real implementation. Trade-off: honest and low-effort, consistent with the exercise's own
framing (no AWS account, Postman API only), but it means "does this contract-testing setup
actually catch a real regression" has never been demonstrated, only argued for. Worth
being upfront about this distinction rather than implying a green run ever happened.

## Not implementing `branch-strategy: preview` for real

Left this at the default (`legacy`), fully inert. Trade-off: saves scope for a one-person
pilot, but means the one feature built specifically for multi-engineer, multi-branch
collaboration stays documented-but-unproven. Worth implementing for real the moment more
than one engineer is actually working on the same service's spec concurrently - not needed
before then.

## Scope of the workflow-write token (`GH_WORKFLOW_PAT`)

The original build reused an existing, broadly-scoped PAT (repo admin, org admin) because
it was a disposable solo POC. For this repo the recommendation is a fine-grained token
limited to this one repository with only Contents and Workflows write access (see
`docs/SETUP.md` section 4). Trade-off: a little more setup per repo, in exchange for a much
smaller blast radius if it ever leaks. For a real customer, this should be a bot or GitHub
App identity owned by the platform team, not a person's token, since least privilege
matters more the moment ~50 services share the pattern.

## Documenting every issue found instead of silently fixing and moving on

Wrote up every bug and limitation in `FINDINGS.md` as it was found, including ones that
took extra time to fix properly (the `generate-ci-workflow` revert, the `monitor-cron`
limitation). Trade-off: slower than just patching and continuing silently, but it's the
entire argument for why this submission is credible under live questioning - a platform
team inheriting this pattern gets the real failure modes, not a sanitized success story.

## Not being able to demo API Catalog

`system-env-map-json`/API Catalog visibility can't be shown at all on this Enterprise
trial (confirmed account-tier limitation, not a bug - `FINDINGS.md` section 11). Trade-off:
the single most-named customer pain point ("no API catalog, no centralized governance")
is the one demo beat we can only narrate, not show live. Needs to be said plainly in the
presentation rather than skipped past.
