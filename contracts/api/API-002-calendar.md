# API-002: Calendar month read and medication inventory scope (FEAT-002 T-12/T-13, D-3)

| Field | Value |
| --- | --- |
| Contract ID | `API-002` |
| Status | `DRAFT` |
| Version | `V1.8.0` (additive over `API-001` `V1.7.0`) |
| Owner | Backend agent |
| Consumers | Mobile agent (`YARA_APP`); Admin not affected |
| Source of truth | `YARA_BACKEND` → `main` commit `0e7cfe4127223c8ec7d38982854ee3268de2447d` (read-only clone, read 2027-01-01) |
| Task | `TASK-BE-003` (steps 1–4); `FEAT-002` T-12, T-13, decisions D-1/D-3 |
| Last updated | 2027-01-01 |

## 1. Overview

This contract gives the mobile app the data for the header calendar sheet (`FEAT-002` T-12): the days on which a medication runs out, the days with an appointment, the streak, and the monthly report for one month, all in the patient's timezone. It adds **one** new additive read endpoint, `GET /calendar/month`, and documents two existing endpoints that the feature relies on: `GET /medication/my/inventory/{patientMedicationId}` (the API-001 gap from decision D-2/R-07, documented here as contract scope) and `GET /booking/mine` (dependency only — it is **not** changed). No existing response shape is modified.

## 2. Source of truth (verification basis)

Every claim below was verified against a read-only clone of `YARA_BACKEND` at commit `0e7cfe4127223c8ec7d38982854ee3268de2447d` (branch `main`), on 2027-01-01. No `.env` values were read. File/line citations refer to that commit.

| Data item | Verified source (file : line) |
| --- | --- |
| Streak calculation and rule | `src/modules/reminder-core/services/reminderOccurrence.service.ts` : 223–314 (`isSuccessfulDay` rule : 236–244; past occurrences filtered on `due_at < today-local-midnight` : 249–254; current streak ends **yesterday** : 283–291; longest streak over all history : 293–312; response `max(longestStreak, currentStreak)` : 312–314) |
| Streak response fields | `src/modules/reminder-core/dto/reminder-response.dto.ts` : 290–296 (`ReminderStreakDto`: `currentStreak`, `longestStreak`); endpoint `GET /reminders/streak` `reminder.controller.ts` : 85–90 |
| Per-day performance aggregation | `reminderOccurrence.service.ts` : 146–220 (patient timezone : 158; `due_at` range filter : 163–168; patient-local day bucketing of `due_at` : 173–214; `completionRate = completed/total*100`, `0` when `total=0` : 215–218); endpoint `GET /reminders/performance` `reminder.controller.ts` : 63–71; row DTO `reminder-response.dto.ts` : 262–287 (`date`, `total`, `completed`, `skipped`, `missed`, `pending`, `completionRate`) |
| Occurrence storage columns | `src/entities/reminder/reminder-occurrence.entity.ts` : 24–53 (`occurrence_id`, `reminder_id`, `patient_id`, `due_at`, `status`, `override_time`, `override_dose`, `note`, timestamps); status enum `src/modules/reminder-core/enums/reminder-occurrence-status.enum.ts` (`due`, `completed`, `skipped`, `missed`, `cancelled`) |
| Patient timezone + fallback | `src/entities/user-profiles/patient.entity.ts` : 54–55 (`timezone`, default `'Asia/Tehran'`); fallback pattern `reminderOccurrence.service.ts` : 158, 233 |
| Inventory endpoint (existing) | `src/modules/medication/controllers/medicationInventory.controller.ts` : 27 (prefix `medication/my/inventory`), : 52–65 (`GET :patientMedicationId`, roles, `VIEW_MEDICATIONS`); service `src/modules/medication/services/medicationInventory.service.ts` : 235–251 (`getInventory`, `NotFoundException('Inventory not found')` : 248); subject check `src/modules/medication/services/patientMedication.service.ts` : 194–217 (`NotFoundException('Patient medication not found')` : 217) |
| Inventory columns | `src/entities/medication/medication-inventory.entity.ts` : 24–71 (all fields listed in §4.2); checks : 17–22 |
| Runout (`depletion_estimated_at`) calculation | `src/modules/medication/services/medicationDepletion.service.ts` : 26–81 (`remaining_count ≤ 0` → set to now : 37–41; 14-day TAKEN-log lookback : 49–63; no rate → `null` and previous value kept : 64–67; `estimateDepletionDate = now + remaining/dailyRate` : 69–75); `src/modules/medication/utils/depletionCalculator.util.ts` : 2–23; subject query DTO `src/modules/userProfile/dto/patient-context-query.dto.ts` : 6–34 |
| Booking list (existing) | `src/modules/booking/booking.controller.ts` : 105 (`@Controller('booking')`), : 151–156 (`GET mine`, no query params); service `src/modules/booking/booking.service.ts` : 2344 (`listForPatient`), : 2377–2382 (actor-keyed `patient_user_id`/`created_by_user_id`/`payer_user_id`, `ORDER BY created_at DESC LIMIT 100`); view fields : 173–213 (`BookingView`), slot start columns : 39, 41 (`s.starts_at AS starts_at / slot_starts_at`) |
| Subject resolution | `src/modules/userProfile/services/patientAccess.service.ts` : 70–160 (`resolvePatientForActor`: self branch : 73–80, patient lookup : 88–101, doctor branch : 103–115, caregiver branch : 117–146); permission assertion : 196–204 |

