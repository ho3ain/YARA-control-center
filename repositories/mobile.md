# Mobile Repository Profile

> Profile of the `mobile` product repository (`YARA_APP`). Facts below were read from the repository on 2027-01-01 (default branch `main`, commit `61cd6f3`). Anything not read yet stays `PENDING DISCOVERY`.

## 1. Summary

| Field | Value | Status |
| --- | --- | --- |
| Slug | `mobile` | Verified |
| Repository | `https://github.com/ho3ain/YARA_APP` | Verified (read access confirmed 2027-01-01) |
| Visibility | Public at time of discovery (owner changed it to allow read-only discovery) | Verified; owner should confirm whether it returns to private |
| Default branch | `main` | Verified |
| Head commit at discovery | `61cd6f3` | Verified |
| Package name / version | `patiennt-app` / `1.211.12` | Verified (`package.json`) |
| Framework | Expo `^57.0.24`, React Native `0.86.3`, React `19.2.3` | Verified (`package.json`) |
| Language | TypeScript `~6.0.3` | Verified (`package.json`) |
| State and data fetching | `zustand`, `@tanstack/react-query` `^5`, `axios` | Verified (dependencies) |
| Secure storage and notifications | `expo-secure-store`, `expo-notifications` | Verified (dependencies) |
| Navigation | `@react-navigation/native`, `native-stack`, `bottom-tabs` | Verified (dependencies) |
| Test framework | Jest `^29.7.0`, `jest-expo`, `@testing-library/react-native` | Verified (`package.json`) |
| Node version | Not declared (no `.nvmrc` or `engines`) | PENDING DISCOVERY (D5) |
| Target platforms | Android, iOS, and web scripts in `package.json` | Verified (scripts) |
| Role | Patient-facing mobile application | Verified (repository structure); detailed scope PENDING DISCOVERY |
| Agent | `agents/mobile-agent.md` | Verified |

## 2. Repository layout (verified)

- `src/`: `app/`, `components/`, `config/`, `constants/`, `features/`, `hooks/`, `lib/`, `navigation/`, `shared/`, `theme/`, `types/`, `utils/`.
- `src/lib/api/endpoints/`: endpoint clients (for example `dataSharing.ts`, `intake.ts`). Also `src/features/*/api/` (for example `features/for-you/api/forYouApi.ts`). Which endpoints they call: PENDING DISCOVERY (requires comparison with the backend OpenAPI file).
- `qa/`: QA scripts and Node test files (for example consultation and appointment tests). Not yet read.
- `visual/`, `scripts/`: visual approval and UI audit tooling (`visual:approve`, `lint:ui`).
- `app.json`, `expo-config.json`, `babel.config.js`, `jest.config.js`, `tsconfig.json`.
- `.github/workflows/`: **not present**. No CI workflow found in this repository.

## 3. Interfaces

### 3.1 Provides

- None verified. A mobile app does not normally provide an API. PENDING DISCOVERY (to confirm).

### 3.2 Consumes

- Backend HTTP API. Base URL is read from the environment variable `EXPO_PUBLIC_API_BASE_URL` (verified in `src/config/env.test.ts`). The config file that reads it was not yet read.
- Endpoints consumed: PENDING DISCOVERY (D6).

## 4. Contracts

- Consumer of the backend OpenAPI spec. The app does not yet pin a specific contract version. Pinning status: PENDING DISCOVERY.

## 5. Quality and CI (verified)

- Scripts: `test` (Jest), `typecheck` (`tsc --noEmit`), `lint` (`expo lint`), `lint:ui`, `doctor`, `visual:approve`, `test:qa-seed`.
- No CI workflow in `.github/`. CI status: PENDING DISCOVERY (D9).

## 6. Ownership and rules

- Content owner: mobile agent.
- Must review: orchestrator, QA agent.
- All work follows `agents/mobile-agent.md`.
- Branches: `feat/FEAT-NNN-<slug>`, `fix/TASK-MB-NNN-<slug>`.
- Default branch protection status: PENDING DISCOVERY.

## 7. Open discovery items

- [ ] Read `src/config/` to confirm how `EXPO_PUBLIC_API_BASE_URL` is used (D6)
- [ ] Endpoint inventory from `src/lib/api/` and `src/features/*/api/` compared with `openapi-v1.yaml` (D6)
- [ ] Auth and token storage (D8)
- [ ] Node version and EAS/build configuration (D5)
- [ ] Test execution and CI (D9)
- [ ] Confirm the "patiennt-app" name and its canonical product name with the owner

Last updated: 2027-01-01
