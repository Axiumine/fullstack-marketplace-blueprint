# Marketplace — workspace root

[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/Axiumine/fullstack-marketplace-blueprint/badge)](https://scorecard.dev/viewer/?uri=github.com/Axiumine/fullstack-marketplace-blueprint)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/15609/badge)](https://www.bestpractices.dev/projects/15609)

> [!WARNING]
> **Work in progress — this software is not tested yet.** It has never run outside a developer
> workstation: no real deployment, no load test, no security review, no upgrade path. Parts of the
> platform are deliberately unbuilt, and anything here — schemas, endpoints, configuration, file
> layout — can still change without notice. Whatever automated gates this repo runs, treat the result
> as unproven: do not point it at real users or real data.
> Read [`docs/PRODUCTION_HARDENING.md`](./docs/PRODUCTION_HARDENING.md) before taking any of it further.

Multi-tenant marketplace — many independent shops, one platform. The catalogue is domain-neutral:
nothing in `item` / `itemCategory` presumes what is sold, and no vocabulary that presumes a product
type belongs in it. Everything is named in English — identifiers, collections, routes, UI text,
comments.

This directory is the parent workspace of all Marketplace repos (polyrepo, seventeen of them), published at
<https://github.com/Axiumine/fullstack-marketplace-blueprint>. Since ADR-031 it tracks the sixteen
sub-repos as submodules with relative URLs, so `git clone --recurse-submodules` rebuilds the whole
workspace over whichever transport you clone with — see [`docs/workflow.md`](./docs/workflow.md) §Cloning the workspace, which
also covers the detached-HEAD trap that follows every `git submodule update`.
**Running it for the first time: [`SETUP.md`](./SETUP.md)** — prerequisites, the database cluster, the
CSFLE key, the shared secrets, migrations and demo data, the nine services, the three frontends, nginx.

Start from [`CLAUDE.md`](./CLAUDE.md); it
routes to [`docs/architecture.md`](./docs/architecture.md), [`docs/data-model.md`](./docs/data-model.md), [`docs/frontends.md`](./docs/frontends.md), [`docs/testing.md`](./docs/testing.md),
[`docs/workflow.md`](./docs/workflow.md) and [`docs/conventions.md`](./docs/conventions.md), and to
[`docs/devprotocol/phase3/adr/ADR-INDEX.md`](./docs/devprotocol/phase3/adr/ADR-INDEX.md) for the rationale behind every decision below.

**This file is the gate policy** — which layer blocks what, and what the mutation rollout found.

## Backend datasource matrix

Which datasource each backend service actually connects to and uses at runtime. The two columns are
the datasource adapters `@axiumine/koa-utils` ships and this platform wires
(`dataSources/MongoDB`, `dataSources/Redis`).

Legend: ✅ connected and used · ❌ not used.

|Service|Port|Tier|MongoDB|Redis|
|---|---|---|---|---|
|`marketplace-dev-public-authorization`|4028|public|✅|✅|
|`marketplace-dev-public-resource`|4027|public|✅|✅|
|`marketplace-dev-authenticated-authorization`|4029|ShopOwner|✅|✅|
|`marketplace-dev-authenticated-resource`|4026|ShopOwner|✅|✅|
|`marketplace-dev-authenticated-logout`|4030|all three|❌|✅|
|`marketplace-dev-admin-authenticated-authorization`|4025|Admin|✅|✅|
|`marketplace-dev-admin-authenticated-resource`|4024|Admin|✅|✅|
|`marketplace-dev-user-authenticated-authorization`|4031|User|✅|✅|
|`marketplace-dev-user-authenticated-resource`|4032|User|✅|✅|

The **Port** column is reproducible: `grep -m1 '^PORT=' <repo>/env` in each service returns the
number above.

⚠️ The services do **not** bind `127.0.0.1` — they bind every interface (`::`), on purpose; see
[`docs/architecture.md`](./docs/architecture.md), *Ports and binding*.

Support packages (not servers):

|Package|MongoDB|Redis|
|---|---|---|
|`marketplace-common`|✅ (mongoose models)|❌|
|`marketplace-db-setup`|✅ (migrate-mongo)|❌|

### `marketplace-dev-authenticated-logout` — the Redis-only service

It is the one service with **no MongoDB dependency at all**: logout only reads and deletes the two
Redis session hashes (`<REDIS_KEY>refresh:<token>` and `<REDIS_KEY>access:<token>`). Consequences:

- `start()` connects `RedisConnect()` only; `disconnectAllDatabases()` calls `RedisDisconnect()` only.
- `MONGODB_URI` is **not** in `REQUIRED_ENV_VARS` and is absent from the `env` template.
- Its integration project (`test/integration/*.itest.mts`) boots the real server against the real
  Redis cluster and needs **no Mongo instance** to run.
- `mongoose` is still a **devDependency**, and must stay one: `src/lib/authorizationLogoutHandler.mts`
  imports `IContextRefresh` from koa-utils, whose `.d.mts` does `import { Types } from 'mongoose'`.
  That is a type-only import erased at emit — nothing loads mongoose at runtime — but the repo sets
  `skipLibCheck: false`, so removing the package makes `tsc` (hence `yarn dev` and `yarn build`) fail
  with `TS2307: Cannot find module 'mongoose'`.

### The env gates, and what they do not check

`checkRequiredEnv()` now agrees with the matrix: every service that connects to Mongo lists
`MONGODB_URI` in its `REQUIRED_ENV_VARS`, and `marketplace-dev-authenticated-logout` — the one that
does not connect — does not list it. The two authorization services that used to boot without it, and
fail later inside `MongoDBConnect()` instead of naming the variable, no longer do.

Presence is one of two passes. Each service also declares an `ENV_SHAPES` map and calls
`assertEnvShape()` from `@axiumine/marketplace-common`, which refuses a value of the wrong *kind* — a
port with a typo in it, `true` where koa-utils compares against `'1'`, a `mongodb://` URI in the Redis
slot. Presence is checked first and shape second, so a boot that is missing a variable says so rather
than complaining about the format of one nobody has written yet.

⚠️ **Neither pass knows what the rest of the fleet was pointed at.** A plausible value of the right
shape — the right-looking password for the wrong server — passes both and always will. That residual
is the open half of `RISK_REGISTER` R04.

### How this table was verified

Per service, over `src/` (not docs, not `package.json`):

```bash
cd BEs/dev
for d in marketplace-dev-*/; do
	echo "### ${d%/}"
	grep -rhoE '(RedisConnect|MongoDBConnect)\(' "$d/src" | sort -u
	grep -rhoE 'koa-utils/dataSources/[A-Za-z]+' "$d/src" | sort -u
done
```

A `package.json` dependency is **not** evidence of use — the seven services share a copy-pasted
dependency block, so unused adapters and clients are listed everywhere. Read the connect calls.

Last verified: 2026-08-07 (all nine services).

## Test quality gates

Two different questions are gated, and they are not the same question:

|Gate|Question it answers|Tool|
|---|---|---|
|coverage|did a test **execute** this line?|vitest, v8 provider|
|mutation|would a test **fail** if this line were wrong?|Stryker|

100% coverage with weak assertions is the normal failure mode, and the coverage number cannot see
it. Mutation testing is what falsifies it: Stryker rewrites `src/` one small change at a time
(`true` → `false`, a string literal → `""`, a block → `{}`) and re-runs the suite. A mutant that
*survives* is an edit to the source that no test noticed.

### "Three times over" — the coverage layers

The 100%-on-every-metric coverage rule is not written down once. It is written down in **three
independent places**, each able to fail on its own (Qodana only at a tag release):

|Layer|Where|Blocks what|
|---|---|---|
|test run|`vitest.config.mts` → `test.coverage.thresholds`|`yarn test:cov` exits non-zero|
|static scan|`qodana.yaml` → `failureConditions.testCoverageThresholds` (`total`/`fresh` = 100)|the `qodana` job of a `v*` tag, or a manual `./qodana.sh`|
|CI|`.github/workflows/gates.yml`, the `gates` job|the required check is red and `main` takes no merge|

All three read the same run — vitest, v8 provider, `coverage.include` over `src/**/*.mts`,
lcov into `coverage/lcov.info`. That `include` is load-bearing: without it the v8 provider
reports only the files a test imported, so a source file no suite loads is absent from the
report rather than listed at 0% and the 100% threshold passes straight over it
([`RISK_REGISTER`](./docs/devprotocol/phase5/RISK_REGISTER.md) R07).

### The hooks are light, and the gates run in CI

The git hooks stop only what is cheap to stop before it leaves the machine
([`ADR-063`](./docs/devprotocol/phase3/adr/ADR-063-light-git-hooks-gates-run-in-ci.md)):

|Hook|Where|Checks|
|---|---|---|
|`pre-commit`|all seventeen repos|`main` branch guard, env-line shape, secret path and value scan; in the packages also the `yarn.lock` public-registry check|
|`pre-commit`|the fourteen TypeScript packages|also, when a relevant path is staged, `yarn typecheck`; and eslint + `prettier --check` on the staged files, except in `marketplace-services-status`, which has no lint|
|`pre-push`|the fourteen TypeScript packages|node version check, `yarn typecheck`|
|`commit-msg`|all seventeen repos|message format|

`marketplace-db-setup`, `marketplace-nginx` and this workspace have no `pre-push` hook. No hook runs
semgrep, trivy, a test suite, coverage, mutation, the Scorecard floor or Qodana. `SKIP_MAIN_GUARD=1` lifts
the branch guard alone; `--no-verify` lifts a whole hook.

Every gate is in `.github/workflows/gates.yml`, on every pull request and every push to `main`, and in the
package repositories on every `v*` tag too (on a tag without the mutation run and the contract test). `main` requires the `gates` check in all seventeen repos
(ADR-055). What runs there, per repo class:

|Repo class|`gates` job|
|---|---|
|the thirteen linted sub-repo packages|semgrep → trivy → `lint:check` → `typecheck` → `test:cov` → `test:mutation` → `test:contract` where declared (`marketplace-common`)|
|`marketplace-db-setup`|semgrep → trivy → `test:cov` → `test:mutation`; it declares no lint and no type check|
|`marketplace-services-status`|semgrep → trivy → `typecheck` → `test:cov` → `test:mutation`|
|this workspace|`scripts/*-selftest.sh`|
|`marketplace-nginx`|`test/run.sh`|

Two more jobs sit beside it:

- **`scorecard-floor`** — all seventeen repos, pull requests and pushes to `main`: Scorecard v5.7.0 held
  against `.scorecard-floor`. **Not a required check.** It grades the repository's state on GitHub, not the
  diff of a pull request.
- **`qodana`** — the fifteen repos with a `qodana.yaml`, on a `v*` tag only, after `gates`. It reads
  `QODANA_TOKEN` from the owner's Infisical (project `marketplace`, folder `/<repository name>`) with the
  job's OIDC token. `./qodana.sh` still runs a manual local scan with a token in `.env`.

The suites that need real datastores get throwaway ones from `.github/tools/ci-datastores.sh`: a MongoDB
replica set with the `MONGO_TEST_*` users, a three-master Redis cluster with an ACL user held to
`marketplaceDev:itest:*`, and a clone of `marketplace-db-setup` for the migrations
(`MARKETPLACE_DB_SETUP_DIR`). Coverage and mutation therefore run in full in every package.

A Dependabot pull request runs all of its jobs on the self-hosted runners labelled `dependabot-ci`, never on
a GitHub-hosted or a LAN runner, and PR-Agent skips it.

`enforce_admins` stays **false**, so a direct `git push` to `main` is not blocked by the check: the gates run
on it after it has landed.

**Semgrep runs first in the `gates` job, in all fifteen projects that carry a ruleset.** ⚠️ A ruleset is
not a gate until something calls it: fifteen `semgrep/` directories once sat beside a `semgrep` and a
`semgrep:ci` script in every `package.json` with nothing that ran either, and `marketplace-db-setup` kept a
chain without the step after the other fourteen had gained it, until ADR-055 put the gates in CI. It runs
first because at ~3 s it is cheaper than the rest by an order of magnitude. It scans **files git already
tracks**, which in a CI checkout is everything.

**Trivy runs second, over every repo with a `yarn.lock`.** It is the answer to a question nothing else on
this platform was answering: semgrep and Qodana both read the code *written* here, and neither reports on the
code *installed* here. Qodana looked like it did — `VulnerableLibrariesLocal` is armed in every
`qodana.yaml` — but that inspection is a ~0.03 s offline heuristic that queries no advisory feed and reports
zero on every repo, while the class that does query one (`VulnerableLibrariesGlobalInspection`) ships in the
same image and appears in no profile and in no scan log this workspace has ever produced. A check that cannot
report is indistinguishable from a passing one, which is the same failure the fifteen unrun `semgrep/`
directories were.

Not the package manager's own audit, and ⚠️ **the reason changed on 2026-08-27.** This paragraph said yarn 1 aborts the
whole run over the unpublished `@axiumine/marketplace-common`. It does not any more — the package is
published (`ADR-037`), and `yarn audit` in `marketplace-dev-public-resource` then completed under Yarn 1: **734 packages
audited, 80 advisories**, or **268 and 28** with `--groups dependencies`. Yarn 4 renames the command `yarn npm audit`
and gives it `--environment` for the same narrowing; that has not been re-measured here (`ADR-059`) and it is still not the gate.
`npm audit` wants a `package-lock.json` nothing here has. Trivy reads `yarn.lock` natively, in a pinned
container, and **suppresses devDependencies by default** — which is the property that makes the gate
keepable rather than the one everybody learns to bypass: an advisory in something only `yarn build` loads
does not block a merge. HIGH and CRITICAL only, matching `qodana.yaml`'s own critical 0 / high 0.

⚠️ **The threshold was not tuned to green the current tree, and the current tree is not green.**
`marketplace-dev-public-resource` blocks on `axios@0.21.4` — ten HIGH advisories, R49 on the risk register
— and every other repo passes. That is the gate reporting, not the gate misconfigured: the fix is the
upgrade, not a `.trivyignore`, and there is no `.trivyignore` anywhere in this workspace. ⚠️ The database
updates independently of the pinned image tag, so a tree that is clean today can go red tomorrow with no
commit in between.

⚠️ It is **not** a second copy of Qodana's SAST. Qodana runs JetBrains inspections; semgrep runs the
vendored registry packs plus each repo's own `semgrep/custom.yml`, whose two secret-in-logs rules —
auth token, reset secret — are this platform's own and no general-purpose linter
knows them. `marketplace-nginx` is the one gated repo with no ruleset and therefore no such step; it
ships no code.

The secret guard of `pre-commit` opens with **check 0**, the only check on the platform that reads the
*working tree* rather than the staged index: it blocks when a repo's `.env`, `env` or `env.shared` holds a
value broken across two physical lines — the failure that silently truncated all ten `KEYGRIP_KEY_*` values
on 2026-08-09 (`.claude/SECRETS.md` §3, R05b) — or an unquoted value holding whitespace or a `#`, which
dotenv and direnv do not read the same way (R05), or a tail that reads as its own `KEY=VALUE` line —
`kJ3xQ==` is one, and base64 padding makes them.

`marketplace-db-setup` runs a shorter chain, and the omission is a decision rather than a gap. **No lint and
no type gate**, because it is the one repo on the platform with no `eslint.config.js`, no `.prettierrc` and no
TypeScript at all — its content is applied migrations, which are immutable, so a formatter that rewrites them
is the wrong tool. Qodana still *inspects* those files, which is the part worth having.

⚠️ **A coverage or mutation gate over migrations only means something because the suite is not only the
replay.** An end-to-end `up()`/`down()` against a real database, on its own, measures whether every
migration got added to a list — not whether any schema is right, and a mutation score over it would be
noise. Five suites is what makes the number real: `test/mongoUrl.test.mjs` and
`test/migrateMongoConfig.test.mjs` cover the URL and config builders as plain units,
`test/encryption.test.mjs` drives the four CSFLE guards a healthy environment never trips, and
`test/migrationCalls.test.mjs` freezes the ordered driver-call log of every migration in both directions
— that last one is what makes mutation testing worth anything here, because it is the only suite that can
tell two migrations apart when they leave the same database behind. 100% on all four coverage metrics and
**mutation score 100 over 788 mutants**. The replay suite needs a database up: CI starts one, and a local
`yarn test:cov` needs Mongo reachable too.

**`marketplace-services-status` gates itself, since ADR-060.** Until then it was a directory of this
workspace, and until 2026-08-07 it carried a `qodana.yaml`, a `stryker.config.mjs` and a 100% coverage
threshold with **nothing that ran any of them**. Three configs, zero enforcement, and the appearance of a
gated project. ADR-025 wired this workspace's hooks to it, ADR-060 moved those gates into the repo, and
ADR-063 moved the slow ones to its `gates.yml`:

|Where|Gates|Scope|
|---|---|---|
|`.githooks/pre-commit`|secret guard, then `yarn typecheck`|the type check only when a non-`.md` path is staged|
|`.githooks/pre-push`|`yarn typecheck`|every push|
|`.github/workflows/gates.yml`|`yarn semgrep:ci` → trivy → `typecheck` → `test:cov` → `test:mutation`|every pull request, push to `main` and `v*` tag|

Note the missing gate: **no lint**, for the same reason as `marketplace-db-setup` —
`marketplace-services-status` has no `lint` script. The type check is its own step: `yarn typecheck` reads
`test/` as well as `src/`, while the `yarn build` inside `test:cov` compiles `src/` alone.

First live run of the mutation gate: **1102 killed / 1 timeout / 0 survived, score 100.00 in 52 s**
(`config.ts` 305 mutants, `server.ts` 434, `systemd.ts` 199, `monitor.ts` 148, `probe.ts` 16). Reaching it
meant deleting eight guards no input could reach — a `typeof value === 'string'` in front of a `Set#has`, a
`.toLowerCase()` the WHATWG URL parser had already applied — which is the same "delete the dead code"
verdict `marketplace-db-setup` reached, one repo over.

⚠️ **The status app has a Qodana Cloud project of its own.** It uploads to `MP Service Status` (`xPKXD`). Its
token is the one in the Infisical folder named after the repository; a manual `./qodana.sh` reads it from
`.env` and fails closed when it is missing.

**This workspace ships no package.** It has no `package.json`, so no `"postinstall"` script re-runs
`git config core.hooksPath .githooks` here — the fifteen sub-repos that are packages restore that setting
on a fresh or changed `yarn install` (Yarn 4 never runs `prepare`, and an unchanged install runs nothing).
After a fresh clone of this directory, run `./scripts/bootstrap.sh` — it arms all seventeen repos and is
safe to re-run — or this workspace's branch guard and secret guard are simply off.
`./scripts/audit-check.sh` §7 is how you find out which repos are in that state, and it has to be a check
rather than a gate: in an unarmed repo, the hook that would complain is the one that is off.

Lint went in last, and its absence had already cost something. `lint` and `lint:check` existed in all nine
linted repos and no hook called either, so eslint and prettier were the only tools here whose verdict
nothing enforced — while `eslint.config.js`, `.prettierrc` and `.prettierignore` were also missing from the
backend `RELEVANT_PATHS`, so a commit touching only them skipped every other gate too. Both holes are
closed: `gates.yml` runs `yarn lint:check` over the whole tree, `pre-commit` checks the staged files, and the
three configs are in the filter. It is the cheapest gate and the only one that can fail on a file the others
are perfectly happy with — the next `yarn lint` rewrites it regardless.

**Qodana runs once per release, in CI, on a `v*` tag** (ADR-063). The job checks out with full history,
takes the `coverage/lcov.info` the `gates` job uploaded and passes it as `--coverage-dir`, so no suite runs
in the job that holds the token. ⚠️ A repository that pushes no tag is never scanned, and the job is not yet
proven: no tag has been pushed since it landed. A finding surfaces after the tag exists, and a tag never
moves, so the fix ships as the next version.

Two details that make the difference between a gate and the appearance of one:

- **`severityThresholds` is what binds the inspection results.** Without it Qodana prints
  `✗ Found N new problems` and still exits 0, so `testCoverageThresholds` is the only condition that
  can fail a run — and vitest already enforces that, leaving the scan with nothing of its own to block
  on. Verified on `marketplace-common`: a run reporting a **High** `JSVoidFunctionReturnValueUsed` exited 0,
  and 255 once the two keys were added. `critical: 0` / `high: 0` is now in every `qodana.yaml`,
  `marketplace-db-setup`'s included — and that file now carries `testCoverageThresholds` as well, so
  severity is no longer the only condition its scan can fail on. `@axiumine/koa-utils` already had it.
- **A missing prerequisite blocks, it does not warn and continue.** A hook on the wrong Node, a `qodana.sh`
  with no `QODANA_TOKEN`, a CI job that cannot read its secret — each exits non-zero. A gate that steps
  aside when it cannot run is the hole it exists to close, reopened one condition lower.

What the severity gate found the moment it existed: **14 High findings across all seven services**, every
one of them `ES6PreferShortImport` on the integration tests' `from '../../src/index.mts'`. The advice is
wrong here — the shortened form was applied and the suite run, and it fails with
`Cannot find module '/src'` — and every service already carried an exclusion saying exactly that. It was
scoped to `test/integration/index.itest.mts` alone, so `startFailure` and `shutdown` kept
reporting into a scan that exited 0 regardless. The scope is now the `test/integration` directory, and
the rescan that followed put all seven back at **exit 0** with nothing above Moderate left (1–4 each,
`DuplicatedCode` and `JSDeprecatedSymbols`, deliberately advisory).

`marketplace-db-setup` was the last repo never scanned — its `qodana.sh` exited at the empty-token check
(`QODANA_TOKEN missing or empty in .env`) with no output at all, a 0-byte log and exit 1 that reads like a
crash rather than a missing credential. The token now exists and the first real scan has run, against
Cloud project `ObD0L` (`db-setup`), which is its own project like every other repo's. (This line read
`9kVqd` until 2026-08-07; every report the repo has ever uploaded, from the first scan on 2026-08-04
onwards, went to `ObD0L` — the id is printed by the CLI at the end of each run and in
`.qodana/results/open-in-ide.json`, which is where to check it rather than trusting a doc.)

