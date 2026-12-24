# Backend architecture

Nine hand-rolled **Koa 3** servers, each mounting **Apollo Server 5** at one path via
`@as-integrations/koa`. Entry always `src/index.mts`. ESM (`.mts` → `.mjs`), Node `^26.13.1`.

GraphQL is the whole API in eight of the nine. The exception is `marketplace-dev-public-resource`,
which also mounts a `@koa/router` at `src/middleware/router/index.mts` with prefix `/check`:

- `GET /check/`
- `GET /check/verify-email/:email/:hash` (ShopOwner)
- `GET /check/verify-email-user/:email/:hash` (User)

Those three are the only REST endpoints on the platform.

## Services — tier (who) × concern (what)

| Service | Port | Tier | Concern |
|---|---|---|---|
| `marketplace-dev-public-authorization` | 4028 | public | `login`, `loginAdmin`, `loginUser` |
| `marketplace-dev-public-resource` | 4027 | public | public catalogue reads, customer registration, verify-email |
| `marketplace-dev-authenticated-authorization` | 4029 | ShopOwner | token lifecycle |
| `marketplace-dev-authenticated-resource` | 4026 | ShopOwner | domain data, item CRUD, uploads |
| `marketplace-dev-authenticated-logout` | 4030 | **all three** | logout |
| `marketplace-dev-admin-authenticated-authorization` | 4025 | Admin | token lifecycle |
| `marketplace-dev-admin-authenticated-resource` | 4024 | Admin | domain data, `itemCategory` CRUD, moderation, **session administration and key custody** |
| `marketplace-dev-user-authenticated-authorization` | 4031 | User | token lifecycle |
| `marketplace-dev-user-authenticated-resource` | 4032 | User | account, personal data, addresses |

**authorization** = refresh-token cookie → Redis session → mints tokens. No business queries.
**resource** = `Authorization: Bearer access:<token>` header → Redis lookup → serves domain GraphQL.
Only resource services carry `sharp`, `clamscan`, `file-type`, `graphql-upload`.

Put a new domain query/mutation in a **resource** service. Touch **authorization** only for the token
lifecycle.

⚠️ **The logout row is not a typo** (ADR-005). One service serves every tier, because its resolver
deletes the Redis keys by token *content* and never asks which collection minted them. All three
frontends point at 4030.

⚠️ **The Admin resource row carries two concerns that are not domain data**, and that is a recorded
decision rather than drift: `sessions` / `reuseEvents` / `revokeSession` / `revokeAllSessions` read and
write another tier's Redis sessions, and `keygripStatus` / `keygripRotate` / `keygripRetire` / `keygripResweep` administer
the platform's cookie-signing keys and the platform-wide sign-out a retirement performs. Both are Admin-tier admin tooling and both are answered here rather than
by a tenth deployable — see [`docs/decisions/admin-session-tooling-placement.md`](./decisions/admin-session-tooling-placement.md), which also states
what would reopen it.

### Ports and binding

Ports are reproducible: `grep -m1 '^PORT=' <repo>/env` gives the number above. Frontends are `3043`
(admin), `3044` (shopowner), `3045` (user). No `src/index.mts` supplies a default, so a service with
neither `.env` nor `PORT` in the environment fails to start — the committed `env` template is the only
place to read the intended value from, so it has to stay accurate.

⚠️ **Services bind the wildcard address, not `127.0.0.1`** (ADR-022). Each calls
`httpServer.listen({ port })` with no host, so Node binds `::` (every interface). Every integration
suite fetches `http://127.0.0.1:<port>`, so narrowing the bind breaks all nine. There is no `HOSTNAME`
knob — `hostname:` is not a `net.Server.listen` option.

⚠️ **`marketplace-user`'s `serve.mjs` is the one deliberate exception and binds loopback** — it has no
authentication of its own, and reaching it directly bypasses every nginx rate limit and cache rule in
front of it.

### nginx

