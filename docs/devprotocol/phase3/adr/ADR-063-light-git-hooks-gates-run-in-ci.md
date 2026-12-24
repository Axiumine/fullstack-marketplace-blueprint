# ADR-063 — the git hooks run only light checks, and the gates run in CI
# Marketplace

**Status:** accepted
**Date:** 2026-12-23
**Deciders:** Giovanni Manzoni, platform owner, 2026-12-23: every CI job a Dependabot pull request starts runs on the self-hosted runners labelled
`dependabot-ci`, the git hooks run only light checks, and Qodana runs at a tag release only.
**Supersedes:** — (no decision whole). **Amends** ADR-016, ADR-017, ADR-024, ADR-025, ADR-026, ADR-030, ADR-047, ADR-054, ADR-055, ADR-057,
ADR-059, ADR-060, ADR-061 and ADR-062, each in the clause §Decision 6 names.
**Superseded by:** ADR-064, in part (2026-12-24): where the gates run.

---

## Context

The whole gate chain ran in `pre-commit` and `pre-push`, and most of it ran again in `gates.yml` (ADR-055). CI could not run three parts of
it: Qodana, the Scorecard floor, and the integration suites of the packages that need real datastores, so the hooks were the authoritative
layer and every commit and push paid for them on the developer's machine.

ADR-061 put every job on the organisation's runners, and a Dependabot pull request runs without approval, so the code of a newly bumped
dependency executed on persistent hosts on the owner's LAN.

## Options considered

| Option | Why not |
|---|---|
| Keep the full chain in the hooks and in CI | Every gate is paid twice, and the local run is the slower of the two |
| Drop the hooks altogether | A secret, a commit on `main` or a type error is cheapest to stop before it leaves the machine |
| Skip CI for Dependabot, or run it on GitHub-hosted runners | A dependency bump is the change the gates are needed for, and it stays on machines the owner controls |

## Decision

1. **The hooks run light checks only.**
   - `pre-commit`, all seventeen repositories: the `main` branch guard, the env-line shape check and the secret path and value scan. In the
     packages also the `yarn.lock` public-registry check. In the fourteen TypeScript packages (`marketplace-common`, the nine services, the
     three apps, `marketplace-services-status`) also `yarn typecheck` when a relevant path is staged, and, except in
     `marketplace-services-status`, which has no lint, `eslint` and `prettier --check` on the staged files only.
   - `pre-push`, the fourteen TypeScript packages only: the node version check and `yarn typecheck`. `marketplace-db-setup`,
     `marketplace-nginx` and this workspace have no `pre-push` hook.
   - `commit-msg` is unchanged. No hook runs semgrep, trivy, the Scorecard floor, a tree-wide lint, a test suite, coverage, mutation, the
     contract test, `test/run.sh`, the cross-repo self-tests or Qodana. `SKIP_SEMGREP`, `SKIP_TRIVY`, `SKIP_SCORECARD` and `SKIP_QODANA` no
     longer exist. `SKIP_MAIN_GUARD` stays.
2. **The `gates` job is where the gates run**, on every pull request, every push to `main` and, in the package repositories, every `v*` tag:
   semgrep, trivy, `lint:check`, `typecheck`, `test:cov` at 100, `test:mutation` in full in every package, and `test:contract` where declared. On a tag `test:mutation` and `test:contract` do not run: the commit was gated on `main`.
   `marketplace-nginx` runs `test/run.sh`, this workspace `scripts/*-selftest.sh`, `marketplace-services-status` has no lint step. It remains
   the required check on `main`.
3. **CI brings its own datastores.** `.github/tools/ci-datastores.sh` starts throwaway containers: a MongoDB replica set with the
   `MONGO_TEST_*` users, a three-master Redis cluster with an ACL user held to `marketplaceDev:itest:*`, and a clone of
   `marketplace-db-setup` for the migrations (`MARKETPLACE_DB_SETUP_DIR`). The `.env` of a CI run is a copy of the committed `env` template.
   `test:mutation:ci` and `stryker.ci.config.mjs` are deleted.
