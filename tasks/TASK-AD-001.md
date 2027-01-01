# TASK-AD-001: Admin panel impact check for FEAT-001

| Field | Value |
| --- | --- |
| Task ID | `TASK-AD-001` |
| Feature | `FEAT-001` |
| Repository | `YARA_PANEL` |
| Owner | Admin agent |
| Status | `READY` |
| Contracts | `API-001` (section 4) |
| Depends on | none |
| Branch | none unless a change is needed (then `feat/FEAT-001-admin-impact`) |

## 1. Goal

Confirm whether the admin panel uses any FEAT-001 endpoint or screen, and report the result. This is a read-only check.

## 2. Background (verified 2027-01-01)

A search of `src/` found no use of `reminders` or `progress` endpoints in the panel. The panel's "treatment stages" (`/content/admin/treatment-stages`) are admin content, a different concept from the mobile treatment screen. The panel has no page named Today or treatment status report.

## 3. Steps

1. Read `agents/admin-agent.md` and `repositories/admin.md`.
2. Search `src/` for: `reminders`, `/progress`, `persons`, `aggregate`, `occurrence`, `streak`, `performance`, `today`, and the Persian titles `امروز` and `گزارش عملکرد`. Exclude test files.
3. For each hit, decide: (a) unrelated (for example a different "today" filter), or (b) a FEAT-001 dependency.
4. Write the result as a table in the handoff log: search term, file : line, verdict (a or b), reason.
5. If the verdict is (a) for all hits, report "no change needed" and stop. Do not open a PR.
6. If any hit is (b), stop and report to the orchestrator. Do not change code. The orchestrator will decide whether to add a task.

## 4. Acceptance criteria

- AC-7 of `FEAT-001` is met: the panel impact is recorded as "no change needed" or as an exact list of impacts.
- No change in `YARA_PANEL` unless the orchestrator asks for it.

## 5. Rules

- Read only. Do not run the dev server or build, since neither is needed for this check.
- Never read, print, or commit `.env` values. The `.env` file is tracked in Git and is a known security item (see `repositories/admin.md` section 6). Do not open it.
- Never push to `main`.

## 6. Session prompt

```text
You are the Admin agent for the YARA project. You work only in https://github.com/ho3ain/YARA_PANEL (branch main). Stack: React 18, Vite 7, MUI 5, react-router 7.

Coordination rules: https://github.com/ho3ain/YARA-control-center (branch main). Read these first:
- repositories/admin.md
- agents/admin-agent.md (section 8 is your master prompt; this prompt is your task)
- features/FEAT-001-today-and-treatment-report.md (section 3: the panel is out of scope except for an impact check)
- tasks/TASK-AD-001.md (your task; follow it exactly)

Rules: this is a read-only check. Do not change code. Do not open, print, or commit the .env file. Never push to main.

Run the search in tasks/TASK-AD-001.md step 2, classify each hit, and write the table in the FEAT-001 handoff log via the control center. If every hit is unrelated, report "no change needed" and stop. If any hit is a FEAT-001 dependency, stop and report it to the orchestrator.
```

## 7. Handoff log

| Date | Session | Result | Next action | Blockers |
| --- | --- | --- | --- | --- |
| 2027-01-01 | Orchestrator | Task created | Admin session runs the impact check | — |

## 8. Status (2027-01-01)

- May start now.
- Read the control center by cloning `https://github.com/ho3ain/YARA-control-center` (public). Do not use raw file URLs.
