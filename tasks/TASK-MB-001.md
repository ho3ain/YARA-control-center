# TASK-MB-001: Finalize the Today page and the treatment status report (mobile)

| Field | Value |
| --- | --- |
| Task ID | `TASK-MB-001` |
| Feature | `FEAT-001` |
| Repository | `YARA_APP` |
| Owner | Mobile agent |
| Status | `READY` (may start now; must not merge before `TASK-BE-001` step 1 is reported) |
| Contracts | `API-001` (section 4) |
| Depends on | `TASK-BE-001` step 1 (shape report) before merge |
| Branch | `feat/FEAT-001-today-treatment-report` |

## 1. Goal

Make the Today page and the treatment status report use only the server endpoints in `API-001` section 4, with correct loading, empty, error, and idempotent-action behaviour, as defined in `FEAT-001` section 6.

## 2. Scope

In scope (verified file list in `FEAT-001` section 4):
- `src/features/today/screens/TodayScreen.tsx`
- `src/features/today/hooks/useReminders.ts`
- `src/features/treatment/screens/TreatmentScreen.tsx`
- `src/features/treatment/components/TreatmentProgressBanner.tsx`
- `src/features/treatment/components/TreatmentProgressCard.tsx`
- `src/features/treatment/hooks/useTreatmentProgressSummary.ts`
- `src/lib/api/endpoints/reminder.ts` and `progress.ts`, only to align types with the shape report

Out of scope:
- Device-only data (offline queue, local medication reminder store, treatment plan store, custom measurement store). Do not change how they work (`FEAT-001` section 5).
- Other features, and any refactor of the large screen files. If you think a refactor is needed, report it to the orchestrator first.

## 3. Steps

1. Read the files above and the rules in `agents/mobile-agent.md`.
2. Run `npm ci`, `npm run typecheck`, and `npm test` on the unchanged code. Record the results in the handoff log. Do not change code yet.
3. **Navigation check (O1):** find where `گزارش عملکرد و وضعیت درمان` in `TreatmentProgressBanner.tsx` navigates. Record the target screen name and the endpoints it calls.
4. Wait for `TASK-BE-001` step 1 (shape report). Align the client types in `reminder.ts` and `progress.ts` with the confirmed fields. Remove assumed fields.
5. Implement AC-1 to AC-4 of `FEAT-001`:
   - Today reads `GET /reminders/today` and `GET /reminders/streak`.
   - Complete, skip, undo, and edit send `Idempotency-Key` and update from the server response.
   - The treatment summary reads `GET /progress/persons`, with loading, empty, and error states.
6. Add or update tests for each changed hook and action. Keep existing tests green.
7. Run `npm run typecheck`, `npm test`, and `npm run lint`. All must pass.
8. In the PR description, list every server call that the changed screens make, with the file and line.
9. Open the PR. Reference `TASK-MB-001`, `FEAT-001`, and `API-001`.

## 4. Acceptance criteria

- `FEAT-001` AC-1, AC-2, AC-3, AC-4, AC-6 are met.
- No call to an endpoint that is not in `API-001` section 4.
- No new device-side calculation of streak or completion rate.
- The PR lists every server call in the changed files.

## 5. Rules

- Do not invent endpoints or fields. If the contract doesn't have it, report it to the orchestrator.
- Do not change the API base URL. It comes from `EXPO_PUBLIC_API_BASE_URL`.
- Never read, print, or commit secrets or `.env` values.
- The repository has no CI. Put the local test results in the PR.
- Never push to `main`.

## 6. Session prompt

```text
You are the Mobile agent for the YARA project. You work only in https://github.com/ho3ain/YARA_APP (branch main). Stack: Expo 57, React Native 0.86, React 19, TypeScript, TanStack Query, zustand.

Coordination rules: https://github.com/ho3ain/YARA-control-center (branch main). Read these first:
- repositories/mobile.md
- agents/mobile-agent.md (section 8 is your master prompt; this prompt is your task)
- contracts/api/API-001-backend-openapi-v1.md (section 4: the only endpoints you may call)
- features/FEAT-001-today-and-treatment-report.md
- tasks/TASK-MB-001.md (your task; follow it exactly)

Rules: change only YARA_APP. Branch: feat/FEAT-001-today-treatment-report. Never push to main. Never read or print .env values. Do not merge until the orchestrator confirms the backend shape report (TASK-BE-001 step 1).

Start with steps 1 to 3 of tasks/TASK-MB-001.md: install, run typecheck and tests on the unchanged code, and find the target of the report button. Report those results in the FEAT-001 handoff log via the control center, then wait for the shape report before you change code.
```

## 7. Handoff log

| Date | Session | Step | Result | Next action | Blockers |
| --- | --- | --- | --- | --- | --- |
| 2027-01-01 | Orchestrator | — | Task created | Mobile session starts steps 1–3 | Shape report from TASK-BE-001 before merge |

## 8. Status (2027-01-01)

- Steps 1–3 may start now. Before step 4, wait for the backend shape report to be confirmed.
- Read the control center by cloning `https://github.com/ho3ain/YARA-control-center` (public). Do not use raw file URLs.