It failed, and the failure is worth recording because the shape recurs. **51 problems, 15 of them High,
and 45 of the 51 in one file: `setup/mongodb.js`** — `CommaExpressionJS` ×8, `UnnecessaryLabelJS` ×6,
`ThisExpressionReferencesGlobalObjectJS` ×1, `BadExpressionStatementJS` ×30. Every one is a false positive
of the same kind: that file is a **mongosh runbook**, not JavaScript. `use dbMarketplaceDev` is a shell
command; a JS parser reads it as a label plus a bare expression and reports both halves. Its sibling
`setup/redis.txt` is the same kind of file and escapes the whole thing only by being named `.txt`.

The fix was four `exclude` entries in `qodana.yaml`, each **scoped to that one path** and each carrying its
reason — deliberately not a blanket exclusion of the file, because `HardcodedPasswords` must keep firing
there: that runbook really does carry live credentials. The rescan came back **exit 0**, 6 problems, all
Moderate `DuplicatedCode` (four migrations, which duplicate on purpose, and the migration test).

⚠️ That is a symptom fix and the config says so. The root cause is the extension, and the next JS
inspection added to the profile will need a fifth entry. Renaming to `setup/mongodb.txt` kills the class
outright, and is the better move whenever the doc references and the `-name '*.js'` glob in that repo's
semgrep script can move with it.

