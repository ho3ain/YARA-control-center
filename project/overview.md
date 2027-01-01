# Project Overview

> Scope, principles, and operating rules for the YARA coordination workspace.
> Detailed protocols live in the files referenced from §5.

## 1. Mission

Provide one authoritative place where the YARA product family is planned, contracted, sequenced, and reviewed, so that three independent repositories can be developed in parallel without drift, duplicated effort, or broken integrations.

## 2. System context

- **backend** — NestJS service. Expected to expose the API consumed by the client applications. *(Topology to be confirmed — PENDING DISCOVERY.)*
- **mobile** — React Native application. Expected to consume the backend API. *(PENDING DISCOVERY.)*
- **admin** — React web application. Expected to consume the backend API. *(PENDING DISCOVERY.)*
- **control-center** — this repository. No runtime; coordinates the other three.

Only the stacks are verified (stated by the project owner). Every other architectural detail is `PENDING DISCOVERY` until read from the actual repository.

## 3. Guiding principles

1. **Coordination is code.** Plans, contracts, and decisions live in Git and change through review.
2. **Contract-first.** A cross-repository feature does not start until its contract is agreed.
3. **Independence.** Each product repository builds, tests, versions, and releases on its own.
4. **Evidence over assumption.** Unverified facts are marked `PENDING DISCOVERY`, never guessed.
5. **Small, reviewable units.** Work is split so that each PR is understandable and reversible.
6. **Explicit ownership.** Every document and repository has exactly one content owner.

## 4. Roles

| Role | Scope | Role file |
| --- | --- | --- |
| Orchestrator | Whole product family; planning, sequencing, cross-repo coordination | `agents/orchestrator.md` |
| Backend agent | `backend` repository | `agents/backend-agent.md` |
| Mobile agent | `mobile` repository | `agents/mobile-agent.md` |
| Admin agent | `admin` repository | `agents/admin-agent.md` |
| QA agent | Quality, testing, cross-repository integration | `agents/qa-agent.md` |

## 5. Operating rules (strict)

### 5.1 Cross-repository task planning

- Every cross-repository initiative is a **feature** (`FEAT-NNN`) with one orchestrator-owned feature file.
- A feature lists every affected repository; each affected repository receives at least one **task** (`TASK-<REPO>-NNN`).
- Only the orchestrator may create or assign cross-repository tasks.
- A task may not start until its feature is `READY` and every contract it depends on is `APPROVED`.
- Plan changes are made by editing the feature/task file and opening a PR — never by verbal agreement.
- The roadmap is re-sequenced only by the orchestrator, and the reason is recorded in the feature file.

### 5.2 API contract coordination

- Contracts live in `contracts/` and are owned by the **backend agent** (API producer) and reviewed by every consuming agent.
- **Contract-first:** a contract PR must be approved before the corresponding implementation PR merges. A feature may not be marked `DONE` while a contract it uses is still `DRAFT`.
- Contracts must cite a verified source. No endpoint, field, or schema may be invented; unknowns are marked `PENDING DISCOVERY` inside the contract.
- Every breaking change requires a new contract version plus a migration note.
- Implementation PRs must reference the contract ID in the title or body.

### 5.3 Task dependencies

- Every task declares `Depends on` and `Blocks` using task/feature/contract IDs.
- Dependencies form a **DAG**. Cycles are forbidden; the orchestrator validates the graph before marking a feature `READY`.
- A task in `BLOCKED` may not move to `IN_PROGRESS` until all of its dependencies are `DONE`.
- Cross-repository dependencies are always expressed through a contract, never through direct branch coupling.

### 5.4 File ownership

- Ownership is per path and recorded in §6. Only the owner may edit a file; everyone else requests changes by PR or by commenting on the owning PR.
- Ownership changes require the orchestrator and a PR that updates §6.
- Agents may read all files; writing outside one's ownership is a process violation.

### 5.5 Independent repository branches

- Each repository has its own branches. **Branches are never shared, copied, or pushed across repositories.**
- Control-center branches: `arena/<session-slug>` for Arena coordination sessions, `docs/<slug>` for general documentation work.
- Product branches: `feat/FEAT-NNN-<slug>`, `fix/TASK-<REPO>-NNN-<slug>`, `contract/API-NNN-<slug>`, `chore/<slug>`.
- Branch names carry the work-item ID so corresponding branches are recognizable across repositories.
- The default branch of each product repository is `PENDING DISCOVERY` and must be confirmed before the first PR.

### 5.6 Pull request workflow

- **No direct pushes to `main`** (control center) or to a product repository's default branch.
- Every PR references its work-item IDs and links the task/feature file.
- Documentation PRs to the control center require at least one reviewer and must not touch product source (there is none).
- Product PRs require the owning agent's approval plus CI; changes affecting a contract additionally require QA review.
- Squash/merge strategy per repository: `PENDING DISCOVERY`.
- A PR that breaks a contract, a dependency, or the build must be fixed before merge.

### 5.7 Testing and integration

- Every product PR includes automated tests appropriate to the change. Test frameworks are `PENDING DISCOVERY`.
- Every contract change includes contract/consumer tests once the API tooling is known (`PENDING DISCOVERY`).
- The QA agent owns the cross-repository integration plan and the definition of the integration environment (`PENDING DISCOVERY`).
- **Integration gate:** no feature is released until the cross-repository integration checks defined by QA pass.

### 5.8 Agent communication

