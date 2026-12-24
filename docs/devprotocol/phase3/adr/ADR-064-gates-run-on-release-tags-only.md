# ADR-064 — the gates run on a release tag only, and Dependabot is paused
# Marketplace

**Status:** accepted
**Date:** 2026-12-24
**Deciders:** Giovanni Manzoni, platform owner, 2026-12-24.
**Supersedes:** ADR-063, in part (where the gates run). Amends ADR-054 and ADR-055.
**Superseded by:** —

---

## Context

ADR-063 made the git hooks light and ran every gate on every pull request and every push to `main`. With Dependabot opening pull
requests in seventeen repositories, the self-hosted runners were busy with heavy runs that released nothing.

## Decision

1. `pre-commit` and `pre-push` stay light (ADR-063).
2. `gates.yml` and `codeql.yml` start on a pushed `v*.*.*` tag and on nothing else. A tag runs every gate, mutation and the contract
   test included. CodeQL's weekly schedule is gone.
3. `main` no longer requires the `gates`, `CodeQL` or `Analyze JavaScript and TypeScript` checks. `pr-agent / Review` stays required.
4. Dependabot is paused in all seventeen repositories: `open-pull-requests-limit: 0`, `rebase-strategy: disabled`, security update
   pull requests off. Alerts stay on. `@sentry/*` 11 is ignored: the platform stays on 10.
5. `pr-agent.yml` (review on pull requests) and `scorecard.yml` (publishing the score) are unchanged: neither is a gate.

## Consequences

- Nothing heavy checks a commit before it reaches `main`. A broken test, a coverage or mutation miss or a vulnerable dependency
  shows up at the release, and is fixed by a new version: a tag never moves.
- R63 reopens: a merge on GitHub runs no gate.
- No vulnerable dependency is upgraded by a bot. Read the Dependabot alerts.
- The `scorecard-floor` job runs at the release. Its `SAST` and `CI-Tests` floors count checks on pull requests, so they are
  expected to fall. No floor was lowered; that is the owner's decision.
- To resume Dependabot: put `open-pull-requests-limit` back to 5, drop `rebase-strategy`, and turn security updates on again.