Owner decisions applied (TASK-BE-003 sections 6–7, orchestrator confirmation 2027-01-01; consistent with `FEAT-002` D-1/D-3):

a. Caregiver access to `GET /calendar/month` requires **both** `MANAGE_REMINDERS` and `VIEW_MEDICATIONS`.
b. Roles for `GET /calendar/month`: `patient` and `caregiver` only.
c. Refill runout days are the days where the **stored** `depletion_estimated_at` falls in the month, **even when `refill_in_progress` is true**; the response also returns `refill_in_progress` (per runout day). A stale stored value is returned **as stored** — the limitation is documented in §7.
d. Month totals are the sums of the per-day counters, plus a month-level `completionRate` with the same formula as the per-day rate.
e. `GET /calendar/month` returns `appointment_days` computed **inside the endpoint**, from its own query bounded by the month and the patient timezone; `GET /booking/mine` is **not** changed.

## 3. Endpoints / operations

### 3.1 NEW — `GET /calendar/month` (additive)

| Aspect | Value |
| --- | --- |
| Method / path | `GET /calendar/month` |
| Auth | Bearer JWT; guards `JwtAccessGuard` + `RolesGuard` (same pattern as `reminder.controller.ts` : 46–48) |
| Roles | `patient`, `caregiver` (decision b; precedent `reminder.controller.ts` : 47) |
| Query — `month` | **Required.** `YYYY-MM` (for example `2027-01`). Server-validated; `400` otherwise. Defines the window [first day 00:00, last day 23:59:59.999] in the subject's timezone. |
| Query — `patient_id` | Optional UUID. Same subject-resolution semantics as `/reminders/*` (`resolvePatientForActor`): omitted → the actor's own patient profile; provided → caregiver/relationship authorization (`patientAccess.service.ts` : 70–160). Matches the `patient_id` pattern of `ReminderPerformanceQueryDto` (`reminder-performance-query.dto.ts` : 9–22). |
| Query — `access_reason` | **Not used.** The existing reminder and medication read patterns carry no `access_reason` (it exists only in L2+ sensitive-view contexts, which this endpoint is not). |
| Caregiver permission | `MANAGE_REMINDERS` **and** `VIEW_MEDICATIONS` (decision a). Precedents: `reminderOccurrence.service.ts` : 152–156, `medicationInventory.controller.ts` : 59–63. |
| Timezone | `user_profiles.patients.timezone` (`patient.entity.ts` : 54–55, default `'Asia/Tehran'`); empty → fallback `'Asia/Tehran'` (decision basis: `reminderOccurrence.service.ts` : 158, 233). All returned dates are patient-local ISO **Gregorian** dates (`YYYY-MM-DD`). No Jalali conversion server-side (consistent with `/progress/aggregate`, `progress.controller.ts` : 86–91). |

Response `200` (illustration of §4.1 fields; every field is backed by the sources in §2):

```json
{
  "month": "2027-01",
  "timezone": "Asia/Tehran",
  "refill_runout_days": ["2027-01-14"],
  "refill_in_progress": { "2027-01-14": false },
  "streak_days": { "currentStreak": 3, "longestStreak": 9 },
  "appointment_days": ["2027-01-08"],
  "report": {
    "days": [
      { "date": "2027-01-01", "total": 2, "completed": 1, "skipped": 0, "missed": 1, "pending": 0, "completionRate": 50 }
    ],
    "totals": { "total": 45, "completed": 38, "skipped": 2, "missed": 3, "pending": 2, "completionRate": 84.4 }
  }
}
```

### 3.2 Existing, documented — `GET /medication/my/inventory/{patientMedicationId}` (NOT changed)

