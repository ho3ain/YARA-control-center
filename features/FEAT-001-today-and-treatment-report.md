# FEAT-001: Finalize the "Today" page and the treatment status report

| Field | Value |
| --- | --- |
| Feature ID | `FEAT-001` |
| Status | `READY` (contract `API-001` approved for scope; owner decisions O1–O3 below) |
| Owner | Orchestrator |
| Repositories | `backend` (verify and document), `mobile` (implement), `admin` (impact check only) |
| Contracts | `API-001` (section 4: 10 endpoints) |
| Tasks | `TASK-BE-001`, `TASK-MB-001`, `TASK-AD-001` |
| Created | 2027-01-01 |

## 1. Problem

The mobile app has two screens that show a patient's daily reminders and treatment progress. They are not yet finished:

- **Today** (`امروز`): daily reminders, completion actions, and streak.
- **Treatment status report** (`گزارش عملکرد و وضعیت درمان`): the treatment progress summary and its report.

Some of their data is backed by the server, and some is stored only on the device. The contract must cover only the server-backed part.

## 2. Goals

1. The Today screen shows the server's reminder occurrences for the day and the patient's streak.
2. Complete, skip, undo, and edit actions call the matching server endpoints, use an `Idempotency-Key`, and show the server's result.
3. The treatment report shows the server's progress summary, with real loading, empty, and error states.
4. The backend confirms the response shapes for these endpoints, so the client types stop being assumptions.

## 3. Non-goals

- New endpoints. Everything must exist in `API-001` section 4.
- Changing data that lives only on the device (see section 5).
- Any change to the admin panel beyond an impact check. The panel does not use these endpoints (verified by search).
- Release, store submission, or production configuration.

## 4. Scope (server-backed)

| Endpoint (API-001) | Used for | Owner |
| --- | --- | --- |
| `GET /reminders/today` | Today's occurrences | Mobile |
| `GET /reminders/history` | Range (7-day) feed for reminder scheduling | Mobile |
| `GET /reminders/streak` | Streak counter | Mobile |
| `GET /reminders/performance` | Daily completion rate | Mobile |
| `POST /reminders/occurrences/{id}/complete` | Mark done | Mobile |
| `POST /reminders/occurrences/{id}/skip` | Mark skipped | Mobile |
| `POST /reminders/occurrences/{id}/undo` | Undo | Mobile |
| `PATCH /reminders/occurrences/{id}` | Edit time, dose, note | Mobile |
| `POST /reminders` | Create reminder (only if already used by the screen) | Mobile |
| `GET /progress/persons` | Treatment progress summary | Mobile |

Mobile code that this touches (verified by reading, 2027-01-01):
- `src/features/today/screens/TodayScreen.tsx` (about 1,680 lines)
- `src/features/today/hooks/useReminders.ts`
- `src/features/treatment/screens/TreatmentScreen.tsx` (about 700 lines)
- `src/features/treatment/components/TreatmentProgressBanner.tsx` (contains `گزارش عملکرد و وضعیت درمان`)
- `src/features/treatment/components/TreatmentProgressCard.tsx`
- `src/features/treatment/hooks/useTreatmentProgressSummary.ts` (calls `/progress/persons`)
- `src/lib/api/endpoints/reminder.ts`, `src/lib/api/endpoints/progress.ts`

## 5. Out of scope: device-only data

The screens also read data that is stored only on the device. FEAT-001 does **not** change or sync it:
- the offline action queue (`useOfflineSync`, `useOfflineQueue`)
- the local medication reminder store (`localMedicationManagement`, `useLocalMedicationReminderStore`)
- the treatment plan store (`useTreatmentPlanStore`) and custom measurement store

Any future sync of this data is a separate feature with its own contract.

## 6. Acceptance criteria