- All coordination communication happens **in this repository** — in task/feature files, PR comments, and decision records. No private or undocumented channels.
- Agents update their task status in the task file before ending a session.
- Cross-repository requests go through the orchestrator; agents do not assign work to each other.
- Handoffs are written, not spoken: a handoff note states what changed, what is next, and what is blocked.
- Disagreements are escalated to the orchestrator, whose decision is recorded in the feature file.

## 6. File ownership matrix

| Path | Content owner | Must review | Notes |
| --- | --- | --- | --- |
| `README.md` | Orchestrator | All agents | Entry point |
| `project/overview.md` | Orchestrator | All agents | Scope + rules |
| `project/architecture.md` | Orchestrator | All agents | Architecture |
| `project/dependencies.md` | Orchestrator | All agents | Dependencies |
| `project/roadmap.md` | Orchestrator | All agents | Plan |
| `repositories/backend.md` | Backend agent | Orchestrator | Backend profile |
| `repositories/mobile.md` | Mobile agent | Orchestrator | Mobile profile |
| `repositories/admin.md` | Admin agent | Orchestrator | Admin profile |
| `contracts/**` | Backend agent | Admin agent, Mobile agent, QA agent | API contracts |
| `agents/orchestrator.md` | Orchestrator | — | Orchestrator protocol |
| `agents/backend-agent.md` | Backend agent | Orchestrator | Role definition |
| `agents/mobile-agent.md` | Mobile agent | Orchestrator | Role definition |
| `agents/admin-agent.md` | Admin agent | Orchestrator | Role definition |
| `agents/qa-agent.md` | QA agent | Orchestrator | Role definition |
| `templates/**` | Orchestrator | All agents | Document templates |
| Product source (other repos) | Respective repo agent | QA agent | Not in this repository |

## 7. Definitions

| Term | Meaning |
| --- | --- |
| Feature (`FEAT-NNN`) | A cross-repository outcome, planned by the orchestrator |
| Task (`TASK-<REPO>-NNN`) | A unit of work owned by one repository |
| Contract (`API-NNN`) | An agreed, versioned interface between producer and consumers |
| Decision (`ADR-NNN`) | A recorded architectural decision |
| `PENDING DISCOVERY` | A fact not yet verified from an accessible source |
| DAG | Directed acyclic graph (dependency graph) |

## 8. Discovery backlog

| # | Unknown | Status (as of 2027-01-01) | Needed by | Blocked items |
| --- | --- | --- | --- | --- |
| D1 | Backend: read access and top-level discovery (`ho3ain/YARA_BACKEND`) | Done 2027-01-01 (Phase 1). Module and schema depth continues under D6–D8. | Orchestrator / backend agent | Phase 2 |
| D2 | Mobile: read access and top-level discovery (`ho3ain/YARA_APP`) | Done 2027-01-01 (Phase 1). Endpoint depth continues under D6. | Orchestrator / mobile agent | Phase 2 |
| D3 | Admin: read access and top-level discovery (`ho3ain/YARA_PANEL`) | Done 2027-01-01 (Phase 1). Security item: tracked `.env` file. Owner decision: keep as is during development. | Orchestrator / admin agent | Phase 2 |
| D4 | Default branch of each repository | Done 2027-01-01: `main` for all three. Branch protection rules: PENDING DISCOVERY (owner can confirm). | All agents | Branch protection, PRs |
| D5 | Package manager / runtime versions | Partial. Framework versions recorded in profiles. Backend and mobile declare no Node engine. Admin requires Node `^20.19.0` or `>=22.12.0`. Runtime used in CI: PENDING DISCOVERY. | Backend, mobile, admin agents | Repo profiles, CI |
| D6 | API style and endpoints | Partial, verified. Backend spec `openapi-v1.yaml`: 920 paths, and the backend scripts show code and spec match (920/920, 0 undocumented). Mobile: 76 literal calls match a spec path (static scan). Admin: most path literals match (static scan, some are UI routes). Response shapes: PENDING DISCOVERY (FEAT-001). See `contracts/api/API-001-backend-openapi-v1.md`. | Backend agent, clients | First contract |
| D7 | Data storage / schema | Partial. PostgreSQL via TypeORM. 130 entity files, 127 migration files. `synchronize` is `false` at DataSource level. Table and column details: not recorded. | Backend agent | Contracts, QA |
| D8 | Authentication / authorization model | Partial. Backend JWT access (15 min) and refresh (30 days). Panel login `/auth/panel/login`; panel stores tokens in `localStorage`. Mobile uses `expo-secure-store` (19 files). Role and permission model: PENDING DISCOVERY. | All agents | Contracts, QA |
| D9 | Test frameworks and CI setup | Partial. Backend: Jest, CI = `contract-lint.yml` only (tests not in CI). Mobile: Jest, no CI workflow. Admin: Jest and Playwright, CI = `ci.yml`. Test execution outside CI: PENDING DISCOVERY. | All agents, QA | PR gates |
| D10 | Integration / staging environment | Not started. PENDING DISCOVERY. | QA agent | Integration gate |
| D11 | Release / versioning process | Not started. PENDING DISCOVERY. | Orchestrator | Roadmap |

## 9. Document conventions

- Markdown, UTF-8, LF line endings.
- Mark unverified facts with `PENDING DISCOVERY` and add them to §8.
- Reference work items by ID (`FEAT-001`, `TASK-BE-001`, `API-001`).
- Keep documents short; link instead of duplicating.
- Every document ends with a `Last updated` line.

Last updated: 2027-01-01
