# TASK-MB-002: Today page UI corrections (YARA_APP)

| Field | Value |
| --- | --- |
| Feature | `FEAT-002` section A–D |
| Repository | `YARA_APP` |
| Owner | Mobile agent |
| Status | `READY` for all items of `FEAT-002` section A to D. T-12 monthly report waits for `API-002`. |
| Branch | `feat/FEAT-002-today-ui` |

## 1. Goal

Implement every item T-01 to T-13 of `FEAT-002`. All decisions are resolved. The monthly report part of T-12 waits for the `API-002` contract to be merged; build the sheet and marker parts first.

## 2. Steps

1. Clone `https://github.com/ho3ain/YARA-control-center` and read `features/FEAT-002-today-and-treatment-ui.md`. Read `features/FEAT-001-today-and-treatment-report.md` and `contracts/api/API-001-backend-openapi-v1.md` section 4.
2. Clone `YARA_APP` (branch `main`). Run `npm ci`, then `npm run typecheck`, then `npm test`. Record the results.
3. Resolve `D-2`: read the reminder response and the medication inventory endpoint. For T-08 and R-07, list which fields exist. If a field is missing, write it in the PR as a backend request. Do not guess.
4. Implement T-01 to T-07 in the week strip component. Tests: first-load week, one-week swipe, Today button animation target, selected-day direction.
5. Implement T-08 to T-10 in the task cards. Tests: real name, icon, color, amount; no placeholder text; overdue background.
6. Implement T-11, T-12 (sheet, markers, day navigation), and T-13 with the decisions in `FEAT-002`. Implement the monthly report part of T-12 only after `API-002` is merged.
7. Run `npm run typecheck`, `npm test`, and `npm run lint`. All must pass.
8. Open a PR. In the body, list every ID you closed, the files you changed, and a device test result for each ID (screenshot or short note).

## 3. Rules

- Do not invent data. If the API does not return a value, do not show a placeholder.
- Do not change device-only data (offline queue, local reminder store). See `FEAT-001` section 5.
- Never read, print, or commit `.env` values. Use `EXPO_PUBLIC_API_BASE_URL` only.
- Never push to `main`.

## 4. Session prompt

```text
You are the Mobile agent for the YARA project. You work only in https://github.com/ho3ain/YARA_APP (branch main).

Clone https://github.com/ho3ain/YARA-control-center (public) and read these first: tasks/TASK-MB-002.md (your task, follow it exactly), features/FEAT-002-today-and-treatment-ui.md, features/FEAT-001-today-and-treatment-report.md, contracts/api/API-001-backend-openapi-v1.md, agents/mobile-agent.md.

Rules: implement items T-01 to T-13 of FEAT-002 using the orchestrator decisions in that file. Branch feat/FEAT-002-today-ui. Never push to main. Never read or print .env values. Do not invent data.

Start with steps 1 to 3 of the task, report the npm results and the field check for T-08 and R-07, then wait for my confirmation before you write code.
```

## 5. Handoff log

| Date | Session | Step | Result | Next action | Blockers |
| --- | --- | --- | --- | --- | --- |
| 2027-01-01 | Orchestrator | — | Task created | Mobile session starts steps 1–3 | D-2 field check, D-3 sheet data |
