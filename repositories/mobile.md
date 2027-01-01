# Mobile Repository Profile

> Profile of the `mobile` product repository (`YARA_APP`). Facts were read from the repository on 2027-01-01 (default branch `main`, commit `61cd6f3`). Anything not read yet stays `PENDING DISCOVERY`.

## 1. Summary

| Field | Value | Status |
| --- | --- | --- |
| Slug | `mobile` | Verified |
| Repository | `https://github.com/ho3ain/YARA_APP` | Verified |
| Visibility | Public during development (owner decision: stays public) | Verified |
| Default branch | `main` | Verified |
| Head commit at discovery | `61cd6f3` | Verified |
| Package name / version | `patiennt-app` / `1.211.12` | Verified |
| Framework | Expo `^57.0.24`, React Native `0.86.3`, React `19.2.3` | Verified |
| Language | TypeScript `~6.0.3` | Verified |
| State and data fetching | `zustand`, `@tanstack/react-query` `^5`, `axios` | Verified |
| Secure storage and notifications | `expo-secure-store` (19 files reference it), `expo-notifications` | Verified |
| Navigation | `@react-navigation/native`, `native-stack`, `bottom-tabs` | Verified |
| Test framework | Jest `^29.7.0`, `jest-expo`, `@testing-library/react-native` | Verified |
| Node version | Not declared (no `.nvmrc`, no `engines`) | PENDING DISCOVERY |
| Target platforms | Android, iOS, and web scripts | Verified |
| Role | Patient-facing mobile application | Verified (structure); scope per feature PENDING DISCOVERY |
| Agent | `agents/mobile-agent.md` | Verified |

## 2. Repository layout

- `src/`: `app/` (including `bootstrap/`, `offline/`, `state/`), `components/`, `config/`, `constants/`, `features/`, `hooks/`, `lib/`, `navigation/`, `shared/`, `theme/`, `types/`, `utils/`.
- `src/lib/api/endpoints/`: endpoint clients (for example `dataSharing.ts`, `intake.ts`).
- `src/features/*/api/`: feature API clients (for example `features/for-you/api/forYouApi.ts`).
- `src/config/env.ts`: reads the API base URL (see section 3.2).
- `qa/`: about 282 test and QA files across `src/` and `qa/` (Jest and Node tests).
- `visual/`, `scripts/`: visual approval and UI audit tooling.
- `.github/workflows/`: **not present**.

## 3. Interfaces

### 3.1 Provides

- None verified. A mobile app normally provides no API. PENDING DISCOVERY (to confirm).

### 3.2 Consumes

- Backend HTTP API. Base URL from `EXPO_PUBLIC_API_BASE_URL` (absolute http or https URL). `src/config/env.ts` states this is the only intended source. Build-time configuration.
- **Endpoint comparison (Phase 2, static):** the app has **76 literal API calls** (method + path). **All 76 match a path and method in `openapi-v1.yaml`** after normalizing template parameters. Calls built from variables or other helpers were not counted.
- The app references `salamat-offline-queue` as a local storage key. It is not an API call.

## 4. Data and authentication (Phase 2)

- Tokens: `expo-secure-store` is referenced in 19 files. Auth state lives in `src/app/state/authStore.ts`, and bootstrap is in `src/app/bootstrap/authBootstrap.ts`. Exact token storage and refresh behavior: PENDING DISCOVERY (D8).
- A PIN store exists (`src/app/state/pinStore.ts`). Its behavior is PENDING DISCOVERY.
- Offline sync exists (`src/app/offline/useOfflineSync.ts`).

## 5. Contracts

- Consumer of the backend OpenAPI spec. The app does not yet pin a contract version. Pinning status: PENDING DISCOVERY.

## 6. Quality and CI

- Scripts: `test` (Jest), `typecheck` (`tsc --noEmit`), `lint` (`expo lint`), `lint:ui`, `doctor`, `visual:approve`, `test:qa-seed`.
- **No CI workflow** in the repository. Whether tests run anywhere automatically: PENDING DISCOVERY (D9).

## 7. Ownership and rules

- Content owner: mobile agent.
- Must review: orchestrator, QA agent.
- All work follows `agents/mobile-agent.md`.
- Branches: `feat/FEAT-NNN-<slug>`, `fix/TASK-MB-NNN-<slug>`.
- Branch protection: PENDING DISCOVERY.

## 8. Open discovery items

- [ ] Read `src/config/env.ts` and `src/app/state/authStore.ts` fully (D8)
- [ ] Resolve calls built from variables or helpers, and the features not covered by the static scan (D6)
- [ ] Feature map: which screens use which endpoints
- [ ] Node version and EAS or native build configuration (D5)
- [ ] Test execution and CI (D9)
- [ ] Confirm the canonical product name (`patiennt-app` in `package.json`)

Last updated: 2027-01-01