1. **AC-1** Today shows the occurrences returned by `GET /reminders/today` for the selected date. An empty response shows an empty state, not placeholder data.
2. **AC-2** Each complete, skip, undo, and edit action sends the matching request with an `Idempotency-Key` header. The UI updates from the server response. A failed request shows an error and leaves the previous state in place.
3. **AC-3** The streak value comes from `GET /reminders/streak`. No streak is calculated on the device.
4. **AC-4** The treatment progress summary comes from `GET /progress/persons`. Loading, empty, and error states are all shown.
5. **AC-5** Every response field the client reads is confirmed against the backend DTO (`TASK-BE-001`) before the mobile PR merges. Any mismatch is fixed in the contract first.
6. **AC-6** `npm run typecheck` and `npm test` pass in `YARA_APP`. The manual test checklist in section 8 is completed and recorded.
7. **AC-7** The admin impact check (`TASK-AD-001`) records "no change needed" or lists the exact impact.

## 7. Dependencies and sequence

1. `TASK-BE-001` step 1 (response shape report) runs first. It takes about one session.
2. `TASK-MB-001` may start immediately, but it must not merge until `TASK-BE-001` step 1 is reported. Shape mismatches change the mobile code.
3. `TASK-BE-001` step 2 (document the 2 breaking changes and confirm fixes) can run in parallel with mobile work.
4. `TASK-AD-001` runs in parallel. It is read-only.
5. QA (manual checklist, section 8) runs after `TASK-MB-001` merges.

## 8. Manual test checklist (owner, after merge)

Run the backend locally (PostgreSQL and Redis required, see `.env.example` names only), the mobile app with `EXPO_PUBLIC_API_BASE_URL` pointing at it, and a test patient account provided by the owner.

- [ ] Today shows today's occurrences and the correct count
- [ ] Complete, skip, undo each change the state, and the change survives a reload
- [ ] Edit time and dose, then reload: the edit is kept
- [ ] Streak matches the server value
- [ ] Offline: a queued action is not shown as sent until the server confirms
- [ ] Treatment report opens from `گزارش عملکرد و وضعیت درمان`, and its numbers match the server
- [ ] Error state: turn the backend off and confirm the screens show an error, not stale data

Results are recorded in the handoff log of this file.

## 9. Owner decisions needed

- **O1** Confirm that `گزارش عملکرد و وضعیت درمان` is the entry point in `TreatmentProgressBanner`, and that it opens the report that reads `/progress/persons`. The mobile agent will confirm the navigation target in `TASK-MB-001`.
- **O2** Confirm that device-only data stays out of scope (section 5).
- **O3** Decide on the two breaking changes and the baseline refresh (`API-001` section 5). FEAT-001 does not depend on this decision, because none of its endpoints changed.

## 10. Risks

| Risk | Mitigation |
| --- | --- |
| Client types don't match backend responses | AC-5: `TASK-BE-001` shape report before mobile merge |
| Screens mix device and server data | Section 5 scope rule; mobile PR must list every server call |
| Large screen files (1,680 lines) increase merge conflicts | Mobile agent changes only the named components, and reports any larger refactor to the orchestrator first |
| Offline queue sends duplicate actions | `Idempotency-Key` on every mutating call (AC-2) |

## 11. Handoff log

| Date | Session | Status | Next action | Blockers |
| --- | --- | --- | --- | --- |
| 2027-01-01 | Orchestrator | READY | Owner answers O1–O2; sessions start | — |

## 12. Decisions recorded 2027-01-01

- **O1:** Not yet confirmed. The mobile agent confirms the navigation target of `گزارش عملکرد و وضعیت درمان` in `TASK-MB-001` step 3.
- **O2:** Confirmed. Device-only data stays out of scope.
- **O3:** Owner accepted the recommendation. The two breaking changes are documented in the changelog (not reversed). Baseline refresh is deferred. FEAT-001 does not depend on it.
- **Backend Step 1 questions Q1–Q6:** answered in `contracts/api/API-001-backend-openapi-v1.md` section 8. The backend's Step 2 may start.
- **Panel:** impact check may start now (`TASK-AD-001`).
- **Mobile:** steps 1–3 of `TASK-MB-001` may start now. No merge before the backend shape report is confirmed.
