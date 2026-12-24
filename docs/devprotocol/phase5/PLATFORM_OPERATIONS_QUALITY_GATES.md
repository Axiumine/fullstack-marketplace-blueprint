# Platform Operations & Quality Gates
# Marketplace

**Status:** baselined - brownfield retrofit
**Version:** 1.11
**Date:** 2026-12-23
**Author:** records-agent
**Bounded context:** BC-09 — Platform Operations & Quality Gates
**Changelog:** v1.0 - initial retrofit; reverse-engineered from the 15-repo working tree.
v1.11 - 2026-12-23: **the gates moved from the git hooks to CI** ([`ADR-063`](../phase3/adr/ADR-063-light-git-hooks-gates-run-in-ci.md)). §1, §2, §3, §4, §5 and §6's live
question say where each one runs now; the story on the executability of hook-invoked scripts is restated, since no
hook invokes one. No threshold moved.
v1.10 - 2026-08-30: **§5's `deploy-local.sh` precondition and §6's closing note are both overtaken by
[`ADR-047`](../phase3/adr/ADR-047-a-common-change-ships-as-a-published-release.md).** The platform owner
ruled that an edit to `marketplace-common` reaches a consumer by being published and by nothing else, and
deleted the script; §5's dependency bullet now names the release as what a green gate in common is a
precondition for, and the ⚠️ note under §6's closed npm question — which said in as many words that the
script *does not go away* — is struck in place with a pointer, since it is the exact sentence the later
ruling reverses. The question itself stays closed and ADR-037 still owns it. No gate, no story and no open
question changed.
v1.9 - 2026-08-28, later the same day: **§6 gains its first live question in this record's history.**
When the records for the admin session console and for the quality gates themselves were both retired,
question 3 in the latter's own §6 read as answered, and was — but its final sentence carried a residual
that is genuinely open and lived nowhere else: nobody owns a newly-red advisory under a pinned
`trivy` image whose database is not pinned, and nobody owns the first `.trivyignore` line. It is MC-12's
gap, MC-12 is this document's, so the question moves here rather than into another record. What the audit
found held nowhere else otherwise went to `docs/testing.md`, the rest carried by the stories themselves.
v1.8 - 2026-08-28, later the same day: **This file received content, not just a citation removed:** new
**§3.1** records `credentialWriteRevokes.test.mts` — the per-repo enumeration gate added for revoking
sessions on a credential write (see [`SESSION_TERMINATION.md`](./SESSION_TERMINATION.md) §3.1), which reads
a service's own mutation sources and fails when a password or login-email write ships without
`revokeAllSessionsForAccount` — and the reason its assertion is a substring match: Stryker rewrites string
literals into ternaries, so an adjacency regex over source text fails in the dry run before any mutant is
scored. Nothing about BC-09's own build state changed.
v1.1 - 2026-08-25: The first acceptance criterion for the story "`itemCategory` depth cap lives in the
resolver, and writes exist only on the Admin tier" said the ShopOwner and public tiers "never write"
`itemCategory`. The public tier still does not; the ShopOwner tier does, in one field, since
`holdItemCategory` landed. The criterion now states the claim that actually holds — no `itemCategory`
mutation outside the Admin resource service — and names the exception so a future grep does not read it as
a regression. The story stays `built`: what it was written to protect, the depth cap having exactly one
enforcement point, is untouched.
v1.2 - 2026-08-26: §6's first open question removed as a duplicate, not closed as answered here. It
restated `phase1/NFR.md` open question 1, which owns it; that question was closed 2026-08-26 when the
platform owner decided GDPR is in scope, and the six unimplemented obligations continue as NFR.md open
question 6. This context still owns no compliance decision, so a pointer replaces the restatement — the
same treatment [`PUBLIC_DISCOVERY_STOREFRONT.md`](./PUBLIC_DISCOVERY_STOREFRONT.md)'s duplicate got. §6's
second question, who owns publishing `marketplace-common` past `deploy-local.sh`, is untouched and still
live.
v1.3 - 2026-08-26, later the same day: **that second question closed.** The platform owner answered it
directly — he owns `marketplace-common` and every other repo here, this platform is a blueprint published
for the community, and `@axiumine/marketplace-common` goes to npmjs with him as the only publisher. That is
[`ADR-037`](../phase3/adr/ADR-037-marketplace-common-is-published-to-npm.md), which supersedes
[`ADR-015`](../phase3/adr/ADR-015-common-consumed-by-package-name-unpublished.md) **in part** — the
publication half only. ⚠️ **The question was also citing the wrong gap.** It pointed at `ADR-INDEX.md` §5's
*"where the sixteen repos get published, and under which org"*, which is about **git hosting**, not the npm
registry; the npm question had always been ADR-015 §Risks' own revisit trigger. §6 now cites what actually
owned it, and §5's bullet gained a clause saying ADR-037 does not close it. Also fixed on this pass: §3's
schema-builder `README.md` link, previously pointing at the workspace root's README, now points at
`BEs/marketplace-db-setup/lib/schemas/README.md`, the file the surrounding sentence is listing.