Documented as contract scope per the orchestrator decision (API-001 §4 gap; `FEAT-002` R-07/T-08). The endpoint exists and is unchanged by this contract.

| Aspect | Value (verified) |
| --- | --- |
| Method / path | `GET /medication/my/inventory/{patientMedicationId}` (`medicationInventory.controller.ts` : 27, 52) |
| Auth | Bearer JWT; `JwtAccessGuard` + `RolesGuard` (: 28) |
| Roles | `patient`, `caregiver`, `pharmacist` (: 53) |
| Path param | `patientMedicationId` — UUID, `ParseUUIDPipe` (: 57) |
| Query | `patient_id` (optional UUID, caregiver-managed subject), `access_reason` (optional, ≤ 200 chars) — `PatientContextQueryDto` (`patient-context-query.dto.ts` : 6–34) |
| Authorization | `resolvePatientIdForActor` with `CaregiverPermission.VIEW_MEDICATIONS` (: 59–63) |
| Behaviour | Validates the patient medication belongs to the resolved patient (`getPatientMedicationOrFail`, `patientMedication.service.ts` : 194–217), then returns the single inventory row (`medicationInventory.service.ts` : 235–251) |

### 3.3 Existing dependency — `GET /booking/mine` (NOT changed)

Documented because the calendar feature builds on the same booking visibility rule; the endpoint itself keeps its current shape.

| Aspect | Value (verified) |
| --- | --- |
| Method / path | `GET /booking/mine` (`booking.controller.ts` : 105, 151) |
| Auth / roles | Bearer JWT; roles `patient`, `caregiver`, `doctor`, `pharmacist`, `admin`, `super_admin` (: 152) |
| Query params | None (: 151–156) |
| Selection | Actor-keyed: `patient_user_id` OR `created_by_user_id` OR `payer_user_id` = actor (`booking.service.ts` : 2377–2380); `ORDER BY created_at DESC LIMIT 100` (: 2381–2382); **no date filter, no status filter** |
| Response | Array of `BookingView` (`booking.service.ts` : 173–213): `booking_id`, `booking_number`, `patient_user_id`, `provider_user_id`, `service_type_key`, `slot_id`, `status` (free string, : 183), `starts_at`/`ends_at`/`slot_starts_at`/`slot_ends_at` (slot columns : 39, 41), `provider_timezone`, `duration_minutes`, `doctor_name`, `service_title`, `patient_name`, `clinic_name`, `location_id`, `location_address`, and lifecycle timestamps — see the interface for the full list |
| Known limitation | Only the actor's **most recent 100** bookings are returned, so browsing an older month through `/booking/mine` alone can be incomplete. This is a documented property of the existing endpoint, not a change made by this contract. |

## 4. Requests / responses

### 4.1 `GET /calendar/month` response — field-by-field source mapping

