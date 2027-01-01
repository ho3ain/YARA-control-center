# Backend Repository Profile

> Profile of the `backend` product repository. Facts were read from the repository on 2027-01-01 (default branch `main`, commit `b37590f`). Anything not read yet stays `PENDING DISCOVERY`.

## 1. Summary

| Field | Value | Status |
| --- | --- | --- |
| Slug | `backend` | Verified |
| Repository | `https://github.com/ho3ain/YARA_BACKEND` | Verified |
| Visibility | Public during development (owner decision: stays public) | Verified |
| Default branch | `main` | Verified |
| Head commit at discovery | `b37590f` | Verified |
| Package name / version | `aplication` / `0.0.1` | Verified (`package.json`) |
| Framework | NestJS `@nestjs/core` 11.x | Verified |
| Language | TypeScript `^5.7.3` | Verified |
| ORM / database | TypeORM `^0.3.28`, `pg` (PostgreSQL) | Verified |
| Cache / queues | `ioredis` (Redis), `bullmq`, `bull` | Verified (dependencies) |
| Auth libraries | `@nestjs/jwt`, `@nestjs/passport`, `passport-jwt`, `passport-local`, `bcrypt` | Verified |
| Logging | `pino`, `nestjs-pino`, `winston` | Verified |
| API docs | OpenAPI file `openapi/openapi-v1.yaml` (OpenAPI 3.0.0) | Verified |
| Test framework | Jest `^30.4.2`, `@nestjs/testing`, `supertest` | Verified |
| Node engine | Not declared | PENDING DISCOVERY |
| Role | Server-side API and business logic | Verified (structure); scope per module PENDING DISCOVERY |
| Agent | `agents/backend-agent.md` | Verified |

## 2. Repository layout

- `src/`: `main.ts`, `app.module.ts`, `data-source.ts`, `config/`, `common/`, `entities/`, `migrations/`, `modules/`, `types/`, `utils/`.
- `src/modules/`: **48 module directories**, for example `auth`, `booking`, `consultation`, `consultation-commerce`, `medication`, `pharmacy`, `prescription`, `safety`, `admin-users`, `pharmacist-services`, `public-professionals`, `community`, `content`.
- `src/entities/`: **130 entity files** (`*.entity.ts`).
- `src/migrations/`: **127 migration files**.
- `openapi/`: `openapi-v1.yaml`, `openapi-v1.baseline.yaml`, `CHANGELOG.md`.
- `docs/`: design, architecture, API, and launch-readiness documents (including a large `PHARMACIST_SERVICES_*` set). Listed; not read in full.
- `scripts/`: OpenAPI lint, diff, and validation scripts (Python and Node), seed scripts, an audit script.
- `qa/`, `test/`, `tests/`: QA and test material.
- `sdk/`: present at top level. Purpose PENDING DISCOVERY.
- `.github/workflows/contract-lint.yml`: the only workflow.

## 3. Interfaces

### 3.1 Provides

- HTTP API. Spec: `openapi/openapi-v1.yaml`, **920 path entries, 1,084 operations** (method + path).
- Server listens on `0.0.0.0` at the configured port (`app.listen(port, '0.0.0.0')` in `src/main.ts`). No global route prefix found in `main.ts`.
- Spec changelog: current version **V1.7.0** (per `openapi/CHANGELOG.md`). Baseline file still records V1.0.0.
- Spec security scheme: bearer (`securitySchemes.bearer`).

### 3.2 Route consistency (Phase 2, approximate)

A static scan of controller decorators found about **1,071 routes**. Compared by method and path:

- About **1,035** routes appear in the spec.
- About **36** appear in code but not in the spec.
- About **49** appear in the spec but not in code.

This scan is approximate. Some controller paths are built from constants, so it can miss routes or report false differences. The result is a lead for verification, not a finding. Owner: backend agent (D6).

### 3.3 Consumes

- PostgreSQL, Redis, SMTP, and an SMS provider, set through configuration. Exact usage PENDING DISCOVERY.

### 3.4 Configuration variable names (names only, from `.env.example`)

`NODE_ENV`, `PORT`, `LOG_LEVEL`, `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME`, `DB_SYNCHRONIZE`, `DB_LOGGING`, `DB_POOL_*`, `DB_STATEMENT_TIMEOUT_MS`, `DB_CONTEXT_REQUIRED`, `REDIS_HOST`, `REDIS_PORT`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, `MEDICAL_DATA_KEY`, `CORS_ORIGINS`, `MAIL_TRANSPORT`, `SMTP_*`, `MAIL_FROM`, `SMS_PROVIDER`, `SMS_API_KEY`, `AUTH_DEV_BYPASS`, `AUTH_DEV_USER_PHONE`, `AUTH_OTP_CONSOLE`, `PROGRESS_EXPORT_ALLOW_INLINE_PDF`, `RUN_DB_TESTS`.

Values are intentionally not recorded.

## 4. Data storage (Phase 2)

- Database: PostgreSQL through TypeORM.
- `src/data-source.ts` states that `synchronize` is **always `false`** at the DataSource level. Schema changes go through migrations.
- Migrations live in `src/migrations/*.ts` (dev) and `dist/migrations/*.js` (production).
- Migration names include baseline files (for example `0000000000001-InitBaseline.ts`, `1716000000000-SchemaBaseline.ts`).
- Table and column details: NOT recorded. Read only when a task needs them.

## 5. Authentication (Phase 2)

- JWT access and refresh strategies: `src/modules/auth/strategies/jwt-access.strategy.ts` and `jwt-refresh.strategy.ts`.
- Token lifetimes in code: access **15 minutes**, refresh **30 days**.
- Guards found: `roles.guard.ts`, `permission.guard.ts`, `panel-access.guard.ts` (in `src/modules/auth/guards/`), plus consent and authority guards in `consents`, `security`, and `service-case` modules.
- Auth endpoints include `/auth/login`, `/auth/logout`, `/auth/panel/login`, `/auth/me`, `/auth/panel/me`.
- Role and permission model: PENDING DISCOVERY (D8).

## 6. Tests and CI

- Jest unit tests: `testRegex` `.*\.spec\.ts$` under `src/`. About **287 `*.spec.ts` files** under `src/`.
- E2E config: `test/jest-e2e.json` (`.e2e-spec.ts`, timeout 120 s).
- Scripts: `test`, `test:unit`, `test:e2e`, `test:cov`, and several `qa:*` and `test:*` scripts. Some need a running database (`RUN_DB_TESTS`).
- CI: `contract-lint.yml` runs on pushes to `main` and `develop` and on pull requests. It checks `openapi:lint`, `openapi:validate-paths`, and `openapi:diff` against the baseline. **Unit and e2e tests are not run in CI.**

## 7. Ownership and rules

- Content owner: backend agent.
- Must review: orchestrator, QA agent.
- All work follows `agents/backend-agent.md`.
- Branches: `feat/FEAT-NNN-<slug>`, `fix/TASK-BE-NNN-<slug>`, `contract/API-NNN-<slug>`.
- Branch protection: PENDING DISCOVERY.

## 8. Open discovery items

- [ ] Resolve the route differences in section 3.2 by reading the listed controllers (D6)
- [ ] Table and column inventory from entities and migrations, recorded only when needed (D7)
- [ ] Role and permission model (D8)
- [ ] Node version and runtime requirements (D5)
- [ ] Whether and how unit and e2e tests are run outside CI (D9)
- [ ] Purpose of `sdk/` and `scripts/`
- [ ] Name mismatch: `package.json` says `aplication`, the admin README calls the backend `salamat_backend`. Confirm the canonical name with the owner.

Last updated: 2027-01-01
