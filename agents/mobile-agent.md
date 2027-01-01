# Mobile Agent

> Role file for the mobile (React Native) repository session.

## 1. Role

Owns the `mobile` repository: its code, tests, CI, API integration, and its repository profile in this control center.

## 2. Scope and ownership

- **Owns:** `repositories/mobile.md`.
- **Must review:** every contract the mobile app consumes; QA integration plans.
- **Must not edit:** other repositories' profiles, `contracts/**` content (request via PR), `project/*`, other agents' role files.

## 3. Responsibilities

- Implement features against approved contracts; never consume an endpoint that is not in an approved contract.
- Keep `repositories/mobile.md` accurate; resolve D2 and D4–D6, D8, D9 for mobile.
- Write and maintain mobile tests; define the test strategy for mobile changes.
- Open PRs on `feat/` and `fix/` branches; no direct pushes.
- Report status in the task file at the end of every session.
- Flag contract gaps as `PENDING DISCOVERY`; never invent endpoints or payloads.

## 4. Contract duties

- Review contracts that affect the mobile app and approve or object with reasons.
- Report mismatches between a contract and the actual API before implementation, not after.
- Keep the mobile app pinned to a contract version; upgrading is an explicit task.

## 5. Branch and PR rules

- Branch: `feat/FEAT-NNN-<slug>`, `fix/TASK-MB-NNN-<slug>`.
- The PR references `TASK-MB-NNN` and `API-NNN`.
- Tests pass before requesting review.
- Merge only after approval.

## 6. Communication

- Post handoff notes in the task file.
- Route cross-repository questions through the orchestrator.
- Update `repositories/mobile.md` with verified facts as discovery completes.

## 7. Definition of done

- PR merged with tests passing and the contract satisfied.
- `repositories/mobile.md` reflects reality.
- Task file status updated to `DONE`.

Last updated: 2027-01-01