| Field | Type | Verified source / calculation |
| --- | --- | --- |
| `month` | string `YYYY-MM` | Echo of the request `month`. |
| `timezone` | string | `patients.timezone` (`patient.entity.ts` : 54–55); fallback `'Asia/Tehran'` (`reminderOccurrence.service.ts` : 158, 233). |
| `refill_runout_days` | string[] (`YYYY-MM-DD`), ascending, unique | Unique patient-local dates **within the month** derived from the **stored** `medication_inventory.depletion_estimated_at` (`medication-inventory.entity.ts` : 38–43), returned as stored — the endpoint does **not** recompute the prediction at read time (decision c). The value itself is computed by `MedicationDepletionService.updatePrediction` (`medicationDepletion.service.ts` : 26–81): `remaining_count ≤ 0` → now (: 37–41); otherwise a 14-day TAKEN-log lookback gives `dailyRate` (: 49–63) and `estimateDepletionDate = now + remaining/dailyRate` (: 69–75, `depletionCalculator.util.ts` : 17–23). The marker is emitted **regardless of `refill_in_progress`** (decision c). Rows with `depletion_estimated_at IS NULL` produce no marker; dates outside the month are excluded; multiple medications on one day collapse to a single date. Limitation: a stored value can be stale (kept from the last computation when the lookback yields no rate, `medicationDepletion.service.ts` : 64–67); it is still returned as stored (§7 item 3). |
| `refill_in_progress` | object — one entry per date in `refill_runout_days`, value boolean | `true` for a runout day when **any** inventory row contributing that date has `refill_in_progress = true` (column `medication_inventory.refill_in_progress`, `medication-inventory.entity.ts` : 57–58, default `false`); `false` otherwise. Keys are exactly the dates of `refill_runout_days` (decision c). Read as stored, same as `refill_runout_days`. |
| `streak_days.currentStreak` | number ≥ 0 | Identical rule and value as `GET /reminders/streak` (`reminderOccurrence.service.ts` : 283–291): consecutive successful patient-local days ending **yesterday** (today is not counted). Successful day = `total > 0 ∧ completed > 0 ∧ missed = 0 ∧ skipped = 0` (: 236–244) — decision D-1 keeps this backend rule. |
| `streak_days.longestStreak` | number ≥ 0 | Identical rule as `GET /reminders/streak` (`reminderOccurrence.service.ts` : 293–312): longest run of consecutive successful days over all history; returned value satisfies `longestStreak ≥ currentStreak` (: 312–314). |
| `appointment_days` | string[] (`YYYY-MM-DD`), ascending, unique | Days in the month with at least one actor-visible booking whose slot start falls in the month. Visibility is the `/booking/mine` rule (`booking.service.ts` : 2377–2380); the start column is the slot start `s.starts_at` (`BOOKING_VIEW_SELECT` : 39, 41 → `BookingView.starts_at` : 196–198), mapped to the patient-local date. Bookings without a slot start (`starts_at IS NULL`) cannot mark a day. Computed **inside this endpoint** by its own query bounded by the month window and the patient timezone (decision e); `GET /booking/mine` is not changed. Status filter: **PENDING DISCOVERY** (§7 item 1). |
| `report.days[]` | array of `ReminderPerformanceDayDto` rows, ascending by `date` | Same aggregation as `GET /reminders/performance` for `from` = month start, `to` = month end (`reminderOccurrence.service.ts` : 146–220): occurrences filtered on `due_at` (: 163–168) and bucketed by the patient-local date of `due_at` (: 173–214) — note this is `due_at`, **not** `override_time` (override-aware selection exists only in today/history, : 500–563). Row fields `date`, `total`, `completed`, `skipped`, `missed`, `pending`, `completionRate` (`reminder-response.dto.ts` : 262–287). `pending` counts every status other than `completed`/`skipped`/`missed` (i.e. `due` and `cancelled`; enum `reminder-occurrence-status.enum.ts`). `completionRate = completed/total*100`, `0` when `total = 0` (: 215–218). Days with zero occurrences are **absent** from `days[]` (the summary is built only from returned occurrences, : 173–214). |
| `report.totals` | object | Month sums over `report.days[]`: `total`, `completed`, `skipped`, `missed`, `pending`; plus month-level `completionRate = Σcompleted / Σtotal * 100`, `0` when `Σtotal = 0` (decision d; same formula as the per-day rate, : 215–218). New month-level aggregation over the verified `reminder_occurrences` columns — added by this task, per `TASK-BE-003` rule §3 ("a real calculation that … is added in this task"). |

No existing response shape is changed by any field above: `streak_days` mirrors the existing `ReminderStreakDto`, `report.days[]` mirrors the existing `ReminderPerformanceDayDto`, and the remaining fields are new fields on a new endpoint.

### 4.2 `GET /medication/my/inventory/{patientMedicationId}` response (existing, unchanged)

`MedicationInventory` entity (`medication-inventory.entity.ts` : 24–71):

| Field | Type / constraint (verified) |
| --- | --- |
| `inventory_id` | UUID, PK (: 24–26) |
| `patient_medication_id` | UUID, unique (: 28–29) |
| `initial_count` | integer, ≥ 0 (: 30–31, check : 17) |
| `remaining_count` | integer, default 0, ≥ 0 and ≤ `initial_count` (: 33–35, check : 19–21) |
| `refill_threshold` | integer, default 5, ≥ 0 (: 36–37, check : 22) |
| `depletion_estimated_at` | timestamptz, nullable (: 38–43) |
| `last_updated_count` | timestamptz, nullable (: 44–50) |
| `last_taken_at` | timestamptz, nullable (: 51–57) |
| `refill_in_progress` | boolean, default false (: 57–58) |
| `refill_reminder_enabled` | boolean, default true (: 60–66) |
| `created_at`, `updated_at` | timestamptz (: 68–71) |

Note: the depletion prediction summary (`remaining_days`, `prediction_confidence` — `medicationDepletion.service.ts` : 84–124) is **not** part of this GET response and is not in scope here.

### 4.3 `GET /booking/mine` response (existing, unchanged)

Array of `BookingView` — fields as listed in §3.3, from `booking.service.ts` : 173–213. Reused by the mobile app for day-detail screens; the calendar markers come from `GET /calendar/month` (§4.1 `appointment_days`).

## 5. Errors

Common to all endpoints: `401` (missing/invalid JWT), `403` (role or permission failure).