### Linter version, CLI version, and one Cloud project per repo

Three settings that are invisible until they disagree, and none of them fails loudly when they do.

|Thing|Where it is pinned|Current|
|---|---|---|
|linter image|`qodana.yaml` (`image:` here, `linter:` in koa-utils)|`jetbrains/qodana-js:2026.2`|
|CLI|the machine, a hand-installed `.deb` (dpkg only, no apt repo)|`2026.2.0`|
|GitHub action|`.github/workflows/qodana.yml` — koa-utils only|`JetBrains/qodana-action@v2026.2`|
|CLI in CI|the `qodana` job of `gates.yml` in the marketplace repos, pinned by version and SHA-256|`v2026.3.3`|

The linter decides which inspections run, so two repos on different tags are not being held to the
same rules. A CLI *older* than its linter still scans, but prints `You are using a non-compatible
Qodana linter …` and keeps going. Bump the action tag alongside the image: `v2026.1` ships the 2026.1
CLI, which reintroduces that mismatch in CI after you have fixed it locally.

⚠️ **One Qodana Cloud project per repo, and nothing enforces it but the token.** The project a report
lands in is decided entirely by `QODANA_TOKEN` — not by the repo name, not by `qodana.yaml`. Paste one
repo's token into another and both upload into the same project, where their baselines and report
histories interleave and neither is trustworthy. That happened here: `marketplace-common` carried
`marketplace-dev-public-resource`'s token and had been uploading into `oDKeo` while its own project sat
empty. Fixed 2026-08-01. To check a repo, read the `qodana.cloud/projects/<id>` line the scan prints
and confirm the id is that repo's own — one project per repo, one distinct id each.