## 1. Goal

Keep every other context honest, in CI and, for the cheap checks, at commit/push time: coverage, mutation score, lint, Qodana, and the
immutable migration pipeline every context above builds its collections on. Produces no domain event —
pass/fail gate signals, migration `up`/`down` pairs, service-liveness probes only.

## 2. Scope

| In scope | Out of scope | Why |
|---|---|---|
| `.github/workflows/gates.yml` in all 17 repos (the code gates of the sub-repos; `marketplace-nginx` runs its own test suite, ADR-030; the parent its cross-repo self-tests, ADR-060), the light `.githooks/` and the `scorecard-floor` and `qodana` jobs (ADR-063) | Any domain resolver's business logic | This context proves correctness, never implements a feature |
| `BEs/marketplace-db-setup/migrations/` (immutable) + `lib/schemas/*.js` builders | Editing an applied migration | Immutability rule — a new shape is a new migration, not an edit |
| Each repo's `qodana.yaml`/`qodana.sh`/`stryker.config.mjs`/`vitest.config.mts` thresholds | Lowering any threshold to unblock a story | BCON-02, NFR-MA05 — the fix is always a test |
| `marketplace-services-status` (`server.ts`, `systemd.ts`, `monitor.ts`, `probe.ts`, `config.ts`) | Moving it back into the parent | A repo of its own, tracked as a submodule, since ADR-060, which supersedes ADR-025 |
| `core.hooksPath` wiring + each repo's `"postinstall"` script | Forge-side branch protection | Where these repos get published is the platform owner's open call (`docs/workflow.md` §Repo layout) |

## 3. Build state

**Built, and the gate-wiring itself is the newest work in this context (2026-08-07).**

- Hooks: every repo carries `.githooks/pre-commit` at mode `100755`; the fourteen TypeScript packages also carry
  `.githooks/pre-push`, which runs the node check and `yarn typecheck`.
- CI: every repo carries `.github/workflows/gates.yml`; the throwaway datastores of the suites come from
  `.github/tools/ci-datastores.sh`.
- Migrations: `BEs/marketplace-db-setup/migrations/` holds 7 files, oldest
  `20260301000000-create-admin.js`, newest `20260301000600-seed-demo.js` — six collection creates and
  one demo seed, no `collMod` anywhere (confirmed count and ordering on disk).
- Schema builders: `BEs/marketplace-db-setup/lib/schemas/` holds `account.js`, `admin.js`,
  `collection.js`, `company.js`, `encrypted.js`, `geo.js`, `item.js`, `itemCategory.js`, `shopOwner.js`,
  `user.js`, [`README.md`](../../../BEs/marketplace-db-setup/lib/schemas/README.md) (confirmed — this is the
  complete current set of schema builders).
- `marketplace-services-status` gate: `marketplace-services-status/src/server.ts`, `systemd.ts`, `monitor.ts`, `probe.ts`,
  `config.ts`, `types.ts` plus `marketplace-services-status/test/` holding `config.test.ts`, `monitor.test.ts`,
  `probe.test.ts`, `security.live.test.ts`, `security.test.ts`, `server.test.ts`, `systemd.test.ts` (7
  files, confirmed — matches the "7 test files, 379 tests" row in [`docs/frontends.md`](../../frontends.md) §Current suite sizes).
- Unit suites beside the end-to-end replay: `BEs/marketplace-db-setup/test/migrateMongoConfig.test.mjs`,
  `test/mongoUrl.test.mjs`, `test/encryption.test.mjs`, `test/migrationCalls.test.mjs` (confirmed
  present) — these are what let the 100% mutation threshold go in for db-setup.
- Decision record: [`docs/decisions/authorization-service-consolidation.md`](../../decisions/authorization-service-consolidation.md) (confirmed present) — the
  ADR-006-equivalent this context's AV01/AV02 stories trace to.

### 3.1 `credentialWriteRevokes.test.mts` — an enumeration test, and the Stryker trap in writing one

