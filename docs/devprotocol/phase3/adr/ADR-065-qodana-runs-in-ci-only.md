# ADR-065 — Qodana runs in CI only, and the manual run is removed
# Marketplace

**Status:** accepted
**Date:** 2026-12-28
**Deciders:** Giovanni Manzoni, platform owner, 2026-12-28.
**Supersedes:** —. Amends ADR-063.
**Superseded by:** —

---

## Context

ADR-064 runs Qodana once per release, in the `qodana` job of `gates.yml`, with `QODANA_TOKEN` read from Infisical through the job's
OIDC token. Each of the fifteen packages still carried a `qodana.sh` that ran the same scan by hand with a token kept in a local
`.env` file.

## Decision

1. `qodana.sh`, its `package.json` script, the `QODANA_TOKEN` line of each `env` template and the instructions for a manual scan are
   removed from the fifteen packages.
2. The CI `qodana` job is the only caller of the scan.

## Consequences

- No workstation needs a Qodana token. A `QODANA_TOKEN` line left in a local `.env` file is unused.
- A Qodana finding is first seen on a release tag.
- `qodana.sh` also swept the core dumps a crashed scan left in the project root. They stay ignored by `.gitignore`.