**No nginx is installed on this machine** (no `/etc/nginx`, no binary in `PATH`), but the configuration
it would run is checked in, in its own repo at the **workspace root**: `marketplace-nginx/`. Read
[`marketplace-nginx/README.md`](https://github.com/Axiumine/marketplace-nginx/blob/main/README.md) before touching it.

One instance, three hostnames, one vhost each — the apex for the public site and the customer account
area, `shopowner.` and `admin.` for the two panels. TLS terminates there and only there; the eleven
upstream processes speak plain HTTP on loopback ports. It is a repo of its own rather than a directory
inside one of the service repos because it is the only artefact that is not per-service: the three vhosts
share the upstream table and the rate-limit zones, and the same `logout` service answers on all three
hosts. It carries no `package.json`, so it has no lint, coverage, mutation or Qodana gate; its `gates`
job runs `test/run.sh` on every pull request and push to `main`, and its only checking hook,
`.githooks/pre-commit`, is the platform's branch and secret guard (ADR-030, ADR-063).

⚠️ **`proxy_cookie_flags ~ secure httponly samesite=strict;` in `marketplace-nginx/snippets/proxy-backend.conf` is
the only thing on the platform that sets `Secure` on the session cookie.** koa-utils ships
`secure: false` with a comment saying to rewrite it at the edge. Nothing fails without nginx in front —
the cookie simply goes out replayable over plain HTTP.

`marketplace-nginx/test/run.sh` runs the whole thing in a throwaway container: `nginx -t`, then every assertion in `test/suite.sh`
against a live nginx and stand-in backends. It is the only way to test any of this, since there is no
nginx here.

`marketplace-user/docs/nginx/` used to hold a customer-only copy of this. It is gone — that folder is
now a pointer, and its README says what was wrong with the files it held.

## Auth model

Opaque tokens + Redis sessions. **Not JWT** (ADR-003), despite a stale `JWT` type in `schema.graphql`.

- Refresh token: Koa signed cookie (Keygrip SHA-512), httpOnly. The signing keys are **not** environment
  variables: they are one AES-256-GCM-wrapped record in Redis that each signing service unwraps with
  `KEYGRIP_KEK` at boot, refusing to start if it cannot (ADR-034).
  **They also reach a running process, without a restart.** An admin rotates or retires through the
  Admin API, which rewrites the record and publishes on `<REDIS_KEY>keygrip:rotated`; each of the five
  signing services re-reads and unwraps it for itself — the message is a nudge and never carries key
  material — and rebuilds its `Keygrip`, reassigning `app.keys` so in-flight requests finish against the
  array they started with. A timer re-reads every `KEYGRIP_POLL_MS` (5 minutes) in case a message was
  never delivered, and restamps this service's row in `<REDIS_KEY>keygrip:holders` either way, which is
  what makes that table a heartbeat rather than a record of last adoption. **Measured propagation on the
  Dev stack: 37 ms for a rotation, 8 ms for a retirement, to all five services** — the 5 minutes is the
  ceiling for a lost nudge, not the mechanism ([`report/keygrip-rotation-propagation.md`](./report/keygrip-rotation-propagation.md)).
  Rotation adds a key and removes only keys that stopped signing more than `SESSION_CAP_DAYS_REMEMBERED`
  (30) days ago, so it can log nobody out — the clock runs from a key's demotion, not from its minting,
  which is ADR-034's amendment of 2026-08-28. Retirement removes one regardless of age, which is its
  purpose. ⚠️ **A retirement also ends every live session on the platform, the retiring admin's included** —
  the three account collections walked account by account after the compare-and-set write, ADR-034's
  amendment of 2026-08-31. That is what closed R47: a service that has not yet adopted the retirement still
  verifies the signature, then finds no session behind it and answers 498. **Rotation is the routine lever
  and retirement is the incident one** — they are not interchangeable, and only one of them costs every
  customer their session ([ADR-034](./devprotocol/phase3/adr/ADR-034-keygrip-keys-live-in-redis-wrapped-under-a-kek.md)).
- Access token: `Authorization: Bearer access:<token>` header, validated against Redis.
- `checkUserAuthorizationDisDel` in marketplace-common gates on `deleted` / `disabled`. `shopOwner`
  also has `waitApprov` (manual approval gate, `checkShopOwnerApproval` in marketplace-common — refused
  at login on 4028 and again on every refresh on 4029, so parking a shop owner ends a session already
  open within one access-token lifetime) and `onboardingStep` / `onboardingDone`. `user` has
  **no** `waitApprov` — customers self-serve — but both collections refuse an account whose
  `emailVerify.valid` is false: `tryLoginUser` inline for `user`, `checkShopOwnerEmailVerified` (in
  marketplace-common) for `shopOwner`. Both return the same generic error as every other failure, so
  neither can be used as an enumeration oracle. ⚠️ That check is `=== false`, never `!== true`: an
  **absent** `emailVerify` means the account was Admin-provisioned and never asked to confirm anything,
  and collapsing the two would lock out every shop owner created before self-registration existed — *a
  seller registers themselves and waits for an admin*,
  [`phase5/SHOPOWNER_ONBOARDING_APPROVAL.md`](./devprotocol/phase5/SHOPOWNER_ONBOARDING_APPROVAL.md) §4.
- ⚠️ **A self-registered shop owner carries both flags, and they come down by different hands.** Since
  *a seller registers themselves and waits for an admin* shipped, the public site has a seller registration
  (`shopOwnerRegister`, 4027) that writes
  `waitApprov: true` alongside the unconfirmed address: the activation link clears the verification, an
  admin clears the approval, and `tryLoginShopOwner` checks them in that order — verification first,
  because it is the one the person at the keyboard can act on. `shopOwnerAdd` on the Admin service writes
  no `waitApprov` at all, deliberately: an admin creating the account by hand *is* the approval.
- Passwords: bcrypt via `@node-rs/bcrypt`, `SALT_ROUNDS=14`.

### What one session is made of

A login mints two tokens and three facts that outlive both of them. `newSessionLineage` stamps them once
and no rotation moves any of them (`marketplace-common/src/others/newSessionLineage.mts:31`):

- **`familyId`** — a `randomUUID()`, derived from neither token. Every refresh key of that login joins
  `<REDIS_KEY>family:<familyId>`, so one login is addressable as a whole and not only as its current
  token pair.
- **`originalLogin`** — the epoch millisecond the login happened, which is what makes the cap absolute
  rather than sliding.
- **`sessionCapDays`** — `1` by default, `30` when the login carried `rememberMe: true`
  (`SESSION_CAP_DAYS_DEFAULT` / `SESSION_CAP_DAYS_REMEMBERED`, `src/others/sessionLifetime.mts:20,35`).
  An absent or non-boolean argument resolves to the **shorter** one, so an omitted flag fails towards a
  shorter session. The cookie's `Max-Age` is untouched by any of this: it stays `REFRESH_TOKEN_EXPIRY`,
  and the cap is a comparison in `resolveAuthorizationSession`, not a cookie attribute.

  ⚠️ **Decided 2026-08-28.** `setLoginCookies` is not edited;
  the cookie's `Max-Age` stays at `REFRESH_TOKEN_EXPIRY`, and the cap above is enforced purely by that
  comparison — asserted by an integration test that seeds a default-cap session with an `originalLogin`
  two days old and gets a refusal while the cookie is still physically valid. The unfinished
  `// if remember me, generate ?` comment in `@axiumine/koa-utils`'s `setLoginCookies` is the abandoned
  cookie-side approach this reasoning replaced, and is **not** what this server-side-cap decision revives: read on its own,
  that comment looks like unfinished work waiting to be picked back up, which would re-introduce the cap
  as a cookie attribute. It stays as dead prose in koa-utils; the cap is, and remains, a server-side
  comparison, by design.

Three mechanisms read those facts, and each is a whole answer to one audit finding:

- **Rotation is one-shot.** The consumed refresh token is tombstoned at `<REDIS_KEY>used:<sha256(token)>`
  holding its `familyId` *before* the session is deleted, so the key never passes through a state where
  it is neither live nor known-consumed. Presenting a consumed token inside `GRACE_SECONDS` (10) answers
  a retry — that is a page's two tabs racing, not an attacker — and past it is a replay:
  `revokeSessionFamily` deletes every member of the family set and appends to `<REDIS_KEY>reuse:<tier>:<accountId>`,
  the trail the admin console reads. The access session of the rotated refresh token is deleted in the
  same pass, so the pre-rotation bearer stops working at rotation rather than at its own expiry. It is
  found by the `accessKey` field the refresh hash carries — stamped at login, re-stamped by every rotation
  — and not only by the token the client presented, so the deletion also happens on the reload path, where
  the in-memory access token is gone and the refresh arrives with no `Authorization` header.
- **The absolute cap is enforced on refresh.** `now - originalLogin > sessionCapDays * 86400000` throws the
  same `throwRefreshTokenExpiredOrDeleted()` every other refusal throws — no new error class, nothing a
  client can tell apart — and revokes the family on its way out.
- **An account can be found from its `_id`.** `<REDIS_KEY>idx:<tier>:<accountId>` is a hash with one field
  per live session, the field name being the refresh session's key body and the value `{ tier, mintedAt }`,
  each field `HEXPIRE`d to its own session's remaining cap. It exists because this platform may not run
  `SCAN` or `KEYS` (BCON-08), and it is what makes "end every session of this account" possible at all:
  a password or email change ([`phase5/SESSION_TERMINATION.md`](./devprotocol/phase5/SESSION_TERMINATION.md) §3.1),
  a status transition, or an admin pressing revoke.

⚠️ **Only refresh sessions are indexed, and a revocation now ends both halves of each one it finds**
(R54, closed 2026-08-13). The index files refresh sessions alone and does not need to file more: every
refresh hash records the key of the access session minted beside it (`accessKey`), so
`revokeAllSessionsForAccount` and the admin's `revokeSession` read that field and delete the access half
**before** the session that names it — the field lives inside the hash being deleted, so the other order
reads nothing. Family revocation reached both halves already, its set holding the pair every rotation files.
Until this landed, a password change, a status transition or a revoke left the account a working bearer
token for the rest of its 30–91 minutes. What is *not* closed by it is the `disabled` flag flipped with no
revocation behind it: that is still re-read on refresh and nowhere else, which is a statement about a
different write. One further residual is measured rather than assumed: revocation is per-account, so it
cannot reach a session whose account id it does not have. Both are recorded in
[`report/live-auth-path-observation.md`](./report/live-auth-path-observation.md) §6, which also records the
orphaned access token that this arrangement replaced.

### Per-tier session assertion (ADR-004)

Every session hash carries a `tier`, and every service asserts its own. Three pieces, all in
`marketplace-common`: the `TIER` constant (`admin` | `shopOwner` | `user`, `src/others/Tier.mts`), the
tier written into the hash at login and carried through every refresh, and
`assertTier(actual, expected)` (`src/others/assertTier.mts`) called in each service's auth middleware.

Three properties are load-bearing and must not be "simplified":

- **A missing `tier` is invalid, not a wildcard.** Rejected by `actual !== expected` with no branch of
  its own. Fail closed.
- **403, not 401.** The caller authenticated correctly, it simply authenticated somewhere else. A 401
  tells the client to refresh its way out, which it cannot.
- **`REDIS_KEY` stays shared on purpose.** All nine services share `REDIS_KEY=marketplaceDev:`.
  Per-tier prefixes would break the single logout service, which finds a session by token content
  alone. The tier assertion is the layer that holds even if a prefix is ever reused by mistake.
  A prefix naming a namespace the seed never wrote into is refused at boot by all nine since
  2026-08-31: the five signing services fail in `loadKeygrip`, the four resource ones in
  `assertRedisNamespace`, which reads the record's presence and unwraps nothing. A fleet that agrees
  on the *same* wrong prefix still passes — that is `RISK_REGISTER` R04, and no check a service runs
  against itself can see it.

### Session keys are digests, and the transport is not encrypted

Two facts about the Redis leg, stated together because each is only half the picture. The key shapes
themselves, and what is on disk, are in [`data-model.md`](./data-model.md) §Redis.

- **The key is a digest.** A session lives under `<REDIS_KEY><sha256('access:'+token)>`,
  built by `sessionKeys.mts` in `marketplace-common` and nowhere else. Before that the key *was* the
  token, so a `MONITOR` transcript, a dump or the append-only file was a list of live credentials in
  plain text. **Reads no longer fall back to the old shape**: the raw-key read path, its
  `dual-read-hits` counter and `DUAL_READ_REMOVE_AFTER` were deleted on 2026-08-14, so the digest is now the only name
  a session has and a key that *is* a token resolves to nothing. The window the fallback existed for never
  opened — the cutover was never deployed, and the counter read zero on the only cluster there is.
- ⚠️ **The connection is plaintext `redis://`, and since 2026-08-28 that is a deployment choice rather
  than a constraint.** Every service `env` sets `REDIS_IS_CLUSTER=1`, and koa-utils built that branch's
  `createCluster` rootNodes with a hardcoded `redis://` scheme up to and including `7.0.0` — so the
  session hash, `_id`, `email` and `tier` included, crossed the wire in the clear on every request.
  `7.1.0` took the scheme out of its source: `redisNodeUrl()` builds each rootNode as `rediss://` when
  `REDIS_TLS` is exactly the string `true`, `defaults.socket.tls` follows it so the nodes discovered
  *behind* the rootNodes are not left plaintext, and `resolveRedisUrl()` refuses a non-`rediss://`
  `REDIS_URL` at module load rather than upgrading it silently. All ten repos that depend on the
  package are on `^7.1.0` since that day.
  ⚠️ **Nothing here sets the flag, so nothing on the wire moved.** No `env` template carries
  `REDIS_TLS`, no `REQUIRED_ENV_VARS` list mentions it, and the dev Redis in `marketplace-docker-DBs`
  serves no TLS listener — the leg is exactly as cleartext as it was the day before. This is still
  **R45**, open for a new reason: the blocker moved from an external package to a deployment that has
  to serve TLS and be told to use it. `test/redisScheme.test.mts` in `marketplace-common` is what
  caught the release — all three of its cases failed on the bump — and it now asserts the shape of the
  capability, so a version that quietly reverts it fails there too. Whether the traffic is nonetheless
  confined to a trusted network **stopped being an open question on 2026-08-28**:
  [`ADR-039`](./devprotocol/phase3/adr/ADR-039-production-topology-cloudflare-app-host-trusted-datastore-segment.md)
  — superseding **ADR-032**, which had recorded it as owed — puts the Redis cluster and MongoDB on a host
  of their own, on a private LAN segment reachable only from the application host, and the platform owner
  has declared that segment **trusted**. It is confined, then, and still in the clear: the trust bounds who
  can be on the wire and encrypts nothing, so **R45 stays open** at a lower score rather than closing. What
  shuts it is now a provisioning step — a TLS listener on the cluster, certificates for it, and
  `REDIS_TLS=true` in nine `env` files — rather than a release nobody here controls.
  ⚠️ **The exact match is deliberate and it is also a foot-gun**, so since 2026-09-06 one thing here
  watches it: `./scripts/env-fingerprint-sweep.sh` refuses a `REDIS_TLS` spelt anything but `true` or
  `false` (MC-26, `audit-check.sh` §16). Widening the read to a truthiness test is the wrong fix —
  every deployment that wrote `false` would get TLS it never asked for — so the guard sits outside the
  code, where a deployment that believes it encrypted the leg and merely typed `TRUE` is caught.

### Shared authorization body (ADR-006)

The three `*-authenticated-authorization` services share their body and keep their ports. The session
lookup, the account re-read and the token rotation are `resolveAuthorizationSession`,
`findAccountForSession` and `refreshSessionTokens`; each service supplies only its own `TIER.*`
constant, its own model and its own projection.

- **Merging the three into one process is settled, against.** Do not re-open it as a refactor.
- **`marketplace-common` has a Koa/GraphQL-shaped surface**, consumed by three of the nine services
  but deployed to all nine — an edit there is wider than it looks. `vitest.mutation.config.mts` must
  inline both `@axiumine/marketplace-common` and `@axiumine/koa-utils`, or a `vi.mock` of a
  koa-utils subpath silently stops intercepting.

## Observability

Sentry, one `src/instrument.mts` per service, loaded through `node --import` so the SDK is installed
before the modules it wraps. **An empty `DSN` means no `Sentry.init` at all** — the `.env` default, and
shape (A) of the three [`SETUP.md`](../SETUP.md) §7 supports.

- ⚠️ **Nothing in these repos configures TLS for the collector, and nothing may.** A collector behind a
  certificate this machine does not already trust is reached with `NODE_EXTRA_CA_CERTS=/path/to/ca.pem`,
  from outside the process. A `rejectUnauthorized: false` — which all nine services carried until
  *certificate verification is on, in all nine services*
  ([`phase5/TELEMETRY_EGRESS_HARDENING.md`](./devprotocol/phase5/TELEMETRY_EGRESS_HARDENING.md) §4) — travels
  inside a copied `.env` and downgrades a real deployment with nothing failing to say
  so. `no-restricted-syntax` in each `eslint.config.js` refuses the shapes that bring it back.
- **The SDK's blanket PII flag is absent, not `false`.** Decided 2026-08-10 by the platform owner, on two
  grounds. `adminUpdatePwd` takes `passwordOld` and `passwordNew` as GraphQL arguments and the flag
  attaches request bodies — every request here is a GraphQL POST, so the body *is* the envelope carrying
  both passwords in clear. And `personalData` on `shopOwnerAdd` / `shopOwnerUpdate` is CSFLE-encrypted at
  rest under ADR-029; attaching bodies would put those values in telemetry in plaintext, defeating
  encryption at rest from the observability layer. `databaseQueryData` and `stackFrameVariables` are the
  same leak by other routes — a deterministic CSFLE lookup value is plaintext in the query, and a
  resolver frame can hold a decrypted document or a live token.
- **Nothing needed for debugging is lost.** `graphQL.document` stays on, with literal values redacted at
  collection time, so the exception, the stack, the transaction name and the query *shape* still arrive.
  `graphQL.variables` does not: on this surface the variables are the passwords and the personal data.
- ⚠️ **`dataCollection` lists every category on purpose.** `resolveDataCollectionOptions` picks its base
  as `dataCollection != null ? DEFAULTS : <legacy mapping>`, and `DEFAULTS` is fully permissive — so
  supplying the option at all flips the base, and **an omitted category is an enabled category**. A short
  `dataCollection` reads like a tightening while switching request bodies, cookies and unfiltered headers
  on. Do not shorten it.
- **No network-derived value reaches telemetry**, on either event type. `userInfo: false` stops the SDK
  inferring a client address for `event.user`, and `sentryBeforeSend` (marketplace-common,
  `src/others/sentryBeforeSend.mts`) is wired as **both** `beforeSend` and `beforeSendTransaction` in all
  nine services to remove what configuration cannot: `httpServerSpansIntegration` writes the client
  address, the user agent and both peer addresses straight onto the server span, outside the
  `dataCollection` machinery entirely. ⚠️ **Both hooks or neither** (*the scrubber runs on every event type
  and covers every bag that carries data*): the SDK routes transaction
  events to the second one alone, and those attributes are on the transaction, so wiring only `beforeSend`
  means a `tracesSampleRate` switches the redaction off. The scrubber also strips both `Authorization`
  headers and cookies in both directions, in both the header spelling and the `_`-normalised span
  spelling, deletes `event.request.data` outright, and clears `message` and `data.arguments` from every
  breadcrumb. The SDK's own sensitive-key filtering is a second layer and a minor-version implementation
  detail — never a reason to shorten the scrubber's list.
  ⚠️ **Since `marketplace-common` 4.6.2 (2026-10-18) the list also removes `http.query` and `url.query`**, the
  bare query string as a span or breadcrumb attribute, from every bag the scrubber walks. Until then it did
  not: at `@sentry/node` 10.75.0 the SDK shipped both keys despite `urlQueryParams: false` and the scrubber
  passed them. 10.76.2 gates them SDK-side, so the two entries are the second layer of exactly the kind the
  paragraph above describes, and the guarantee no longer depends on the SDK version. The URL-valued keys
  (`url`, `url.full`, `http.url`, `http.target`) are unchanged and keep their path. The nine services and
  the three browser frontends moved to 4.6.2 in their lockfiles on the same day; the frontends wire the same
  scrubber on both hooks through the `./others/sentryBeforeSend` subpath export, so the two keys apply there too,
  though none of the browser envelopes of the 2026-08-11 capture recorded either.
- ⚠️ **The request body is stopped at capture time, not at send time** (*the request body never reaches
  Sentry*). `dataCollection.httpBodies`
  reaches the `http.request.body.data` span attribute and nothing else; the event field is written by the
  requestdata integration, which hard-wires `include.data = true`. The gate that works is
  `httpIntegration({ maxIncomingRequestBodySize: 'none' })`, passed in every service — the option name on the
  wrapper, forwarded to `httpServerIntegration`'s `maxRequestBodySize`. **The inner spelling on the outer
  integration is a silent no-op**, since the options object is not validated, so the `"medium"` default
  simply stays.
- **`environment` is explicit, `process.env.NODE_ENV ?? 'unknown'`** (*Sentry's environment matches the
  deployment*). Absent, the SDK labels every
  event `production`, which is what a Dev stack was measured doing. The fallback is not `development`: an
  unset variable on a deployed box would then be labelled the one thing it is least likely to be.

### What each `dataCollection` category replaced

The blanket flag was a two-value shortcut, and the SDK still maps it internally — `@sentry/core`,
`utils/data-collection/defaultPiiToCollectionOptions.js`, read at **10.69.0** and byte-identical at
**10.75.0**, at **10.76.2** and at **10.78.0**. The middle columns are what
the nine services resolved to before this hardening pass, so the table is the migration path as well as the record:

| Category | Flag absent or `false` | Flag `true` | Configured here |
|---|---|---|---|
| `userInfo` | `false` | `true` | `false` |
| `cookies` | deny-list of PII-ish name snippets | `true` | `false` |
| `httpHeaders` | the same deny-list, per direction | `true` both directions | `false` both directions |
| `httpBodies` | `[]` | all four targets | `[]` — **spans only; the event body is stopped by `maxIncomingRequestBodySize`** |
| `urlQueryParams` | the same deny-list | `true` | `false` |
| `graphQL` | `{ document: true, variables: true }` | identical | `{ document: true, variables: false }` |
| `genAI` | `{ inputs: false, outputs: false }` | both `true` | `{ inputs: false, outputs: false }` |
| `databaseQueryData` | `false` | `true` | `false` |
| `stackFrameVariables` | `true` | `true` | `false` |
| `frameContextLines` | `7` | `7` | `7` |

Three rows are worth reading twice. **`graphQL.variables` is on in both branches**, so removing the flag
would have left the variables — the passwords and the personal data on this surface — arriving as before.
**`stackFrameVariables` is on in both branches** too, and a resolver frame holds decrypted documents and
live tokens. And `frameContextLines` is `7` here rather than the `DEFAULTS` `5`, because both legacy
branches use 7 to match the ContextLines integration: stack context is unchanged by this hardening pass.

⚠️ **The version is pinned by a test, not by a comment.** Every claim above was read out of `node_modules`
at 10.69.0, none of it is a documented API contract, and the flag is removed outright in v11.
`test/sentryVersionGuard.test.mts` in each of the nine services and in `marketplace-common` asserts the
installed `@sentry/node`, `@sentry/core`, `@sentry/node-core`, `@sentry/opentelemetry` and
`@sentry/server-utils` against that exact version and fails on any bump, naming this section in its failure
message (*the next Sentry major will not silently reopen this*, risk **R42**). `node-core` joins `node` and
`core` because it owns `httpServerIntegration`, where the request-body default lives and where the option the
services pass is really read; it ships on its own version line. `opentelemetry` and `server-utils` joined at
10.76.2: `@sentry/node` pins both exactly, so they move in lockstep with it, and the `opentelemetry` change of
that bump is URL filtering of the same kind as `node-core`'s. Each is code the reading covers at the pinned
version, so each is asserted. The exact version rather than the major, because the
sensitive-key filtering that arrives as a second layer is a minor-version implementation detail.

⚠️ **Three bumps have been admitted, and each was admitted on a reading, not on a changelog.** The guard's header
comment holds all three comparisons, so the next bump starts from them.

**10.69.0 → 10.75.0, 2026-09-20.** The guard fired on Dependabot's bump, and the pin moved only after both
releases' published tarballs were compared file by file. Every file the table and the claims above rest
on was byte-identical between them: `defaultPiiToCollectionOptions.js`, `filtering-snippets.js`, `DEFAULTS`
and the base-selection line of `resolveDataCollectionOptions.js`, `@sentry/core`'s
`integrations/requestdata.js`, and `@sentry/node-core`'s `httpServerIntegration`,
`httpServerSpansIntegration` and `http/index`. The one change inside the audited surface was additive:
`httpHeaders` now also accepts a boolean or an allow/deny object as shorthand for both directions, and the
`{ request: false, response: false }` the services pass still resolves through `??` to both `false`.
**No `dataCollection` category was added** — the change that would have mattered most here, since an
omitted category is an enabled one, so a new one would have arrived collecting.

**10.75.0 → 10.76.2, 2026-10-18.** The second reading came out differently: **two files of the audited
surface are not byte-identical this time**, and the bump is admitted anyway because what changed only narrows.
From 10.75.2 the SDK wires `dataCollection.urlQueryParams` into every URL it collects — `event.request.url`, the
server span's `url.full`, `http.url` and `http.target`, the outgoing `url.query` and `http.query` — through new
`filterCollectedUrl` and `filterUrlQuery` modules. The two files are `@sentry/core`'s `integrations/requestdata.js` and
`@sentry/node-core`'s `httpServerSpansIntegration`. With `urlQueryParams: false`, which every service sets, the
query string is removed from values 10.75.0 sent raw; the filter falls back to the unfiltered behaviour only when no
client exists, and `include.query_string` can now also be forced on by an explicit `requestDataIntegration` option,
which no service sets. Still byte-identical: `DEFAULTS` and the base-selection line of
`resolveDataCollectionOptions`, `defaultPiiToCollectionOptions`, `filtering-snippets`, `types/datacollection`,
`utils/request`, `filterCookies`, and `node-core`'s `httpServerIntegration` and `http/index`. **No `dataCollection`
category was added.** `@sentry/opentelemetry` and `@sentry/server-utils` move with `@sentry/node`, which is why the
guard asserts five packages. The tarballs of all five matched the registry's integrity hashes.

That reading of the tarballs was made by three independent auditors and challenged by two skeptics, and then it was measured:
[`report/sentry-10-76-2-url-query-capture.md`](./report/sentry-10-76-2-url-query-capture.md) replays one request through
the services' `Sentry.init` options under both releases with seven planted sentinels. **At 10.75.0 the query string still
shipped despite `urlQueryParams: false`** — the inbound `token=…&user=…` in the server transaction's `http.query`, the
outgoing `?apikey=…` in the client span's `url.query` and `http.query` and in two breadcrumbs. **At 10.76.2 those five
fields are gone, and nothing was added.** The other URL fields carried no query in this probe at either version. The
`Authorization` header, the cookie, the body and the forwarding address are in no envelope at either version. The
measurement is one route shape; the reading remains the evidence for the files no probe ran.

**`marketplace-common` 4.6.2, 2026-10-18.** The probe also showed that the scrubber, at 4.6.1, passed the five
fields untouched, so the release that followed removes `http.query` and `url.query` itself and corrects the
JSDoc that had said `urlQueryParams: false` gates only `event.request.query_string` (the corrected comments ship in
`dist/`, since `removeComments` is off). The nine services and the three frontends lock it. One running
service was then measured, not a replay: `marketplace-dev-public-resource` at `@sentry/node` 10.76.2 and
`marketplace-common` 4.6.2, with the same seven sentinels sent as a query string, headers, a cookie and a body,
against a local collector. **No sentinel is in any of its ten envelopes**, on an error event and on transactions,
and no key matching `/query/i` exists; a positive control through the `Host` header shows the search is not blind.
⚠️ **What that run does not show:** which layer removed a value (only what reached the wire was read), anything about
the other eight services, or an outgoing call with a query string — so 4.6.2's own two entries are covered by
`marketplace-common`'s unit tests and not by this run, since at 10.76.2 the SDK no longer emits those keys. The shipped
configuration sets no `tracesSampleRate` and sent no transaction until one was exported in the launching shell. See
[`report/sentry-10-76-2-url-query-capture.md`](./report/sentry-10-76-2-url-query-capture.md) §7.

**10.76.2 → 10.78.0, 2026-11-14.** The third reading is the plainest of the three: **nothing in the audited surface
changed.** Two releases lie between the pins, 10.77.1 and 10.78.0; 10.77.0 was never published. Every file the claims
above rest on is byte-identical between 10.76.2 and 10.78.0, in the esm and cjs builds and in the types where a file
has them: `DEFAULTS` (the same hash) and the base-selection line of `resolveDataCollectionOptions`,
`defaultPiiToCollectionOptions`, `filtering-snippets`, `filterKeyValueData`, `filterCookies`, `filterCollectedUrl`,
`filterUrlQuery`, `filterQueryParams`, `types/datacollection`, `utils/request`, `@sentry/core`'s `requestdata`
integration and its `data: true`, `@sentry/core`'s `server-subscription` (the `"none"` test on the body size),
`@sentry/node-core`'s `httpServerIntegration`, `httpServerSpansIntegration` and `http/index`, and `@sentry/node`'s own
`integrations/http.js`, the file where `maxIncomingRequestBodySize` is renamed to `maxRequestBodySize`, which the guard
had not named before. **No `dataCollection` category or option was added**: the eleven keys of the type are the same.
What did change is span lifecycle, client-report accounting and packaging, and none of it reads or filters a body, a
header, a cookie, a client address or a query string. A response that closes without finishing now ends an Express layer
span with status `cancelled`, and an aborted outgoing HTTP or undici request ends its span without the error status;
`@sentry/core` counts dropped spans, removes one dropped-item client report from `scope`, maps the metric category to
`trace_metric`, drops the `previous_response_id` fallback of the OpenAI conversation id, changes one SQL regex and caps
the tunnel handler at 20 MiB, a handler `src/instrument.mts` never configures. A sampled-out error is now dropped before
the event processors run, which cannot apply while no `sampleRate` is set. `@sentry/node-core`'s ContextLines now reads
only files with a source extension, so `frameContextLines: 7` can only yield less context, never more, and `.mts` frames
still match; its `modules` integration, in the cjs build only, now resolves versions on the pnpm and Bun layouts. As at
10.76.2, `@sentry/node` pins `@sentry/core`, `@sentry/node-core`, `@sentry/opentelemetry` and `@sentry/server-utils`
exactly, so all five packages move in lockstep: `opentelemetry` changed only in its version and a peer range,
`server-utils` only in the Express listener above. Dependency ranges tightened and no package was added or removed —
`@opentelemetry/api` is now `>=1.9.1 <1.10.0`, and node-core's `@opentelemetry/instrumentation` and
`@opentelemetry/exporter-trace-otlp-http` peers stop below 0.300.0.

⚠️ **Unlike the second reading, this one was not measured.** It is an audit of the published tarballs of the five
packages at both releases and nothing more: no end-to-end replay was run, and the measurement in
[`report/sentry-10-76-2-url-query-capture.md`](./report/sentry-10-76-2-url-query-capture.md) was not repeated, so the
reading is the whole of the evidence. ⚠️ **The pin is per repo, and the repos do not all stand at the same one.** On
2026-11-14 the guard asserts 10.78.0 in five of the nine services — `marketplace-dev-admin-authenticated-authorization`,
`marketplace-dev-authenticated-logout`, `marketplace-dev-public-authorization`,
`marketplace-dev-user-authenticated-authorization` and `marketplace-dev-user-authenticated-resource` — and still asserts
10.76.2 in the other four and in `marketplace-common`, each of which moves only when its own guard is re-pinned.

### What the logs actually contain — measured, 2026-08-11

Two investigations ran against the running Dev stack and produced findings. **Read them before trusting the
rest of this section**, because they correct two of its claims.

- [`report/log-sink-inventory.md`](./report/log-sink-inventory.md) (*investigation: what do the application
  and access logs actually contain*) — every sink, and what a token,
  a cookie, a signing key or a client IP can do in it. The nine application logs are clean on every planted
  marker. The nginx access log carried the account email and the one-time verify/reset hash, because the
  mailed links are GETs with `:email/:hash` in the path — ✅ **fixed 2026-08-11** (*the mailed links stop
  writing a live credential to the access log*), which redacts
  the tail of all four link shapes, and the `Referer` beside it, in `conf.d/05-logging.conf`. Four, not the
  two the probe drove: two of them have no `location` block at all. The Redis password is in the container argv. No
  Docker log driver is bounded and no repo pins nginx's retention. **The `error_log`'s hard-coded
  `client: <address>` prefix is on five of five request-scoped entries at the shipped `warn` — level is not
  the discriminator, having a request context is.**
- [`report/sentry-event-capture.md`](./report/sentry-event-capture.md) (*investigation: capture one real
  Sentry event and read it*) — one real event, built and
  transmitted by the real transport into a local collector.

⚠️ **Three corrections this section owed to that second finding. All three are closed:**

- ✅ **`httpBodies: []` does not keep the request body out of an event.** It gates the
  `http.request.body.data` *span* attribute only. `@sentry/core` 10.69.0 hard-wires `include.data = true`
  for events (`integrations/requestdata.js:27-28`) and the write-time gate is `httpIntegration`'s
  `maxIncomingRequestBodySize`, default `"medium"`. A captured event carried a plaintext password in
  `event.request.data`. **Fixed 2026-08-11** (*the request body never reaches Sentry*): the option is passed at `'none'` in all nine
  services, and the scrubber deletes the field as a second layer. The paragraph above about `adminUpdatePwd`
  describes what is now prevented.
- ✅ **`beforeSend` is not called for transaction events**, and `beforeSendTransaction` was configured
  nowhere. The client address `httpServerSpansIntegration` writes onto the server span therefore shipped
  unredacted the moment a `tracesSampleRate` was set. No **backend** service sets one, which is the only
  thing that kept the measured shape latent there. `http.user_agent`, `net.peer.ip` and `net.host.ip` were
  in the same position and were not in the scrubber's key list. **Fixed 2026-08-11** (*the scrubber runs on
  every event type and covers every bag that carries data*): both hooks
  carry the same function, the three keys joined the list along with both `user-agent` header spellings, and
  the fixture was rebuilt from the captured transaction's 28 attributes.