On 2026-08-13, the work that made a credential write revoke every session (see
[`SESSION_TERMINATION.md`](./SESSION_TERMINATION.md) §3.1) added a gate that is not a coverage or mutation
threshold and is easy to mistake for a convention: **each service that writes a credential carries its own
`test/credentialWriteRevokes.test.mts`, which reads its sibling mutation sources and fails when one of them
writes a password or a login email without calling `revokeAllSessionsForAccount`.** It is a *per-repo* file
by necessity — there is no cross-repo harness in these seventeen repos (the same residual accepted by the
token-handling work, see
[`token-handling-security-audit.md`](../../report/token-handling-security-audit.md) §3.4) — so adding the
file to a service is part of giving that service a credential write, and `marketplace-dev-public-resource`
got exactly that when it gained its own credential write.

⚠️ **The assertion matches by substring, not by adjacency, and that is a fix rather than laziness.** The
obvious form — a regex demanding the revoke call within N lines of the write — dies in Stryker's dry run:
the mutation gate rewrites string literals into ternaries, so the *source text the test reads* is no longer
the text a positional pattern was written against, and the suite fails before a single mutant is scored.
Asserting that the source contains both the write and the call keeps the gate honest about what it can
actually prove — that nobody added a credential write and forgot the teardown — without pretending to
verify an ordering the file cannot see. Anyone tightening this to a positional regex should expect the dry
run to break first, not the assertion to get stronger.

## 4. Stories

### 100% coverage on all four metrics gates every pull request, in all 15 packages   `built`
Technical story: statements/branches/functions/lines all-or-nothing, no partial-credit threshold.
**domains:** testing, backend, frontend
**Acceptance criteria:**
- `thresholds: { statements: 100, branches: 100, functions: 100, lines: 100 }` present in
  `BEs/dev/marketplace-dev-user-authenticated-resource/vitest.config.mts:43`, and the same shape repeats
  across the 9 services, `marketplace-common`, `marketplace-db-setup`, the 3 frontends and
  `marketplace-services-status` — traces NFR-MA01.
- The `gates` job of `gates.yml` runs `test:cov` before mutation in every package — read the workflow for the
  ordered step list.

### 100 Stryker mutation score gates every pull request, in all 15 packages   `built`
Technical story: coverage proves a line ran, mutation proves a wrong line would fail a test — both required.
**domains:** testing, backend, frontend
**Acceptance criteria:**
- `thresholds: { high: 100, low: 95, break: 100 }` present in each repo's `stryker.config.mjs` (confirmed
  `marketplace-services-status/stryker.config.mjs` on disk) — traces NFR-MA02.
- No `ignoreStatic` appears in any `stryker.config.mjs` on the platform — a genuine equivalent mutant is
  silenced with `// Stryker disable <Mutator>` plus a reason, never with `ignoreStatic` or a lowered
  `thresholds.break` (BCON-02).

### `marketplace-services-status` gate now actually runs, closing a silent-pass hole   `built`
**As a** platform admin, **when** `marketplace-services-status` changes, **I want** its coverage/mutation/Qodana
gates to run from that repo's own workflow **so that** a change to it is not merged unverified.
**domains:** testing, infra
**Acceptance criteria:**
- `marketplace-services-status/.github/workflows/gates.yml` runs `yarn typecheck`, `yarn test:cov` and
  `yarn test:mutation`, and its `qodana` job scans a `v*` tag (ADR-060, ADR-063; until ADR-060 the parent's
  hooks ran these gates, ADR-025). Traces NFR-MA03, NFR-MA04.

### A hook that cannot run is reported, not skipped   `built`
Technical story: git skips a hook without its executable bit with a hint and exit 0, which reads like a hook that
passed.
**domains:** infra, testing
**Acceptance criteria:**
- `./scripts/audit-check.sh` §7 fails on any of the seventeen repos whose `core.hooksPath` is not `.githooks` or
  whose `.githooks/pre-commit` is not executable (MC-15).
- `qodana.sh` stays mode `100755` in every repo that has one, so a manual scan runs.

### Migrations are immutable; a shape change is a new migration, never an edit   `built`
Technical story: the one deliberate exception (2026-08-04 rename) is recorded, not a precedent.
**domains:** database
**Acceptance criteria:**
- 7 files under `BEs/marketplace-db-setup/migrations/`, each named with an ascending timestamp prefix —
  confirmed on disk, oldest `20260301000000-create-admin.js`, newest
  `20260301000600-seed-demo.js`.
- A change to `lib/schemas/*.js` is followed by a full rebuild of every database that ran the affected
  migrations (`dbMarketplaceDev` dropped + replayed with `SEED_DEMO=true`, each repo's integration DB
  dropped by its own `globalSetup`) — no story here marks a schema edit "done" without that rebuild step
  named.

