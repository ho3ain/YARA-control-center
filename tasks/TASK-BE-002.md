# TASK-BE-002: Seed database for all doctors and care staff (YARA_BACKEND)

| Field | Value |
| --- | --- |
| Feature | `FEAT-003` B-02 |
| Repository | `YARA_BACKEND` |
| Owner | Backend agent |
| Status | `READY` for the investigation. Seed data waits for `D-7`. |
| Branch | `fix/TASK-BE-002-seed-doctors-staff` |

## 1. Goal

Extend the manual-test seed so that every doctor and care staff member in YARA exists in the local/staging test database with approved status, services, and future slots. Booking can then be tested for each one.

## 2. Steps

1. Clone `https://github.com/ho3ain/YARA-control-center` and read `features/FEAT-003-booking-and-doctor-profile.md`.
2. Clone `YARA_BACKEND` (branch `main`). Read `qa/seed-doctor-booking-slots.mjs` and its test `qa/seed-doctor-booking-slots.test.mjs`. Read `docs/` for booking (`PHARMACIST_SERVICES_*` and `CONSULTATION_*` files).
3. Investigate and report: which tables the current seed writes, which trust/approval rules it follows, and which doctor and staff rows already exist in migrations or other seeds. Do not change code yet.
4. Wait for `D-7` (list of doctors and staff, roles, services, locations).
5. Extend the seed: one deterministic entry per person, the same trust workflow as the existing seed, idempotent runs, and no production use. Keep the password convention of the existing seed. Never commit real passwords for production.
6. Add or extend the test file. Run `npm run build`, and run the seed test. Run the seed twice and check that the second run changes nothing.
7. Open a PR referencing `TASK-BE-002` and `FEAT-003`.

## 3. Rules

- The seed is for local and staging only. It must refuse to run in production.
- Do not invent people. Use only the list from `D-7`.
- Never read, print, or commit `.env` values or production credentials.
- Never push to `main`.

## 4. Session prompt

```text
You are the Backend agent for the YARA project. You work only in https://github.com/ho3ain/YARA_BACKEND (branch main). Stack: NestJS 11, TypeORM, PostgreSQL.

Clone https://github.com/ho3ain/YARA-control-center (public) and read: tasks/TASK-BE-002.md (your task, follow it exactly), features/FEAT-003-booking-and-doctor-profile.md, agents/backend-agent.md.

Rules: only the investigation (steps 1–3) now. Do not write seed data until the owner sends the list (D-7). Branch fix/TASK-BE-002-seed-doctors-staff. Never push to main. Never read or print .env values.

Report the investigation result, then wait for my confirmation.
```

## 5. Handoff log

| Date | Session | Step | Result | Next action | Blockers |
| --- | --- | --- | --- | --- | --- |
| 2027-01-01 | Orchestrator | — | Task created | Backend session starts steps 1–3 | D-7 list |