4. **The Scorecard floor is the `scorecard-floor` job**, on pull requests and pushes to `main` in all seventeen repositories: Scorecard v5.7.0
   and `.github/tools/scorecard-floor.py` against `.scorecard-floor`. It is not a required check. The floors and the ratchet rule are unchanged.
5. **Qodana runs at a tag release**, as the `qodana` job of the fifteen repositories with a `qodana.yaml`: on a `v*` tag only, after `gates`.
   It reads `QODANA_TOKEN` from the owner's Infisical (project `marketplace`, folder `/<repository name>`) with the job's OIDC token.
   `./qodana.sh` still runs a manual local scan with a token in `.env`.
6. **Dependabot pull requests run on `dependabot-ci`.** `runs-on` picks that label when the author of the pull request is `dependabot[bot]`.
   Those jobs are never skipped, never GitHub-hosted and never on the LAN runners. Dependabot's own update jobs stay on GitHub. PR-Agent is
   skipped for Dependabot. Every other event is routed as before.

What this amends:

| ADR | Clause |
|---|---|
| ADR-016 | where the 100 / 100 thresholds are enforced: CI, not the hooks. The numbers stand |
| ADR-017 | the gate chain in both hooks, Qodana in both hooks included. `core.hooksPath` and the executable bit stand |
| ADR-024, ADR-026 | tree-wide lint as a hook gate; a node check in every `pre-push`. The lint scope and the `engines` pin stand |
| ADR-025, ADR-060 | the gate list carried into the `marketplace-services-status` hooks |
| ADR-030 | the `marketplace-nginx` `pre-push`: `test/run.sh` runs in CI only. The secret guard stands |
| ADR-047 | the release of `marketplace-common` being gated by `pre-push` |
| ADR-054, ADR-057, ADR-062 | the floor in `pre-push` and `SKIP_SCORECARD`: the floor is a CI job that reports |
| ADR-055 | the hooks as the authoritative layer, and the gates CI did not run |
| ADR-059 | Qodana in both hooks |
| ADR-061 | where the jobs of a Dependabot pull request run |

## Consequences

### Positive

- A commit and a push cost seconds, and need no MongoDB, Redis, Docker or Qodana token.
- Coverage at 100 and the full mutation run are measured server-side in every package, the nine services and `marketplace-db-setup` included,
  which closes the residue of R63 for those gates.
- The code of an unreviewed dependency bump no longer executes on the LAN.

### Negative

- A push proves nothing but the types. A branch with no pull request is gated by nothing, and a direct push to `main` is measured after it
  has landed, because `enforce_admins` is `false`.
- Nothing holds `yarn upload` of `marketplace-common` until the CI run of the release is green; the person publishing reads that run first.
- A repository that pushes no `v*` tag is never scanned by Qodana. The `qodana` job is not proven: no tag has been pushed since it landed.
- A fall below the Scorecard floor is reported and does not block. On the day of this record the job is red, because `Pinned-Dependencies`
  is below its floor: the PR-Agent reusable workflow is referenced by the tag `@v1`. The floor is not lowered.
- The services replay the migrations of `marketplace-db-setup`'s default branch, so a change that needs a new migration lands there first.
- With no runner labelled `dependabot-ci` online, a Dependabot pull request waits.
- `marketplace-dev-authenticated-resource` and `marketplace-dev-admin-authenticated-resource` arm the virus scanner at boot, so their
  `gates` job runs its own `clamd` in a container and names its socket in `CLAMD_SOCKET`, which the two services read. Without that variable
  the socket is `/var/run/clamav/clamd.ctl`, as before. No runner needs a daemon of its own.

## Compliance

- No hook gains a gate of §Decision 1's excluded list without a new ADR.
- No coverage threshold, mutation `break` or `.scorecard-floor` number is lowered, and the job id `gates` is not renamed.
- The `qodana` job keeps its tag-only condition: no pull request starts it.
- No `runs-on` sends a Dependabot pull request to a LAN or a GitHub-hosted runner.
- `scripts/audit-check.sh` still requires `yarn typecheck` in both hooks of the fourteen TypeScript packages, the secret rules in the seventeen
  `pre-commit` hooks and the `main` guard.
- `yarn test:mutation` has one caller, `gates.yml`. Nobody starts it by hand.