### `itemCategory` depth cap lives in the resolver, and writes exist only on the Admin tier   `built`
Technical story: a `$jsonSchema` cannot read another document, so "my parent has no parent" cannot be
expressed at the database layer — the resolver is the only place this invariant can hold.
**domains:** backend, database
**Acceptance criteria:**
- `itemCategoryAdd`/`itemCategoryUpdate`/`itemCategoryDel` exist only under
  `BEs/dev/marketplace-dev-admin-authenticated-resource/src/graphQLApi/schema/mutations/` — no
  `itemCategory` mutation exists on any other tier (grep confirms no such file outside the admin
  resource service). ⚠️ **Not "no other tier writes the collection":** `holdItemCategory`
  (`BEs/dev/marketplace-dev-authenticated-resource/src/lib/item/holdItemCategory.mts:41-53`) `$inc`s
  `__v` on one category inside every `itemAdd`/`itemUpdate` transaction, so the item write and a
  concurrent `itemCategoryDel` collide instead of skewing past each other. It reaches no domain field
  and no `idParent`, so it cannot file a category at a third level — the cap below still has exactly
  one enforcement point.
- A parent argument that is itself a subcategory (has its own `idParent`) is rejected before the write —
  cite the resolver's own rejection branch, not the collection validator, when marking this built.

### The three `*-authenticated-authorization` services stay three deployables, never merge   `built`
Technical story: decided against 2026-08-07, re-opening needs a fresh change request, not a refactor PR.
**domains:** backend, infra
**Acceptance criteria:**
- [`docs/decisions/authorization-service-consolidation.md`](../../decisions/authorization-service-consolidation.md) records the decision and its argument
  (confirmed present) — traces NFR-AV01.
- Each of the three services still calls `process.exit(1)` on an uncaught exception in its own
  `index.mts` — one process is one crash domain per tier; a story proposing a merged dispatcher on a
  tier value is a rejected design per this file, not an open option (BCON-06 territory — do not silently
  override a higher-ranked decision).

### Logout stays the one shared, tier-blind service   `built`
Technical story: safe specifically because it never re-reads a tier-specific collection.
**domains:** backend
**Acceptance criteria:**
- `marketplace-dev-authenticated-logout`'s `start()` connects Redis only, no MongoDB — confirmed by its
  documented absence of a `MONGO_TEST_*` block in [`docs/testing.md`](../../testing.md)'s integration-database list.
- All three frontends (`marketplace-admin`, `marketplace-shopowner`, `marketplace-user`) point their
  logout call at port 4030 — traces NFR-AV02.

### `engines.node` is `^26.13.1` in every repo with a `package.json`, enforced by the hooks and CI   `built`
Technical story: Yarn 4 does not enforce `engines`, so the hooks of the TypeScript packages select the
pinned node via nvm before they run `yarn` and block when it is missing; CI reads `.nvmrc`.
**domains:** infra, testing
**Acceptance criteria:**
- `BEs/dev/marketplace-dev-user-authenticated-resource/package.json:30-31` carries
  `"engines": { "node": "^26.13.1" }` — spot-checked on disk, matches [`docs/conventions.md`](../../conventions.md) §Node and package manager.
- `.githooks/pre-push` of the fourteen TypeScript packages reads `engines.node` and switches via nvm before
  shelling to yarn — traces NFR-PO01.

## 5. Dependencies

- Every other record — [`IDENTITY_ACCESS.md`](./IDENTITY_ACCESS.md),
  [`SESSION_TERMINATION.md`](./SESSION_TERMINATION.md),
  [`SHOPOWNER_ONBOARDING_APPROVAL.md`](./SHOPOWNER_ONBOARDING_APPROVAL.md),
  [`COMPANY_LEGAL_ENTITY.md`](./COMPANY_LEGAL_ENTITY.md), [`CATALOGUE.md`](./CATALOGUE.md),
  [`CATEGORY_TAXONOMY.md`](./CATEGORY_TAXONOMY.md),
  [`CUSTOMER_ACCOUNT_ADDRESSES.md`](./CUSTOMER_ACCOUNT_ADDRESSES.md) and
  [`PUBLIC_DISCOVERY_STOREFRONT.md`](./PUBLIC_DISCOVERY_STOREFRONT.md), plus the permanently-out-of-scope
  commerce boundary that
  [`ADR-038`](../phase3/adr/ADR-038-commerce-is-permanently-out-of-scope.md) records — depends on this one
  landing first in the sense that its gates are what make any of their "built" claims verifiable — but this
  context ships nothing new to any of them; it is infrastructure, not a feature they consume at runtime.
