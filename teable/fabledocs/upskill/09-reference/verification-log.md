# Verification Log

What was inspected while authoring this curriculum, when, and what remains unverified. Kept running during authoring, not reconstructed at the end. Authoring date: **2026-07-11**.

## Method and environment

- Read files directly from the working tree at `03 Master Projects/mastertea/teable` (now at `Desktop/claiufe/mastertea/teable`). No `pnpm install`, no build, no test run, no app launch. Therefore **all runtime commands are labeled __inferred__**, not verified.
- At authoring time the repo had no git commit history (fresh clone, empty history), so `git log` could not be used for provenance. *Status 2026-10-06: the repo now has one snapshot commit, "Back up Desktop workspace snapshot". That is a backup, not upstream history, so it still cannot date upstream changes.*
- Line-number anchors were confirmed by reading the file at authoring time. Line numbers drift; re-open before trusting.

## Inspected and confirmed (with what was read)

| Area | Files read | Confidence |
| --- | --- | --- |
| Monorepo layout | [package.json](../../../package.json), workspace dirs under apps/packages/packages/v2/plugins | High |
| Backend module graph | [app.module.ts](../../../apps/nestjs-backend/src/app.module.ts) imports, [features/](../../../apps/nestjs-backend/src/features) listing | High |
| Record write path | [record-open-api.controller.ts L72-150](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts#L72-L150), [record-update.service.ts L61-180](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L61-L180) | High |
| Permissions | [permission.guard.ts L180-320](../../../apps/nestjs-backend/src/features/auth/guard/permission.guard.ts), [permission.service.ts L1-120](../../../apps/nestjs-backend/src/features/auth/permission.service.ts) | High |
| Realtime/ShareDB | [share-db.service.ts L1-130](../../../apps/nestjs-backend/src/share-db/share-db.service.ts), directory listing | High |
| Schema / data model | [schema.prisma](../../../packages/db-main-prisma/prisma/postgres/schema.prisma) models L45-971 (read L190-390 in detail; model list confirmed) | High for read ranges |
| Transaction service | [prisma.service.ts L95-164](../../../packages/db-main-prisma/src/prisma.service.ts) | High |
| Outbox subsystem | schema L231-330, [ComputedUpdatePollingService.ts L1-120](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts), migration filenames | High for what was read |
| Typecast | [typecast.validate.ts L1-80](../../../apps/nestjs-backend/src/features/record/typecast.validate.ts) | High |
| Attachments/storage | [attachments.controller.ts](../../../apps/nestjs-backend/src/features/attachments/attachments.controller.ts) grep, [storage.ts](../../../apps/nestjs-backend/src/features/attachments/plugins/storage.ts) grep, plugin dir | Medium (grep + partial read) |
| Share boundary | [share.controller.ts](../../../apps/nestjs-backend/src/features/share/share.controller.ts) grep L58-152, dir listing | Medium (grep, not full read) |
| Undo/redo | [undo-redo-stack.service.ts L1-48](../../../apps/nestjs-backend/src/features/undo-redo/stack/undo-redo-stack.service.ts), operations dir | High for read range |
| Test infra | [record.e2e-spec.ts L1-40](../../../apps/nestjs-backend/test/record.e2e-spec.ts), [init-app.ts](../../../apps/nestjs-backend/test/utils/init-app.ts) exports + L163-202, [wait.ts](../../../apps/nestjs-backend/test/utils/wait.ts), [event-promise.ts](../../../apps/nestjs-backend/test/utils/event-promise.ts) | High |
| CI | [unit-tests.yml](../../../.github/workflows/unit-tests.yml), [integration-tests.yml](../../../.github/workflows/integration-tests.yml) headers, workflow file list | High |
| Build/tooling | [Makefile L1-60, L120-268 (targets)](../../../Makefile), [CONTRIBUTING.md](../../../CONTRIBUTING.md), app package.json scripts | High |
| Frontend | dir listings (pages, features, sdk hooks/context/components), [use-connection.ts](../../../packages/sdk/src/hooks/use-connection.ts) grep; verified `use-is-hydrated.ts`, `use-deep-compare-memoize.ts`, `use-record-operations.ts` exist | Medium (mostly structural) |
| Pagination schema | [get-list.ts L188-213](../../../packages/openapi/src/record/get-list.ts) (skip/take, max page size) | High |
| Prisma scripts | [db-main-prisma/package.json L36-46](../../../packages/db-main-prisma/package.json) | High |
| v2 core | [ARCHITECTURE.md](../../../packages/v2/core/src/ARCHITECTURE.md), ports/application dir listings | Medium |

## Anchor spot-checks performed

Confirmed these paths/lines exist as cited: `get-max-level-role.ts`, `utils/timing.ts`, `get-list.ts`, `field/open-api/field-open-api.controller.ts`, `use-record-operations.ts`, `use-is-hydrated.ts`, `use-instances/useInstances.ts`, storage plugin files, undo-redo operations files, computed services files.

## NOT verified (treat as inferred / investigate)

- Any command execution (dev/build/test/migrate) — none were run.
- Exact runtime behavior of the outbox worker (claim query text, backoff constants beyond config defaults) — read config + doc-comments, not the full drain SQL.
- Whether the share aggregation/group/count endpoints apply the view column clamp (**risk R7**) — hypothesis only; requires reading share.service.ts fully + a test.
- SSRF protections on import/integration URL fetches (**R9**) — not traced.
- Rate limiting coverage on share-password/login (**R10**) — turnstile exists; enforcement not confirmed.
- SQL identifier-injection invariant (**R8**) — that `dbFieldName`/`dbTableName` are always server-generated was inferred, not traced to assignment.
- Field-conversion DDL specifics and cycle-rejection in the reference graph — noted as investigate.
- XSS sanitization in markdown rendering — not inspected.
- Frontend component internals — mostly structural (directory + export level), not line-by-line.
- Deep read of `packages/core` (field cores, op builders) — referenced structurally.
- ~~SQLite schema parity details — inferred from the template/generation setup.~~ Resolved 2026-10-06: SQLite is no longer supported in this snapshot (see below).

## Uncertainties flagged inline

Every claim not fully confirmed is marked *investigate* or *possible risk* in the relevant file, and risks are collected in [risk-register.md](risk-register.md) with confidence levels. The Chinese-language design notes in [calculation/README.md](../../../apps/nestjs-backend/src/features/calculation/README.md) were read for intent; a careful translation is recommended before relying on specifics.

## Areas not covered by the curriculum (scope choices)

AI/chat features, plugins/dashboards internals, billing/enterprise hooks, import/export internals, i18n mechanics, the electron app, and most of `packages/v2`'s adapter set beyond the outbox worker. These were sampled for the system map but not turned into full teaching modules — the curriculum rotates across the load-bearing flows instead (record write, auth, realtime, attachments, outbox, share, undo).

## Re-verification pass — 2026-10-06 (static, against the snapshot commit)

Method: a script resolved every relative link and `#Lx-Ly` anchor in this curriculum (about 240 unique anchors) and printed the first cited line for review. Then targeted reads of the three teaching seams. No installs, builds, or test runs.

**Anchors.** Almost all still point at the cited code. Fixed:
- All links in `09-reference/` used `../../` and resolved one level short (into `fabledocs/`). They now use `../../../`.
- `pre-test-e2e` moved to [backend package.json L47](../../../apps/nestjs-backend/package.json#L47) (was cited as L44).
- The Makefile DB URL is [L46](../../../Makefile#L46), with its comment at L45 (was cited as L46-L47 / L47).
- The `corepack enable` anchor in the cheatsheet now points at CONTRIBUTING L12-L17.
- Phantom path removed: `apps/nestjs-backend/src/features/integration` does not exist.

**Version/count checks.**
- Root `package.json` is v1.10.0 (matches).
- Node 22.18.0 in CI (matches).
- Next 16.1.6, React 18.3.1, NestJS 10.3.5, Prisma client 6.2.1, Zod 4.1.8, TypeScript 5.4.3 (app package.json files).
- 153 backend `*.e2e-spec.ts` files ("over a hundred" holds).
- Interview cards 15/12/12. Tickets 18/12. Projects 6. Katas 9. STAR stories 10. All match the module READMEs.

**Drift in substance.**
- **SQLite removed.** [db.provider.ts](../../../apps/nestjs-backend/src/db-provider/db.provider.ts) throws for non-`pg` drivers, and `gen-prisma-schema` only generates postgres. `prisma/sqlite/migrations` has one legacy migration, and CI is Postgres-only (v1 + v2 modes × 4 shards). All "Postgres and SQLite" claims were reworded.
- **Second Prisma client undocumented.** [packages/db-data-prisma](../../../packages/db-data-prisma) was not mentioned anywhere. It is now documented as the data-DB client.

**Seams.**
- **Dynamic-DDL split brain: confirmed, and sharper than first written.** Field DDL runs through `DataPrismaService.txClient()` ([field.service.ts L466](../../../apps/nestjs-backend/src/features/field/field.service.ts#L466)) and meta through `PrismaService`. They share one transaction only when `isSharedMetaDataDatabase()` holds ([db-data-prisma prisma.service.ts L78-L84](../../../packages/db-data-prisma/src/prisma.service.ts#L78-L84)). Added to [03/02](../03-architecture-and-patterns/02-data-model-and-persistence.md) and as R11.
- **Missing outbox: confirmed.** The outbox covers v2 computed recalculation only. Domain events (`ops2Event`) fire inside a non-awaited post-commit hook ([prisma.service.ts L145](../../../packages/db-main-prisma/src/prisma.service.ts#L145)) and feed the record-history and notification listeners. There is no outbound-webhook module. Added to [03/04](../03-architecture-and-patterns/04-side-effects-async-and-reliability.md) and as R12.
- **Share leak (R7): strengthened from hypothesis to concrete leads.** The client `projection` overrides the clamp ([share.service.ts L249](../../../apps/nestjs-backend/src/features/share/share.service.ts#L249)), the aggregation hidden-check passes the stat-func key ([L170](../../../apps/nestjs-backend/src/features/share/share.service.ts#L166-L171)), and the community `RecordPermissionService.wrapView` is a stub. Still needs an e2e test.
- **R9 SSRF.** [ssrf-guard.ts](../../../apps/nestjs-backend/src/utils/ssrf-guard.ts) protects attachment fetches, but the import path uses plain `node-fetch`.
- **R10.** No app-level login/share-password limiter was found.

Still unverified: everything runtime; whether an EE build overrides `RecordPermissionService`; whether integrity tooling repairs split-brain orphans.

## Suggested first re-verification for a maintainer

1. Confirm R7 (share projection) with a targeted test — highest value.
2. Re-run the anchor line numbers after any refactor (a script diffing `path#Lx-Ly` against current files would keep this curriculum honest).
3. Execute the command cheatsheet once and flip verified/inferred labels accordingly.
