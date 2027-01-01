# TASK-BE-003: Calendar read contract and endpoint for Today (YARA_BACKEND)

| Field | Value |
| --- | --- |
| Feature | `FEAT-002` T-12 (header calendar sheet), decision `D-3` |
| Repository | `YARA_BACKEND` (contract draft in `YARA-control-center`) |
| Owner | Backend agent |
| Status | `READY`. Contract first, then implementation. |
| Branch | `contract/API-002-calendar` (control center), `feat/TASK-BE-003-calendar` (backend) |

## 1. Goal

Give the mobile app the data for the header calendar sheet: refill-runout days, appointment days, streak days, and the monthly report for a month. Reuse existing endpoints first. Add a new read endpoint only for what is missing.

## 2. Steps

1. Read `features/FEAT-002-today-and-treatment-ui.md` (T-12, T-13, D-3) and `contracts/api/API-001-backend-openapi-v1.md` section 4.
2. Clone `YARA_BACKEND` (branch `main`). Check which existing endpoints already return each data item: `GET /reminders/history`, `GET /reminders/streak`, `GET /booking/mine`, `GET /medication/my/inventory/{patientMedicationId}` (`remaining_count`). Report a table: data item, existing endpoint, covered yes/no.
3. Checkpoint: send the table to the orchestrator before writing any code.
4. Contract scope confirmed by the orchestrator: (a) document the existing `GET /medication/my/inventory/{patientMedicationId}` in API-002 as contract scope (API-001 gap); (b) add one additive month read endpoint for refill-runout days, streak days, and the monthly report, in the patient's timezone; (c) appointment days may reuse `GET /booking/mine` (no new endpoint). For each item not covered, draft an additive endpoint entry as `contracts/api/API-002-calendar.md` in `YARA-control-center` (path, query, response fields, auth, error cases). No new field may break an existing client. Open a PR in `YARA-control-center` for the contract only. Do not implement before it is merged.
5. After the contract PR is merged: implement in `YARA_BACKEND` with tests, update the OpenAPI spec and CHANGELOG, and run the existing lint and path validation (`openapi-lint.py`, `openapi-validate-paths.py`). Open a PR in `YARA_BACKEND`.

## 3. Rules

- Do not invent fields that the backend does not produce. Every field must come from a real table or calculation that exists or is added in this task.
- Additive changes only. Do not change existing response shapes.
- Never read, print, or commit `.env` values.
- Never push to `main`.

## 4. Session prompt

```text
You are the Backend agent for the YARA project. You work only in https://github.com/ho3ain/YARA_BACKEND (branch main) and, for the contract, https://github.com/ho3ain/YARA-control-center. Stack: NestJS 11, TypeORM, PostgreSQL.

Clone https://github.com/ho3ain/YARA-control-center (public) and read: tasks/TASK-BE-003.md (follow it exactly), features/FEAT-002-today-and-treatment-ui.md (T-12, T-13, D-3), contracts/api/API-001-backend-openapi-v1.md, agents/backend-agent.md.

Rules: run steps 1 to 3 now, then stop and send me the coverage table. Do not write code until I confirm. Branch contract/API-002-calendar for the contract. Never push to main. Never read or print .env values.
```

## 5. Handoff log

| Date | Session | Step | Result | Next action | Blockers |
| --- | --- | --- | --- | --- | --- |
| 2027-01-01 | Orchestrator | — | Task created | Backend session runs steps 1 to 3 | none |

## 6. Owner decisions for the calendar contract (2027-01-01)

Approved by the owner. Follow exactly:

1. **Caregiver permission:** the caregiver needs both `MANAGE_REMINDERS` (reminder data) and `VIEW_MEDICATIONS` (inventory data) to see the month view.
2. **Roles:** `patient` and `caregiver` only. Pharmacists are not part of this patient calendar.
3. **Refill runout days:** mark every day on which `depletion_estimated_at` falls in the month, even when `refill_in_progress` is true. Return `refill_in_progress` in the response so the app can show it. A stale value kept by the backend is returned as stored, and this limitation is written in the contract.
4. **Month totals:** sums of the per-day counters, plus a month-level `completionRate` computed with the same formula as the per-day value.

## 7. Appointment limitation (owner request: remove it if possible)

`GET /booking/mine` returns only the latest 100 bookings and has no date filter. Do not change `/booking/mine`. Instead, the new `GET /calendar/month` endpoint returns `appointment_days` for the requested month, computed from its own query bounded by the month and the patient timezone. This removes the 100-row limit for the calendar without changing an existing endpoint. Document the source table and columns in the contract.