Every sub-repo that ships code carries a `qodana.yaml` — all fifteen — and is scanned by its own repo's
`qodana` job. The sixteenth sub-repo, `marketplace-nginx`, ships no code and so has no Qodana config; what
it has instead is a `gates` job running `test/run.sh`, which is the gate that fits what it does ship.
**Every repo is gated by something in CI, and that is the invariant to keep.** A new repo without a config
and without a `gates.yml` is silently outside every layer described above.

⚠️ **All fifteen have a config and a project of their own to upload it to** — verified 2026-08-27 from
the `.qodana/results/open-in-ide.json` each repo's last scan left behind. This paragraph used to name
four that had a config and nowhere to send it (`marketplace-services-status`, `marketplace-user` and the
two `*-user-authenticated-*` services, all built after the first Cloud projects were created); they are
`xPKXD`, `dXO5E`, `B5NEV` and `eobk1`. The full repo → project table is in [`docs/devprotocol/phase1/SYSTEM_CONTEXT.md`](./docs/devprotocol/phase1/SYSTEM_CONTEXT.md)
§5.12. **Do not point a new repo at an existing repo's token** — that is exactly the interleaving
described above, and it is the reason each of the fifteen has its own.

### The mutation layers

|Layer|Where|Blocks what|
|---|---|---|
|mutation run|`stryker.config.mjs` → `thresholds.break: 100`|`yarn test:mutation` exits non-zero|
|CI|`.github/workflows/gates.yml`, the mutation step|the required check is red and `main` takes no merge|

