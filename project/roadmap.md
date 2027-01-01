# Roadmap

> The plan of record. Contains only verified intent and process; concrete features are added only after discovery. Unknown repository facts are `PENDING DISCOVERY`.

## 1. How the roadmap works

- The roadmap is a sequence of **phases**, each with explicit entry and exit criteria.
- Features (`FEAT-NNN`) are the unit of planning; tasks (`TASK-<REPO>-NNN`) are the unit of execution.
- The orchestrator owns sequencing; changes are made by PR with a recorded reason.
- A feature may not start before its contracts are `APPROVED` and its dependencies are `DONE`.

## 2. Phases

### Phase 0 — Discovery

**Goal:** turn every `PENDING DISCOVERY` item into a verified fact.

- Locate and confirm access to the three product repositories.
- Confirm default branches, tooling, test frameworks, and CI.
- Read the actual API surface, data storage, and auth model.
- **Exit:** D1–D11 resolved; repository profiles complete.

### Phase 1 — Foundations

**Goal:** make coordination executable.

- Adopt the templates, ID scheme, and status workflow.
- Record the first ADRs.
- Define the integration environment with QA.
- **Exit:** every agent can claim and update a task.

### Phase 2 — Contract baseline

**Goal:** agree and version the first contracts.

- The backend agent drafts contracts from verified sources only.
- Consumers review; the orchestrator approves.
- **Exit:** at least the contracts required by the first feature are `APPROVED`.

### Phase 3 — Feature delivery

**Goal:** deliver features end-to-end.

- Each feature follows plan → contract → implement → integrate → release.
- **Exit:** feature `DONE` after the QA integration gate.

### Phase 4 — Hardening

**Goal:** raise quality and predictability.

- Coverage of contract tests, integration tests, and review discipline.
- **Exit:** gates enforced automatically where tooling allows (`PENDING DISCOVERY`).

## 3. Milestone entry format

| Milestone | Feature(s) | Depends on | Owner | Status |
| --- | --- | --- | --- | --- |
| M0 Discovery complete | — | — | Orchestrator | PENDING |
| M1 Coordination baseline | — | M0 | Orchestrator | PENDING |
| M2 First contract approved | — | M1 | Backend agent | PENDING |
| M3 First integrated feature | FEAT-001 (PENDING DISCOVERY) | M2 | Orchestrator | PENDING |

## 4. Sequencing rules

1. Discovery before design; design before implementation.
2. Contracts before implementation; integration before release.
3. No repository is blocked by another's branch — only by an approved contract.
4. Re-sequencing is recorded in the feature file with a reason.
5. Capacity and velocity are `PENDING DISCOVERY` until real repositories are available.

## 5. Current backlog

Empty. Concrete features are `PENDING DISCOVERY` and will be added only from verified requirements.

Last updated: 2027-01-01
