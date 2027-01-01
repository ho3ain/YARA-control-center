# TASK-MB-003: Treatment report and progress UI corrections (YARA_APP)

| Field | Value |
| --- | --- |
| Feature | `FEAT-002` section E |
| Repository | `YARA_APP` |
| Owner | Mobile agent |
| Status | `READY` for items marked `OK-TO-START`. R-01 waits for `D-4`. |
| Branch | `feat/FEAT-002-treatment-report-ui` |

## 1. Goal

Implement R-02 to R-07 (R-01 after `D-4`). Each item is closed by its ID.

## 2. Steps

1. Clone `https://github.com/ho3ain/YARA-control-center` and read `features/FEAT-002-today-and-treatment-ui.md` section E.
2. Clone `YARA_APP` (branch `main`). Run `npm ci`, `npm run typecheck`, `npm test`. Record the results.
3. Find the report screens: the progress tab screen (`src/features/progress/screens/ProgressScreen.tsx`), its filter and customize controls, the recipient selector (`src/features/treatment/components/CareRecipientSelector.tsx` and the recipient sheet), the records list (`src/features/progress/components/list/`), the chart cards (`src/features/progress/components/charts/`), and the detail screens (`*ProgressDetailScreen.tsx`).
4. Implement R-02 to R-07 one ID at a time, with a test for each.
5. For R-03, confirm how locally saved people are stored on the device before you change the list. Do not send locally saved data to the server.
6. Run `npm run typecheck`, `npm test`, `npm run lint`. All must pass.
7. Open a PR listing each closed ID, the files changed, and a device test note for each.

## 3. Rules

- Do not invent data. Show only real values.
- Never read, print, or commit `.env` values.
- Never push to `main`.

## 4. Session prompt

```text
You are the Mobile agent for the YARA project. You work only in https://github.com/ho3ain/YARA_APP (branch main).

Clone https://github.com/ho3ain/YARA-control-center (public) and read: tasks/TASK-MB-003.md (your task, follow it exactly), features/FEAT-002-today-and-treatment-ui.md section E, agents/mobile-agent.md.

Rules: implement R-02 to R-07 only. R-01 waits for the owner. Branch feat/FEAT-002-treatment-report-ui. Never push to main. Never read or print .env values.

Start with steps 1 and 2 and report the npm results, then wait for my confirmation before you write code.
```

## 5. Handoff log

| Date | Session | Step | Result | Next action | Blockers |
| --- | --- | --- | --- | --- | --- |
| 2027-01-01 | Orchestrator | — | Task created | Mobile session starts steps 1–2 | R-01 (D-4) |
