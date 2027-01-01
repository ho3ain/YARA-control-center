# Admin Repository Profile

> Profile of the `admin` product repository (`YARA_PANEL`). Facts were read from the repository on 2027-01-01 (default branch `main`, commit `30025f2`). Anything not read yet stays `PENDING DISCOVERY`.

## 1. Summary

| Field | Value | Status |
| --- | --- | --- |
| Slug | `admin` | Verified |
| Repository | `https://github.com/ho3ain/YARA_PANEL` | Verified |
| Visibility | Public during development (owner decision: stays public) | Verified |
| Default branch | `main` | Verified |
| Head commit at discovery | `30025f2` | Verified |
| Package name / version | `pharmacist-panel` / `0.1.0`. README title: "YARA Operations Panel (`salamat_panel`)". | Verified |
| Framework | React `^18.2.0`, Vite `^7.3.7`, MUI `5.18.0`, `react-router-dom` `^7.15.0` | Verified |
| Data fetching and state | `@tanstack/react-query` `^5`, `axios`, `zustand` | Verified |
| Forms | `react-hook-form`, `yup`, `@hookform/resolvers` | Verified |
| Styling | Tailwind CSS, MUI with RTL stylis plugin | Verified |
| Node version | `^20.19.0 \|\| >=22.12.0` | Verified (`engines`) |
| Test framework | Jest `^29.7.0`, React Testing Library, Playwright `^1.63.0` | Verified |
| Role | Operations web panel: four permission-aware workspaces (platform administration, support, pharmacy, doctor), per README | Verified (README); permission model PENDING DISCOVERY |
| Agent | `agents/admin-agent.md` | Verified |

## 2. Repository layout

- `src/`: `App.js`, `api/`, `app/`, `auth/`, `components/`, `config/`, `context/`, `layouts/`, `pages/`, `router/`, `utils/`, `testUtils/`, `__repoChecks__/`, `theme.js`.
- `src/api/`: about 40 API modules (for example `adminApi.js`, `authApi.js`, `pharmacyApi.js`, `doctorApi.js`, `supportApi.js`, `client.js`, `endpoints.js`, `http.js`), plus test files.
- `openapi/`: folder present. Contents not read.
- `browser/`: Playwright configuration.
- `scripts/`: `start.js` (dev server on port 3001), `verify-build-env.js`.
- `.github/workflows/ci.yml`: the only workflow.

## 3. Interfaces

### 3.1 Provides

- None verified. PENDING DISCOVERY (to confirm).

### 3.2 Consumes

- Backend HTTP API. Base URL from `VITE_API_URL`. The app **fails at startup** if it is missing and does not fall back to a hard-coded URL (verified in `src/api/client.js`, and the CI build gate).
- Local ports: backend `3000`, panel dev server `3001`.
- **Endpoint comparison (Phase 2, static, approximate):** about **344 path-like string literals** in `src/`. About **304** match a path in the backend spec. Most of the rest are **frontend page routes** (for example `/admin/calendar`, `/admin/content/new`), not API calls. This is a lead, not a verified result.

## 4. Authentication (Phase 2)

- Login: `POST /auth/panel/login` (verified in source). Refresh: `/auth/panel/refresh`.
- Token storage: **`access_token` and `refresh_token` are stored in `localStorage`** (`src/api/client.js`). `sessionStorage` is also used (`client.js`, near line 53). Security implication for the owner to review.
- Role and permission model per workspace: PENDING DISCOVERY (D8).

## 5. Quality and CI (verified)

`.github/workflows/ci.yml` (`panel-ci`) runs on pushes to `main` and on pull requests:

1. `npm ci`
2. `npm run lint` (ESLint on `src`)
3. `CI=true npm run test:ci -- --coverage` (Jest, with a coverage floor)
4. A build that must fail without `VITE_API_URL`
5. A production build with an explicit CI-only origin

About **96 test files** (`*.test.*`) exist under `src/`. Playwright tests (`test:browser`) exist but are **not** among the steps in `ci.yml`. Whether they run elsewhere: PENDING DISCOVERY (D9).

## 6. Security findings (owner action)

- **A `.env` file is tracked in Git.** `git ls-files` lists both `.env` and `.env.example`. The README says only `.env.example` should be tracked. The contents of `.env` were **not read or recorded**. Owner decision (recorded 2027-01-01): the repository stays as it is during development, since nothing is live yet. Revisit before any real data or deployment.
- Tokens in `localStorage` (section 4). Owner to review before production.

## 7. Ownership and rules

- Content owner: admin agent.
- Must review: orchestrator, QA agent.
- All work follows `agents/admin-agent.md`.
- Branches: `feat/FEAT-NNN-<slug>`, `fix/TASK-AD-NNN-<slug>`.
- Branch protection: PENDING DISCOVERY.

## 8. Open discovery items

- [ ] Endpoint inventory per workspace: which pages call which endpoints (D6)
- [ ] Permission model for the four workspaces and how roles are checked (D8)
- [ ] Contents of the `openapi/` folder, and whether it duplicates the backend spec
- [ ] Playwright execution and CI coverage (D9)
- [ ] Owner review of `.env` tracking and `localStorage` token storage (section 6)

Last updated: 2027-01-01
