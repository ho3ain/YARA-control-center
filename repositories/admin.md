# Admin Repository Profile

> Profile of the `admin` product repository (`YARA_PANEL`). Facts below were read from the repository on 2027-01-01 (default branch `main`, commit `30025f2`). Anything not read yet stays `PENDING DISCOVERY`.

## 1. Summary

| Field | Value | Status |
| --- | --- | --- |
| Slug | `admin` | Verified |
| Repository | `https://github.com/ho3ain/YARA_PANEL` | Verified (read access confirmed 2027-01-01) |
| Visibility | Public at time of discovery (owner changed it to allow read-only discovery) | Verified; owner should confirm whether it returns to private |
| Default branch | `main` | Verified |
| Head commit at discovery | `30025f2` | Verified |
| Package name / version | `pharmacist-panel` / `0.1.0` | Verified (`package.json`). The README title is "YARA Operations Panel (`salamat_panel`)". |
| Framework | React `^18.2.0`, Vite `^7.3.7`, MUI `5.18.0`, `react-router-dom` `^7.15.0` | Verified (`package.json`, README) |
| Data fetching and state | `@tanstack/react-query` `^5`, `axios`, `zustand` | Verified (dependencies) |
| Forms and validation | `react-hook-form`, `yup`, `@hookform/resolvers` | Verified (dependencies) |
| Styling | Tailwind CSS, MUI with RTL stylis plugin | Verified (dependencies and README) |
| Node version | `^20.19.0 \|\| >=22.12.0` | Verified (`engines` in `package.json`) |
| Test framework | Jest `^29.7.0`, React Testing Library, Playwright `^1.63.0` (browser tests) | Verified (dependencies and scripts) |
| Role | Operations web panel with four permission-aware workspaces: platform administration, support, pharmacy, and doctor (as described in the README) | Verified (README). Permission model PENDING DISCOVERY. |
| Agent | `agents/admin-agent.md` | Verified |

## 2. Repository layout (verified)

- `src/`: `App.js`, `api/`, `app/`, `assets/`, `auth/`, `components/`, `config/`, `context/`, `layouts/`, `pages/`, `router/`, `theme.js`, `utils/`, `testUtils/`, `__repoChecks__/`.
- `openapi/`: an OpenAPI folder is present. Its contents were not yet read.
- `browser/`: Playwright browser test configuration.
- `docs/`, `scripts/` (including `start.js` and `verify-build-env.js`), `public/`, `jest/`, `CHANGELOG.md`.
- `.github/workflows/ci.yml`: the only workflow observed.

## 3. Interfaces

### 3.1 Provides

- None verified. PENDING DISCOVERY (to confirm).

### 3.2 Consumes

- The backend HTTP API. Base URL comes from `VITE_API_URL`. The README states the backend origin is `http://localhost:3000` in local development, with no `/api` prefix. The app fails at startup if `VITE_API_URL` is missing. It does not fall back to a hard-coded URL (verified in `src/api/client.js` and the build gate).
- Endpoints consumed: PENDING DISCOVERY (D6). The README says the panel talks only to the real backend, with no mock server and no invented contract.

### 3.3 Local ports (verified from README)

- Backend API: `3000`
- Panel dev server: `3001` (`npm start` → `scripts/start.js`)

## 4. Contracts

- Consumer of the backend OpenAPI spec. Pinning status: PENDING DISCOVERY.

## 5. Quality and CI (verified)

`.github/workflows/ci.yml` (`panel-ci`) runs on pushes to `main` and on pull requests:

1. `npm ci`
2. `npm run lint` (ESLint on `src`)
3. `CI=true npm run test:ci -- --coverage` (Jest with a coverage floor)
4. A build that must fail without `VITE_API_URL`
5. A production build with an explicit CI-only origin

Playwright browser tests exist (`test:browser`), but they are not among the steps listed in `ci.yml`. Whether they run elsewhere: PENDING DISCOVERY (D9).

## 6. Security findings (requires owner action)

- **A `.env` file is tracked in Git.** `git ls-files` lists both `.env` and `.env.example`. The README says "Never commit real `.env*` files; only `.env.example` should be tracked." The contents of `.env` were **not read or recorded**. The owner should check whether it holds real secrets, remove it from Git, and rotate any exposed values if needed.

## 7. Ownership and rules

- Content owner: admin agent.
- Must review: orchestrator, QA agent.
- All work follows `agents/admin-agent.md`.
- Branches: `feat/FEAT-NNN-<slug>`, `fix/TASK-AD-NNN-<slug>`.
- Default branch protection status: PENDING DISCOVERY.

## 8. Open discovery items

- [ ] Resolve the tracked `.env` file (owner action, see section 6)
- [ ] Endpoint inventory from `src/api/` and the pages that call it, compared with the backend OpenAPI file (D6)
- [ ] Permission model for the four workspaces and how roles are checked (D8)
- [ ] Contents of the panel's `openapi/` folder and whether it duplicates the backend spec
- [ ] Playwright browser test execution and CI coverage (D9)

Last updated: 2027-01-01
