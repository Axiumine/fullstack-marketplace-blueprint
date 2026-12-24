# ADR-061 — every workflow job runs on the organisation's self-hosted runners
# Marketplace

**Status:** accepted
**Date:** 2026-11-28
**Deciders:** Giovanni Manzoni, platform owner, in the working sessions of 2026-11-25, *"use only private server runners. I will double check PR
from users that are not me for check what they will run on my runners"*, and of 2026-11-28, that no runner is to be created for this platform and
*"all private runners available"* are to be used.
**Supersedes:** [`ADR-054`](./ADR-054-the-supply-chain-score-is-a-gate-with-a-floor.md) in part, publishing the score and its badge (§Decision 1);
[`ADR-055`](./ADR-055-the-gates-run-on-github-too-and-main-requires-them.md) in part, the §Compliance rule against a self-hosted runner.
**Superseded by:** [`ADR-062`](./ADR-062-the-scorecard-job-runs-on-a-github-hosted-runner-and-publishes.md) in part, 2026-12-03: the Scorecard job (§Decision 1 for that job, §Decision 3, and
the §Compliance rule against a GitHub-hosted label).

**Amended by [`ADR-063`](./ADR-063-light-git-hooks-gates-run-in-ci.md), 2026-12-23:** the jobs of a Dependabot pull request run on the self-hosted runners labelled `dependabot-ci`, never on the LAN runners, and
PR-Agent skips them. Dependabot's own update jobs stay on GitHub.

---

## Context

Every job of the platform's workflows, in all seventeen repositories, ran on GitHub-hosted `ubuntu-latest`. The organisation has its own
self-hosted runners: persistent, in the organisation's default runner group, labelled `self-hosted`, `Linux`, `X64`, and shared with other
repositories of the organisation. The owner ruled that these, and only these, run the platform's jobs.

ADR-055 refused to move the gates onto a self-hosted runner on the development workstation, because a `pull_request` trigger, a self-hosted
runner and a public repository together let any fork execute code on it. The organisation's runners are not that workstation, and the fork path is
met by approval: a fork's pull request runs nothing until the owner has approved it.

## Decision

1. Every job declares `runs-on: [self-hosted, Linux, X64]`, which any of the organisation's runners satisfies. No GitHub-hosted label is used,
   and no runner, runner group or label is created for this platform.
   *(2026-12-03, [ADR-062](./ADR-062-the-scorecard-job-runs-on-a-github-hosted-runner-and-publishes.md): except the Scorecard job, which runs on `ubuntu-latest`.)*
   *(2026-12-19, routing, nothing superseded: every `codeql.yml` and this repository's `gates.yml` route to the organisation's `app1` runner —
   `[app1, codeql]` and `[app1]` — for any event that is not a pull request from a fork, and a fork's pull request runs on `ubuntu-latest`. The
   `gates.yml` of the other sixteen repositories keep `[self-hosted, Linux, X64]`: they need Docker, and fifteen of them the mutation gate, which
   `app1` does not offer.)*
   *(2026-12-24, routing: the `app1` label is on no runner any more, so this repository's `gates` job asks for `[self-hosted, Linux, X64]` again,
   and every `codeql.yml` of the seventeen asks for the label `codeql` alone (owner). The fork route to `ubuntu-latest` stays.)*
2. Fork pull requests require approval for all external contributors (`all_external_contributors`, verified on all seventeen repositories on
   2026-11-28). The owner reads the whole diff, workflow files included, before approving.
3. `scorecard.yml` sets `publish_results: false` and drops `id-token: write`, because `api.scorecard.dev` accepts results from GitHub-hosted
   runners only. The Scorecard badge leaves the READMEs. The `.scorecard-floor` gate in `pre-push` is unchanged, and the SARIF still reaches the
   Security tab.
   *(Superseded 2026-12-03 by [ADR-062](./ADR-062-the-scorecard-job-runs-on-a-github-hosted-runner-and-publishes.md): publishing and the badge are back.)*
4. Because the runners are persistent, `gates` keeps Corepack, Yarn and npm state under `RUNNER_TEMP`, which keeps ADR-055's rule that no
   dependency cache passes from one pull request to the next. The `timeout-minutes` of the fourteen-package `gates.yml` rises from 120 to 360,
   because the runners differ in speed; no gate and no threshold changes. `codeql` installs Node with `actions/setup-node`, which GitHub's
   images carried and these runners do not.
5. Dependabot's own update jobs stay on GitHub-hosted runners: GitHub does not run them on self-hosted runners for public repositories. The
   workflows its pull requests trigger run on the organisation's runners like every other job.

## Consequences

### Positive

- The owner decides which machines execute the platform's code.
- No GitHub-hosted job is left in any repository's workflows.

### Negative

- Code from a pull request runs on persistent hosts shared with other repositories; what one job leaves behind, a later job can meet.
- Approval covers forks only. A pull request from Dependabot, or from a branch pushed by anyone with write access, runs without approval.
  ADR-059's `enableScripts: false` limits what a newly bumped dependency executes at install; its code still runs under the test and mutation
  gates.
- `runs-on` is routing, not a boundary: a pull request runs its own copy of the workflow file.
- With every runner offline, the required `gates` check waits. The way out is a pull request that changes `runs-on` back, which runs under its
  own copy of the workflow.
- The public Scorecard badge and the `api.scorecard.dev` entry stop being updated.

## Compliance

- No workflow names a GitHub-hosted label. *(2026-12-03: `scorecard.yml` excepted, ADR-062. 2026-12-19: and the fork-pull-request branch of the
  `runs-on` expression in `codeql.yml` and in this repository's `gates.yml`.)*
- No workflow gains a `pull_request_target` or `workflow_run` trigger, or a dependency cache.
- The fork approval setting stays `all_external_contributors`.
