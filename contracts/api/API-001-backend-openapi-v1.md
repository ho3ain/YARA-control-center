# API-001: Backend OpenAPI V1 (scope: FEAT-001 first)

| Field | Value |
| --- | --- |
| Contract ID | `API-001` |
| Status | `APPROVED` (approved by the project owner, 2027-01-01) for the scope in section 4. The rest of the spec is published but not yet reviewed by consumers. |
| Version | `V1.7.0` (as stated in `openapi/CHANGELOG.md` of the backend) |
| Owner | Backend agent |
| Consumers | Mobile agent (`YARA_APP`), Admin agent (`YARA_PANEL`) |
| Source of truth | `YARA_BACKEND` → `openapi/openapi-v1.yaml`, commit `b37590f` on `main` (read 2027-01-01) |
| Baseline | `openapi/openapi-v1.baseline.yaml`, still at `V1.0.0` (stale) |
| Last updated | 2027-01-01 |

## 1. Overview

`API-001` is the backend's published OpenAPI 3.0.0 specification. The control center uses it as the single source for endpoints that the mobile and admin clients call. Nothing outside this file is a contract.

## 2. Verification results (2027-01-01)

Checks were run by the control center on a read-only clone of `YARA_BACKEND` at `b37590f`, using the backend's own scripts.

| Check | Command | Result |
| --- | --- | --- |
| Spec structure and references | `scripts/openapi-lint.py` | **Passed**: 0 errors, 133 warnings |
| Code ↔ spec paths | `scripts/openapi-validate-paths.py` | **Passed**: 920 code paths, 920 spec paths, 0 undocumented, 0 deprecated, 0 method mismatches |
| Breaking changes vs baseline | `scripts/openapi-diff.py --baseline … --current …` | **2 breaking** (see section 5), 624 non-breaking (mostly additions since the stale V1.0.0 baseline) |

Earlier approximate route counts from a text scan were **incorrect** and are superseded by the results above.

## 3. Warnings (133)

All warnings are rule `R-LINT-14`: a mutating operation without an `Idempotency-Key` parameter (marked "recommended", not required). The warnings cover community, connection, consultation-commerce, medication, provider, and booking endpoints. **None of the FEAT-001 endpoints are in this list.**

## 4. Scope for FEAT-001

Endpoints that FEAT-001 may use. Each one exists in the spec, and each one has a controller in the backend source.

| # | Method and path | Backend controller (file : line) | Used by (verified) | Notes |
| --- | --- | --- | --- | --- |
| 1 | `GET /reminders/today` | `reminder-core/controllers/reminder.controller.ts` : 83 | Mobile `reminderApi.getToday` | Today's occurrences. Query: `patient_id`, `date`. |
| 2 | `GET /reminders/history` | same : 95 | Mobile `reminderApi.getOccurrenceRange` | Range `from`/`to`. The backend generates occurrences for the range. |
| 3 | `GET /reminders/streak` | same : 58 | Mobile `reminderApi.getStreak` | Fields: `currentStreak`, `longestStreak`. |
| 4 | `GET /reminders/performance` | same : 44 | Mobile `reminderApi.getPerformance` | Per-day totals and `completionRate`. |
| 5 | `POST /reminders/occurrences/{id}/complete` | same : 153 | Mobile `reminderApi.completeOccurrence` | Body: `reason`. Header: `Idempotency-Key`. |
| 6 | `POST /reminders/occurrences/{id}/skip` | same : 167 | Mobile `reminderApi.skipOccurrence` | Body: `reason`. Header: `Idempotency-Key`. |
| 7 | `POST /reminders/occurrences/{id}/undo` | same : 181 | Mobile `reminderApi.undoOccurrence` | Header: `Idempotency-Key`. |
| 8 | `PATCH /reminders/occurrences/{id}` | same : 67 | Mobile `reminderApi.updateOccurrence` | Body: `override_time`, `override_dose`, `note`. Header: `Idempotency-Key`. |
| 9 | `POST /reminders` | same : 77 | Mobile `reminderApi.createReminder` | Create a reminder. Payload shape: PENDING field-level verification. |
| 10 | `GET /progress/persons` | `progress/controllers/progress.controller.ts` : 70 | Mobile `useTreatmentProgressSummary` (`/progress/persons`) | Persons list for the treatment progress summary. |

### 4.1 Not yet verified for FEAT-001

- **Response field names and types** for all 10 endpoints. The mobile client types (for example `ReminderOccurrence`, `ReminderPerformance`, `ReminderStreak`) are **client assumptions** until the backend confirms them against its DTOs. Backend task: `TASK-BE-001`.
- **Whether the report screen uses more `/progress` endpoints** (for example `/progress/aggregate`). Mobile task: `TASK-MB-001`.

## 5. Known issues (must be resolved in the backend repository)

1. **Two breaking changes vs the baseline are not recorded in the changelog.**
   - `/auth/dev-login` is removed from the spec.
   - Schema `RegisterInstallDto` no longer requires `secret` (a downgrade).
   The changelog requires an entry for every contract change. Owner decision needed: record them in `openapi/CHANGELOG.md` as a new entry, and decide whether to refresh the baseline.
2. **Baseline is stale** (`V1.0.0`). The diff is therefore noisy. Owner decision: refresh the baseline to the current spec after the changelog entry is written.
3. **133 lint warnings** (section 3). Not blocking. Owner decision whether to require `Idempotency-Key` on more operations.

## 6. Change rules for this contract

- Additive changes (new optional fields, new endpoints) are minor versions. Record them in the changelog.
- Removing or renaming a path, method, or required field is a major version, with a migration note and owner approval.
- A change to any endpoint in section 4 needs the mobile and admin agents to review it before merge.
- Consumers must not call an endpoint that is not in this file.

## 7. Change log

| Date | Change | By |
| --- | --- | --- |
| 2027-01-01 | Contract finalized for FEAT-001 scope. Verification results recorded. Status set to `APPROVED` for section 4. | Orchestrator, per owner instruction |

## 8. Decisions recorded 2027-01-01 (owner-approved)

These decisions answer the backend's Step 1 questions (`TASK-BE-001`).

| # | Question | Decision |
| --- | --- | --- |
| Q1 | Which endpoint is the FEAT-001 "Today" payload? | `GET /reminders/today`. The mobile app uses it. `GET /routines/today` and the care-report endpoints are **not** in FEAT-001 scope. |
| Q2 | Caregiver semantics (actor-owned vs subject-resolved) | Keep as implemented. Document it. No behaviour change. |
| Q3 | Entity fields in responses (for example `claim_token`) | Document the public fields. Mark internal fields as **non-contractual**. No runtime change in FEAT-001. Removing them is a separate, changelogged change. |
| Q4 | Adherence counts with absent statuses | Keep current behaviour (absent statuses omitted). Document it. |
| Q5 | `attribution` keys stay camelCase | Keep. Document it. Any normalization is a separate breaking change. |
| Q6 | Scope of Step 2 | Only the 10 endpoints in section 4. Add response schemas with Swagger decorators and `openapi:generate`. Additive change, so a minor version. Changelog entry required. Baseline refresh is deferred. |

Consequence: the breaking changes in section 5 stay as they are, and each is documented in the changelog without reversal. Baseline refresh is a later owner decision.
