# Backend Repository Profile

> Profile of the `backend` product repository. Facts below were read from the repository on 2027-01-01 (default branch `main`, commit `b37590f`). Anything not read yet stays `PENDING DISCOVERY`.

## 1. Summary

| Field | Value | Status |
| --- | --- | --- |
| Slug | `backend` | Verified |
| Repository | `https://github.com/ho3ain/YARA_BACKEND` | Verified (read access confirmed 2027-01-01) |
| Visibility | Public at time of discovery (owner changed it to allow read-only discovery) | Verified; owner should confirm whether it returns to private |
| Default branch | `main` | Verified |
| Head commit at discovery | `b37590f` | Verified |
| Package name / version | `aplication` / `0.0.1` | Verified (`package.json`) |
| Framework | NestJS `@nestjs/core` 11.x | Verified (`package.json`) |
| Language | TypeScript `^5.7.3` | Verified (`package.json`) |
| ORM / database | TypeORM `^0.3.28`, `pg` driver (PostgreSQL) | Verified (dependencies and `DB_*` variables in `.env.example`) |
| Cache / queues | `ioredis` (Redis), `bullmq`, `bull` | Verified (dependencies and `REDIS_*` variables) |
| Auth libraries | `@nestjs/jwt`, `@nestjs/passport`, `passport-jwt`, `passport-local`, `bcrypt` | Verified (dependencies). Exact auth flow: PENDING DISCOVERY (D8) |
| Logging | `pino`, `nestjs-pino`, `winston` | Verified (dependencies) |
| API docs | `@nestjs/swagger` dependency; OpenAPI file `openapi/openapi-v1.yaml` | Verified |
| Test framework | Jest `^30.4.2`, `@nestjs/testing`, `supertest` | Verified (`package.json`) |
| Node engine | Not declared in `package.json` | PENDING DISCOVERY (D5) |
| Role | Server-side API and business logic for the platform | Verified (repository structure); detailed scope PENDING DISCOVERY |
| Agent | `agents/backend-agent.md` | Verified |

## 2. Repository layout (verified)

- `src/`: `main.ts`, `app.module.ts`, `data-source.ts`, `config/`, `common/`, `entities/`, `migrations/`, `modules/`, `types/`, `utils/`.
- `src/modules/`: 48 feature module directories (for example `auth`, `booking`, `consultation`, `medication`, `pharmacy`, `prescription`, `safety`, `admin-users`, `pharmacist-services`, `public-professionals`). Their internal contents are PENDING DISCOVERY.
- `openapi/`: `openapi-v1.yaml`, `openapi-v1.baseline.yaml`, `CHANGELOG.md`.
- `docs/`: design, architecture, API, and launch-readiness documents, including `docs/api/`, `docs/architecture/`, and a set of `PHARMACIST_SERVICES_*` documents. These are the repository's own documents. They were listed but not yet read.
- `scripts/`: OpenAPI lint/diff/validation scripts (Python and Node), seed scripts, and an audit script.
- `qa/`, `test/`, `tests/`: QA and test material. Not yet read.
- `sdk/`: present at top level. Contents PENDING DISCOVERY.
- `.github/workflows/contract-lint.yml`: the only workflow observed.

## 3. Interfaces

### 3.1 Provides (verified from the repository)

- HTTP API. The OpenAPI file `openapi/openapi-v1.yaml` declares **OpenAPI 3.0.0** with **920 path entries**. The largest first path segments are `admin` (151), `community` (96), `content` (58), `booking` (58), `pharmacist-services` (50), and `consultation-lifecycle` (40).
- The server listens on `0.0.0.0` at the port read from configuration (`app.listen(port, '0.0.0.0')` in `src/main.ts`).
- The API version history is kept in `openapi/CHANGELOG.md`. Current version recorded there: **V1.7.0**, and the baseline file still records **V1.0.0**.

### 3.2 Consumes

- Depends on PostgreSQL, Redis, SMTP, and an SMS provider through configuration. Exact usage: PENDING DISCOVERY.

### 3.3 Configuration variable names (names only, from `.env.example`)

`NODE_ENV`, `PORT`, `LOG_LEVEL`, `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME`, `DB_SYNCHRONIZE`, `DB_LOGGING`, `DB_POOL_*`, `DB_STATEMENT_TIMEOUT_MS`, `DB_CONTEXT_REQUIRED`, `REDIS_HOST`, `REDIS_PORT`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, `MEDICAL_DATA_KEY`, `CORS_ORIGINS`, `MAIL_TRANSPORT`, `SMTP_*`, `MAIL_FROM`, `SMS_PROVIDER`, `SMS_API_KEY`, `AUTH_DEV_BYPASS`, `AUTH_DEV_USER_PHONE`, `AUTH_OTP_CONSOLE`, `PROGRESS_EXPORT_ALLOW_INLINE_PDF`, `RUN_DB_TESTS`.

Values are intentionally not recorded here.

## 4. Contracts

- Existing spec: `openapi/openapi-v1.yaml` (920 paths). It is a **candidate** contract source. It is not yet registered as an `APPROVED` contract in `contracts/README.md`. Orchestrator decision required.
- Its correctness against the source code is not yet verified. The CI workflow claims to cross-check it (`openapi:validate-paths`).

## 5. Quality and CI (verified)

- `.github/workflows/contract-lint.yml` runs on pushes to `main` and `develop` and on pull requests. Checks: `openapi:lint`, `openapi:validate-paths`, and `openapi:diff` against the baseline (breaking-change detection).
- Scripts present in `package.json`: `test` (Jest), `test:unit`, `test:e2e` (`test/jest-e2e.json`), `test:cov`, and several `qa:*` and `test:*` scripts that need a running database.
- No other CI workflow was found. Whether test jobs run elsewhere: PENDING DISCOVERY (D9).

## 6. Ownership and rules

- Content owner: backend agent.
- Must review: orchestrator, QA agent.
- All work follows `agents/backend-agent.md`.
- Branches: `feat/FEAT-NNN-<slug>`, `fix/TASK-BE-NNN-<slug>`, `contract/API-NNN-<slug>`.
- Default branch protection status: PENDING DISCOVERY.

## 7. Open discovery items

- [ ] Auth flow and token handling (D8)
- [ ] Database entities and migrations, read-only (D7). Do not record schemas until read from `src/entities` and `src/migrations`.
- [ ] Module-by-module API comparison against `openapi-v1.yaml` (D6)
- [ ] Node version and runtime requirements (D5)
- [ ] Test execution requirements and CI coverage (D9)
- [ ] `sdk/` contents and purpose
- [ ] Name mismatch: `package.json` says `aplication`, while the admin README calls the backend `salamat_backend`. Confirm the canonical name with the owner.

Last updated: 2027-01-01