Only two layers, not three: **Qodana has no mutation gate**, so the `gates` job is the only thing
standing between a weakened assertion and `main`. It runs lint, then coverage, then mutation, and
fails on any of them.

Neither number may be lowered. When mutation goes red the fix is a stronger assertion, a deleted
dead branch, or — only for a mutant provably unable to behave differently on any reachable input —
a `// Stryker disable next-line <Mutator>: <why>` in the source with the reachability argument
written above it.

Rolled out first in `marketplace-dev-authenticated-logout`, whose `COVERAGE.md` is the reference write-up
(scope decisions, equivalent mutants, and why `rejects.toThrow()` is the assertion that hides the
most bugs). **Rollout is complete as of 2026-08-07**: every package that ships code is at mutation score
100 with `thresholds.break: 100` and a blocking gate — the nine services, `marketplace-common`,
`marketplace-db-setup`, the three frontends and `marketplace-services-status`.

### What the rollout actually found

Every package was already at 100% coverage. None was at 100% mutation score:

|Package|Mutation score before|
|---|---|
|`marketplace-common`|45.95%|
|`marketplace-db-setup`|52.92%|
|`marketplace-dev-authenticated-resource`|85.09%|
|`marketplace-dev-admin-authenticated-authorization`|90.32%|
|`marketplace-dev-public-authorization`|96.47%|

