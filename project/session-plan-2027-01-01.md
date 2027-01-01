# Session plan and prompts (2027-01-01)

Decisions D-1 to D-8 are resolved in `features/FEAT-002` and `features/FEAT-003`. All items are READY.

## Gate order

| Gate | Sessions | Condition to pass |
| --- | --- | --- |
| G0 | Owner merges PR #7 | Docs on `main` |
| G1 (now, parallel) | S1 Mobile FEAT-002, S2 Mobile FEAT-003 (B-00), S3 Backend seed (TASK-BE-002), S4 Backend calendar contract (TASK-BE-003 steps 1 to 4) | Each session stops at its checkpoint and reports to the orchestrator |
| G2 | S3 seed merged (needed by S2 B-03 tests). S4 contract merged (needed by S1 T-12 monthly report) | Orchestrator verifies the PR |
| G3 | S2 B-01 and B-03. S1 T-12 monthly report. S4 implementation | Tests and device check per item |
| G4 | Orchestrator verification of every item ID against FEAT-002 and FEAT-003 | Each ID has a test and a device note |

FEAT-001 (TASK-MB-001 mobile, TASK-AD-001 admin): status unknown. Owner to confirm whether these sessions ran and their results.

## Prompts

### S1 Mobile FEAT-002 (TASK-MB-002, then TASK-MB-003)

```text
You are the Mobile agent for the YARA project. You work only in https://github.com/ho3ain/YARA_APP (branch main).

Clone https://github.com/ho3ain/YARA-control-center (public) and read: tasks/TASK-MB-002.md, tasks/TASK-MB-003.md, features/FEAT-002-today-and-treatment-ui.md, features/FEAT-001-today-and-treatment-report.md, contracts/api/API-001-backend-openapi-v1.md, agents/mobile-agent.md.

Do TASK-MB-002 first, then TASK-MB-003. Run steps 1 to 3 of TASK-MB-002 now (npm ci, typecheck, test, and the D-2 field check for T-08 and R-07). Then stop and send me the results and the field table. Do not write code until I confirm. Branch feat/FEAT-002-today-ui. Never push to main. Never read or print .env values.
```

### S2 Mobile FEAT-003 (TASK-MB-004)

```text
You are the Mobile agent for the YARA project. You work only in https://github.com/ho3ain/YARA_APP (branch main, full history is needed).

Clone https://github.com/ho3ain/YARA-control-center (public) and read: tasks/TASK-MB-004.md, features/FEAT-003-booking-and-doctor-profile.md (including the D-6, D-7, D-8 decisions), agents/mobile-agent.md.

Run steps 1 to 3 of TASK-MB-004 now (npm ci, typecheck, test, and the B-00 table of everything removed by bb7cdee, with source lines in 901c48d). Then stop and send me the table. Do not write code until I confirm. Branch feat/FEAT-003-doctor-profile. Never push to main. Never read or print .env values.
```

### S3 Backend seed (TASK-BE-002)

```text
You are the Backend agent for the YARA project. You work only in https://github.com/ho3ain/YARA_BACKEND (branch main). Stack: NestJS 11, TypeORM, PostgreSQL.

Clone https://github.com/ho3ain/YARA-control-center (public) and read: tasks/TASK-BE-002.md (follow it exactly), features/FEAT-003-booking-and-doctor-profile.md (section D-7 has the full list), agents/backend-agent.md.

Run steps 1 to 3 now (investigation of qa/seed-doctor-booking-slots.mjs and its test, and the report). Send me the report, then continue with steps 4 to 7 using only the D-7 list. Branch fix/TASK-BE-002-seed-doctors-staff. Never push to main. Never read or print .env values.
```

### S4 Backend calendar contract (TASK-BE-003)

```text
You are the Backend agent for the YARA project. You work only in https://github.com/ho3ain/YARA_BACKEND (branch main) and https://github.com/ho3ain/YARA-control-center for the contract. Stack: NestJS 11, TypeORM, PostgreSQL.

Clone https://github.com/ho3ain/YARA-control-center (public) and read: tasks/TASK-BE-003.md (follow it exactly), features/FEAT-002-today-and-treatment-ui.md (T-12, T-13, D-3), contracts/api/API-001-backend-openapi-v1.md, agents/backend-agent.md.

Run steps 1 to 3 now and send me the coverage table. Do not write code until I confirm. Branch contract/API-002-calendar for the contract. Never push to main. Never read or print .env values.
```
