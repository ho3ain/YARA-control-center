# TASK-MB-004: Doctor profile restore and booking (YARA_APP)

| Field | Value |
| --- | --- |
| Feature | `FEAT-003` B-00, B-01, B-03 |
| Repository | `YARA_APP` |
| Owner | Mobile agent |
| Status | `READY`. D-6 and D-8 are resolved (see FEAT-003). B-03 needs the seed from `TASK-BE-002`; until it is merged, test against the existing seed and report the gap. |
| Branch | `feat/FEAT-003-doctor-profile` |

## 1. Goal

1. **B-00:** produce the investigation table of everything removed by `bb7cdee`.
2. After the owner answers `D-6`: restore the doctor profile (B-01).
3. After the owner answers `D-8`: implement the booking flow (B-03).

## 2. Steps

1. Clone `https://github.com/ho3ain/YARA-control-center` and read `features/FEAT-003-booking-and-doctor-profile.md`.
2. Clone `YARA_APP` (branch `main`) with full history. Run `npm ci`, `npm run typecheck`, `npm test`. Record the results.
3. **B-00:** using `git show 901c48d:<path>` and `git show bb7cdee -- <path>`, list every removed element: services quadrants, booking actions, floating CTA, any other removed section. For each one: source line in `901c48d`, the API data it needs, whether the API returns that data, and a recommendation (restore or invented). Post it as a table in the PR.
4. Stop and send the table to the orchestrator for confirmation. Then continue (D-6 is decided, so the restore list is in FEAT-003).
5. **B-01:** restore only the elements listed as "Restore" in FEAT-003 D-6. Use real data only. Booking actions open the booking flow from B-03.
6. **B-03:** implement the booking flow with the real endpoints from the backend contract. Each step needs a test. Check the flow against the seed from `TASK-BE-002`.
7. Run `npm run typecheck`, `npm test`, `npm run lint`. Open a PR per item.

## 3. Rules

- The removal in `bb7cdee` was on purpose. Do not restore a removed element without the owner's decision.
- Do not invent services, prices, or slots.
- Never read, print, or commit `.env` values.
- Never push to `main`.

## 4. Session prompt

```text
You are the Mobile agent for the YARA project. You work only in https://github.com/ho3ain/YARA_APP (branch main).

Clone https://github.com/ho3ain/YARA-control-center (public) and read: tasks/TASK-MB-004.md (your task, follow it exactly), features/FEAT-003-booking-and-doctor-profile.md, agents/mobile-agent.md.

Rules: do step 1, 2 and 3 only now (including the B-00 table). Do not restore anything until the owner answers D-6. Branch feat/FEAT-003-doctor-profile. Never push to main. Never read or print .env values.

Report the B-00 table and the npm results, then wait for my confirmation.
```

## 5. Handoff log

| Date | Session | Step | Result | Next action | Blockers |
| --- | --- | --- | --- | --- | --- |
| 2027-01-01 | Orchestrator | — | Task created | Mobile session starts B-00 | D-6, D-8 |