`marketplace-common` reached 100 with **zero changes to `src/`** and zero Stryker disables — every one of
its survivors was a weak assertion, not a defensible piece of code. The gaps behind them were real:
the embedded company sub-document had no type or required checks at all, and the `LoginSubDocSchema`
pre-save hook never asserted the field name it passes to `isModified()`.

⚠️ **Do not add `ignoreStatic` to a Stryker config.** A mutant in module-load-time code throws during
Vitest's file-collection phase, before any test runs; Stryker cannot attribute the failure to a test
and reports **Survived** even though the suite did fail. That artifact is indistinguishable from a
real survivor and invites `ignoreStatic` as the fix, which then deletes whole classes of mutant from
the run — here it masked a wipe of `RESET_PWD_PATHS` to `{}`. The flag was briefly set in all seven
services on exactly that misdiagnosis and has since been removed from all of them. The real fix is a
dynamic `await import()` inside a `beforeEach`, so the throw lands inside a test that can fail.
`beforeEach`, not `beforeAll`: a throw in `beforeAll` marks dependent tests *skipped* rather than
failed, and the vitest-runner does not count a skipped test as a kill either.

⚠️ **The same root cause has a second face: a top-level `const` is evaluated once per process.**
Stryker switches the active mutant **per test**, so a module that was loaded before the switch hands
every test the *unmutated* value however thoroughly the test asserts it. That was 54 of
`marketplace-db-setup`'s 62 survivors — the const bodies in `lib/schemas/`, one for one, while the
shapes built inside a *function* body died on the first run because those re-execute per call. Read a
`Survived` in a pure-data module as "my test never saw the mutant", not as "my assertion is too weak":
the fix is to evict the module from the loader cache **inside** the test, with an `evictLib()` over
`require.cache` under CommonJS or a dynamic `await import()` in `beforeEach` under ESM.