- ✅ **The three frontends wire the same scrubber.** All three set `tracesSampleRate: 0.1`
  (`src/instrument.ts`), and when this section was first written none configured `beforeSend` or
  `beforeSendTransaction` and none depended on `marketplace-common`, so no scrubber ran on any frontend event.
  **Fixed 2026-08-11** (*what a frontend actually sends is measured, and scrubbed* in
  [`phase5/TELEMETRY_EGRESS_HARDENING.md`](./devprotocol/phase5/TELEMETRY_EGRESS_HARDENING.md) §4): each app
  declares `@axiumine/marketplace-common` and passes `sentryBeforeSend`, imported from the
  `./others/sentryBeforeSend` subpath export, as **both** `beforeSend` and `beforeSendTransaction` — one
  implementation, not three — and all three now take 4.6.2 in their lockfiles with the services. `@sentry/react`
  has no `httpServerSpansIntegration`, so the node key list above does not transfer as such: a browser event
  carries the address bar instead (`urlQueryParams: false` does not stop that), which the scrubber truncates to
  its path at the first `?` or `#` (`report/sentry-event-capture.md` §9, measured at 10.69.0 on
  `marketplace-user` and `marketplace-admin`; `marketplace-shopowner` was not captured).

## Resolver layout (per resource service)

```
src/graphQLApi/schema/
├── queries.mts  mutations.mts     # roots
├── queries/  mutations/           # one file per operation: <entity>Add|Update|Del|Dis.mts
│                                 # a flag with its own writer gets its own file too:
│                                 # <entity>UpdatePublished.mts on both resource services
├── types/  GraphQLInput/  interfaces/  frag/
```

⚠️ **`marketplace-dev-public-resource` spells the root `src/graphQLPublic/`, not `src/graphQLApi/`** —
otherwise identical, but a `find`/`grep` written for the other eight silently misses it.

A new product type gets its own files directly under `mutations/`, following `itemAdd.mts` and
`itemUpdate.mts` in the ShopOwner resource service.