`GET /calendar/month` (new path; additive):

| Status | When | Source |
| --- | --- | --- |
| 400 | `month` not `YYYY-MM`; `patient_id` not a UUID | New request validation (same class-validator pattern as `ReminderPerformanceQueryDto`) |
| 404 | `PATIENT_PROFILE_REQUIRED` (self-patient without profile) or `Patient not found` | `patientAccess.service.ts` : 73–80, : 101 |
| 403 | `SUBJECT_ACCESS_DENIED` (no active caregiver relationship) / `PERMISSION_REVOKED` (missing `MANAGE_REMINDERS` or `VIEW_MEDICATIONS`) | `patientAccess.service.ts` : 117–146, : 196–204 |

The error body envelope follows the backend's global exception format; the exact shape is PENDING DISCOVERY until implementation (§7).

`GET /medication/my/inventory/{patientMedicationId}` (existing, verified):

| Status | When | Source |
| --- | --- | --- |
| 400 | `patientMedicationId` not a UUID | `ParseUUIDPipe` (`medicationInventory.controller.ts` : 57) |
| 404 | `Patient medication not found` — medication does not exist for the resolved patient | `patientMedication.service.ts` : 217 |
| 404 | `Inventory not found` — no inventory row for that patient medication | `medicationInventory.service.ts` : 248 |
| 403 | `SUBJECT_ACCESS_DENIED` / `PERMISSION_REVOKED` | `patientAccess.service.ts` : 117–146, : 196–204 |

`GET /booking/mine` (existing, unchanged): standard `401`/`403` only (no body validation).

## 6. Versioning & compatibility

- `V1.8.0` is **additive** over `API-001` `V1.7.0`: one new read endpoint (`GET /calendar/month`); zero changes to existing paths, methods, query contracts, response shapes, or error shapes. The two documented endpoints (§3.2, §3.3) are unchanged.
- Additive changes are minor versions (`contracts/README.md` §7; `API-001` §6).
- Consumers: mobile (`YARA_APP`) for §3.1 and §3.2/§3.3; admin is unaffected.
- `booking.status` values are free strings today (`BookingView.status`, `booking.service.ts` : 183). Clients must treat them as opaque; a fixed status enum would be a separate contract change.
- Read-only endpoints: no `Idempotency-Key` requirement.
- Implementation must not change `/reminders/*`, `/booking/mine`, or the inventory GET responses (additive rule, `TASK-BE-003` §3).

## 7. Open items (PENDING DISCOVERY)

1. **Appointment-day status filter.** `/booking/mine` applies no status filter today (`booking.service.ts` : 2377–2382), so `HELD`/`EXPIRED` bookings with a slot start would mark days. Default for implementation: same set as `/booking/mine` (no status filter), unless the orchestrator decides a narrower filter before implementation.
2. **Error envelope** for `GET /calendar/month` (exact body of the backend's global exception filter) — to be matched at implementation.
3. **Stale runout dates (documented limitation, decision c).** `refill_runout_days` and `refill_in_progress` reflect the **stored** `depletion_estimated_at` as-is; the endpoint does not recompute the prediction at read time. The stored value can be stale: `MedicationDepletionService.updatePrediction` keeps the previous value when the 14-day TAKEN-log lookback yields no rate (`medicationDepletion.service.ts` : 64–67) and sets it to `now` when `remaining_count ≤ 0` (: 37–41).
4. **Carried limitation (documented, not a defect):** `/booking/mine` returns only the actor's most recent 100 bookings with no date filter (§3.3); the computed `appointment_days` inside `GET /calendar/month` is not subject to that LIMIT because it is computed by the endpoint's own month-bounded query in the patient timezone (decision e).

## 8. Change log

| Date | Change | By |
| --- | --- | --- |
| 2027-01-01 | `V1.8.0` DRAFT created (`TASK-BE-003` step 4): added `GET /calendar/month`; documented existing `GET /medication/my/inventory/{patientMedicationId}` and `GET /booking/mine`. Coverage table confirmed at checkpoint; owner decisions of 2027-01-01 applied (caregiver permissions, roles, runout semantics, month `completionRate`, `appointment_days` computed in-endpoint). | Backend agent |
| 2027-01-01 | Amended per owner decisions (`TASK-BE-003` §§6–7, decisions a–e): `refill_in_progress` added to the response (one entry per runout day); `depletion_estimated_at` returned **as stored**, with the stale-value limitation documented (§7 item 3); `appointment_days` wording aligned to "computed inside the endpoint, month- and timezone-bounded". | Backend agent |