And a survivor that no eviction can kill is usually telling you the code is dead. No test can
distinguish `maximum: 180` from `maximum: -180` in a constant nothing imports, so an unkillable mutant
in an exported-but-unreferenced value means the thing is orphaned and the fix is to delete it — that is
how `COORDINATE_DECIMAL` was found in `lib/schemas/geo.js`, left behind when the migrations that
restated it were deleted along with a since-removed collection. Deleting code is a legitimate way to clear
a mutant; lowering `thresholds.break` never is.

## License

GPL-3.0-or-later — see [LICENSE](./LICENSE), the unmodified text of the GNU General Public License,
version 3. The copyright notice is below rather than in that file: GitHub's licence detector needs `LICENSE`
to match the FSF's text closely, and a long header on it would drop the match below the detector's threshold
([ADR-056](./docs/devprotocol/phase3/adr/ADR-056-the-license-file-is-the-pristine-gpl-text.md)).

marketplace workspace root for <https://github.com/Axiumine/fullstack-marketplace-blueprint>

Copyright (c) 2026 Giovanni Manzoni <dev@giovannimanzoni.com>

This program is free software: you can redistribute it and/or modify it under the terms of the GNU
General Public License as published by the Free Software Foundation, either version 3 of the
License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without
even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU
General Public License for more details.

You should have received a copy of the GNU General Public License along with this program. If not,
see <https://www.gnu.org/licenses/>.