- `BEs/marketplace-common`'s own gate (coverage + mutation + `test:contract`) is a precondition for the
  **release** that carries an edit to a consumer — it runs in CI on the push and on the `v*` tag, and
  `yarn upload` comes after it is green; nothing enforces that order. BCON-07 still applies with the same teeth: a green gate in common is not
  a shipped change until the version is published *and* each consumer's range has moved (ADR-047).
- Parent workspace's own `core.hooksPath` has no `package.json`/`postinstall` script to restore it after a
  fresh clone — `git config core.hooksPath .githooks` must be run by hand there, unlike the 15 sub-repos that are
  packages.

## 6. Open questions

**One live, added 2026-08-28**, and two closed or owned elsewhere.

- **OPEN — Platform owner. Who reviews a newly-red advisory under a pinned scanner image, and who decides
  a `.trivyignore` line?** MC-12's gate is `trivy fs` in `aquasec/trivy:0.70.0`, HIGH and CRITICAL,
  production tree only, in the `gates` job of the fifteen repos with a `yarn.lock`. The
  image is pinned; its **advisory database is not** — it is fetched at run time, so a tree nobody has
  touched can go red between two runs. Nobody owns that event: `gates.yml` runs trivy on every pull request,
  every push to `main` and every `v*` tag, and **each of those is triggered by somebody pushing**. Nothing
  runs on a schedule, so a tree nobody touches stays green-by-silence for as long as nobody touches it, and
  the answer available to whoever finally does push is to fix the tree. The second half is the same gap one step further on — **there is no `.trivyignore`
  anywhere in the workspace**, so the first one written will set the precedent for who may suppress an
  advisory and on what evidence, with nothing to inherit. ⚠️ **This is the residual of question 3 in the
  record for the quality gates themselves, not a re-opening of it.** That question asked who owns the scan
  and whether it runs in CI; both halves are answered — it runs in CI for all fifteen gated trees, on
  every pull request and every push to `main`, and
  `trivy fs` replaced a Qodana inspection that queried no advisory feed (see
  [`docs/testing.md`](../../testing.md), `RISK_REGISTER.md` R21). What was never answered is what happens
  *after* the gate is working. Recorded here on 2026-08-28: MC-12 is this document's gate, so the question
  belongs to it rather than to another record.

- `NFR-CO02` (GDPR applicability) — tracked at [`phase1/NFR.md`](../phase1/NFR.md) §Open questions.
  Not decided here: this context owns only the secret-handling layers under NFR-CO01/NFR-SE12. A pointer,
  not a question — it restated NFR.md's own open question 1, which was closed on 2026-08-26 when the
  platform owner decided GDPR is in scope; what remains of it continues as NFR.md open question 6, and none
  of the obligations there falls to this context.
- No story here names who owns publishing `marketplace-common` past `deploy-local.sh` to a real npm
  registry. **Closed 2026-08-26 by
  [`ADR-037`](../phase3/adr/ADR-037-marketplace-common-is-published-to-npm.md).** The platform owner owns
  `marketplace-common` and every other repo in this workspace, and decided that
  `@axiumine/marketplace-common` is published to `registry.npmjs.org` with public access, by him
  personally, with no CI job and no delegation — this platform is a blueprint published for the community,
  and a shared library that 404s is a step only its author can perform. ADR-037 supersedes
  [`ADR-015`](../phase3/adr/ADR-015-common-consumed-by-package-name-unpublished.md) **in part**: the
  publication half only, since ADR-015 also carries the `deploy-local.sh` bridge and the GPL-3.0-or-later
  licence decision, and neither is touched by a registry.
  ⚠️ **`deploy-local.sh` is deleted, by [`ADR-047`](../phase3/adr/ADR-047-a-common-change-ships-as-a-published-release.md)
  on 2026-08-30**: the platform owner ruled that publishing is the only route an edit takes to a consumer.
  Every consumer running the last *published* build is the wanted state, because that build is the one
  their `yarn.lock` names and the one another machine can reproduce — and what closes the gap between
  releases is a release. BCON-07 in §5 keeps its teeth for the half that did not change: a commit in
  common is not a shipped change.
  ⚠️ **This question is about the npm registry and nothing else.** It is ADR-015 §Risks' own revisit
  trigger. [`phase3/adr/ADR-INDEX.md`](../phase3/adr/ADR-INDEX.md) §5's *"where the seventeen repos get
  published, and under which org"* is a different gap — **git hosting**, ADR-031's territory — which is
  still open and which ADR-037 does not close; §5 carries a clause saying so, so the two cannot be
  conflated.
