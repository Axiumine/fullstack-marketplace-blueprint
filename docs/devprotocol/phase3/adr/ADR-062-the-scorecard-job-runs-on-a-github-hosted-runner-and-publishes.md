# ADR-062 — the Scorecard job runs on a GitHub-hosted runner, so the score is published again
# Marketplace

**Status:** accepted
**Date:** 2026-12-03
**Deciders:** Giovanni Manzoni, platform owner, in the working session of 2026-12-03: *"let's implement OpenSSF Scorecard
https://api.scorecard.dev score"*, then, asked whether the Scorecard job alone may run on a GitHub-hosted runner, *"Yes, that job only"*.
**Supersedes:** [`ADR-061`](./ADR-061-every-workflow-job-runs-on-the-organisations-self-hosted-runners.md) in part: §Decision 1 for this one job,
§Decision 3, and the §Compliance rule that no workflow names a GitHub-hosted label.
**Superseded by:** —

**Amended by [`ADR-063`](./ADR-063-light-git-hooks-gates-run-in-ci.md), 2026-12-23:** the floor is pinned and run by the `scorecard-floor` job of `gates.yml`, not by `pre-push`. The publishing job is unchanged.

---

## Context

ADR-061 moved every workflow job to the organisation's self-hosted runners, and with it turned Scorecard publishing off: `api.scorecard.dev`
accepts results from GitHub-hosted Ubuntu runners only. The seventeen entries stayed at what was last published, on or before 2026-11-28, and
the README badges were removed. A public score that no longer moves says nothing about the repository as it is now.

## Options considered

| Option | Why not |
|---|---|
| Stay on self-hosted runners | The published score stays frozen |
| Rely on OpenSSF's weekly scan of public repositories | The repositories have to be added to its list, it omits `CI-Tests`, `Contributors` and `Dependency-Update-Tool`, and its timing is not the platform's |
| Move every job back to GitHub-hosted runners | Reverses ADR-061 whole, which was not asked |

## Decision

1. `scorecard.yml`'s one job declares `runs-on: ubuntu-latest`. It is the only GitHub-hosted job on the platform; `codeql` and `gates` stay on
   `[self-hosted, Linux, X64]`.
2. The job publishes: `publish_results: true`, with `id-token: write` on the job, and `fail_on_publish_error: true`, so a rejected publish
   fails the run instead of leaving a warning nobody reads. `ossf/scorecard-action` moves to v2.6.0, the first release with that input.
3. The Scorecard badge returns to the top of the seventeen READMEs. `marketplace-services-status` gains it for the first time.
4. The `.scorecard-floor` gate in `pre-push` moves from Scorecard v5.5.0 to v5.7.0, the release the action runs, pinned by digest. Measured on
   2026-12-03 over the seventeen repositories as GitHub held them, no check and no aggregate differs between the two releases, so every number
   in the floor files stands.

## Consequences

### Positive

- The public score and badge follow `main` again, on every push and weekly.
- The job holding an OIDC token runs on a fresh machine that no other job has touched. It runs on `push` to `main` and on a schedule only, and
  executes no code from the repository, so a fork cannot reach it.

### Negative

- One job per repository runs on a machine the owner does not control.
- The published run and the floor gate use the same Scorecard release but different tokens, so the two can still differ: the published
  `Branch-Protection` has read `-1` where the gate measures a value.
- An action bump that carries a newer Scorecard has to move the hook's pin with it, in all seventeen repositories.
- Publishing restricts the job's shape: no `run:` step, no `env` or `defaults`, no container or service, and no action outside the approved
  list. A change that breaks one of these turns the run red.

## Compliance

- `scorecard.yml` is the only workflow that names a GitHub-hosted label, on its one job.
- The image `pre-push` pins is the Scorecard release the pinned `scorecard-action` runs.
- That workflow gains no trigger beyond `push` on `main` and `schedule`, and no `run:` step.
- No workflow gains a `pull_request_target` or `workflow_run` trigger. The fork approval setting stays `all_external_contributors`.
