# TASK-BE-001: Confirm and document the FEAT-001 backend contract

| Field | Value |
| --- | --- |
| Task ID | `TASK-BE-001` |
| Feature | `FEAT-001` |
| Repository | `YARA_BACKEND` |
| Owner | Backend agent |
| Status | `READY` |
| Contracts | `API-001` (section 4: 10 endpoints) |
| Depends on | none (step 1 unblocks `TASK-MB-001`) |
| Branch | `contract/API-001-feat-001-confirm` (step 1 and step 2 in one PR), or `fix/TASK-BE-001-<slug>` for code fixes |

## 1. Goal

Confirm that the response shapes of the 10 FEAT-001 endpoints match what the mobile client reads, document the two breaking changes in the changelog, and fix any spec error that this check finds.

## 2. Scope

In scope:
- The 10 endpoints in `API-001` section 4:
  - `reminder-core/controllers/reminder.controller.ts`: `GET today`, `GET history`, `GET streak`, `GET performance`, `POST occurrences/:id/complete`, `POST occurrences/:id/skip`, `POST occurrences/:id/undo`, `PATCH occurrences/:id`, `POST /reminders`
  - `progress/controllers/progress.controller.ts`: `GET persons`
- `openapi/openapi-v1.yaml`: schemas for these endpoints
- `openapi/CHANGELOG.md`: entries for the changes below

Out of scope:
- New endpoints or new fields that FEAT-001 does not need
- Unrelated modules, and the 133 lint warnings (record only)
- Baseline refresh (owner decision, `API-001` section 5)

## 3. Steps

**Step 1: shape report (blocks `TASK-MB-001`)**
1. For each of the 10 endpoints, read the controller, the service, and the DTOs it returns.
2. Write the response fields and types into the PR description, as a table: endpoint, field, type, nullable, source (file : line).
3. Mention any field that the mobile client types as a convention and the backend does not return. The mobile client types live in `src/lib/api/endpoints/reminder.ts` and `progress.ts` of `YARA_APP`.
4. Post the report in the handoff log of `features/FEAT-001-today-and-treatment-report.md` (via the orchestrator's PR to the control center).

**Step 2: contract fixes**
1. If the spec is wrong for any of the 10 endpoints, fix `openapi/openapi-v1.yaml` first, then the code if needed.
2. Add an entry to `openapi/CHANGELOG.md` for every contract change.
3. Run and keep passing: `npm run openapi:lint`, `npm run openapi:validate-paths`.
4. Do **not** change the baseline file. The owner decides that separately.

**Step 3: breaking-change record**
1. Document the two known breaking changes in `openapi/CHANGELOG.md` as they are: `/auth/dev-login` removed, and `RegisterInstallDto.secret` no longer required. Do not reverse them without an owner decision.
2. Report the result to the orchestrator.

## 4. Acceptance criteria

- AC-5 of `FEAT-001` is met: every field the mobile client reads is confirmed or the contract is fixed first.
- `openapi:lint` has 0 errors and `openapi:validate-paths` reports 0 undocumented paths.
- Every contract change has a changelog entry.
- The PR references `TASK-BE-001` and `API-001`.

## 5. Rules

- Change the contract before the code.
- Do not invent fields. If the backend doesn't return it, the contract doesn't include it.
- Never read, print, or commit `.env` values. Use variable names from `.env.example` only.
- Never push to `main`. Open a PR.

## 6. Session prompt

```text
You are the Backend agent for the YARA project. You work only in https://github.com/ho3ain/YARA_BACKEND (branch main). Stack: NestJS 11, TypeORM with PostgreSQL, Redis, Jest.

Coordination rules: https://github.com/ho3ain/YARA-control-center (branch main). Read these first:
- repositories/backend.md
- agents/backend-agent.md (section 8 is your master prompt; this prompt is your task)
- contracts/api/API-001-backend-openapi-v1.md
- features/FEAT-001-today-and-treatment-report.md
- tasks/TASK-BE-001.md (your task; follow it exactly)

Rules: change only YARA_BACKEND. Branch: contract/API-001-feat-001-confirm. Never push to main. Open a PR that references TASK-BE-001 and API-001. Never read or print .env values.

Do step 1 first and report the shape table. Do not start step 2 until the orchestrator confirms step 1. Then follow the steps in tasks/TASK-BE-001.md and write your handoff note in the FEAT-001 handoff log via the control center.
```

## 7. Handoff log

| Date | Session | Step | Result | Next action | Blockers |
| --- | --- | --- | --- | --- | --- |
| 2027-01-01 | Orchestrator | — | Task created | Backend session starts step 1 | — |

## 8. Step 1 result and decisions (2027-01-01)

- Step 1 shape table: delivered by the backend session. Gap: all 10 endpoints have an empty `200` in the spec.
- Decisions Q1–Q6: `contracts/api/API-001-backend-openapi-v1.md` section 8.
- **Step 2 may start now.** Scope: the 10 endpoints in `API-001` section 4. Add response schemas with Swagger decorators and `npm run openapi:generate`. Document internal fields as non-contractual. No runtime behaviour change. Add a changelog entry. Keep `openapi:lint` and `openapi:validate-paths` passing.
- Do **not** refresh the baseline file.
- Read the control center by cloning `https://github.com/ho3ain/YARA-control-center` (now public). Do not use raw file URLs.
