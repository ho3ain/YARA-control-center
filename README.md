# YARA Control Center

> The central coordination workspace for the YARA product family. This repository is **documentation-only**: plans, contracts, agent protocols, and templates. It contains no application source code.

**Status:** Active
**Repository:** `ho3ain/YARA-control-center` (private, default branch `main`)
**Last verified:** 2027-01-01
**Change policy:** All changes via pull request. No direct pushes to `main`.

---

## 1. What this repository is

YARA is coordinated as **three independent product repositories plus this control center**:

| Slug | Product | Stack (per project owner) | Repository location |
| --- | --- | --- | --- |
| `backend` | Backend service | NestJS | PENDING DISCOVERY |
| `mobile` | Mobile application | React Native | PENDING DISCOVERY |
| `admin` | Admin web application | React | PENDING DISCOVERY |
| `control-center` | Coordination workspace | Markdown + Git | `ho3ain/YARA-control-center` |

This repository is the **single source of truth for planning and coordination** across the three product repositories. It records *what* must be built, *who* owns it, *in what order*, and *under which contracts* — never *how the application code is implemented*.

## 2. What this repository is NOT

- **Not an application.** It has no runtime, no build, and no deployment.
- **Not a source-code mirror.** It must never contain backend, mobile, or admin source code.
- **Not a place for invented facts.** Unverified repository-specific details are marked `PENDING DISCOVERY` (see §6).
- **Not a free-form wiki.** Documents follow the ownership and review rules in `project/overview.md`.

## 3. Non-negotiable rules

1. **Docs only.** No application source code, no generated artifacts, no credentials.
2. **No invented facts.** Anything not verified from an accessible source is `PENDING DISCOVERY`.
3. **No invented contracts or schemas.** API contracts and database schemas are written only from verified sources.
4. **No direct pushes to `main`.** Every change is a pull request.
5. **One PR, one purpose.** A PR is either coordination/documentation or product code — never both.
6. **Contract-first.** No cross-repository feature starts before its contract is agreed.

## 4. Documentation map

```
README.md                      You are here: entry point and rules summary
project/
  overview.md                  Scope, principles, operating rules, ownership
  architecture.md              Coordination + boundary architecture
  dependencies.md              Dependency types, graph, and rules
  roadmap.md                   Phased plan and sequencing rules
repositories/
  backend.md                   Backend (NestJS) repository profile
  mobile.md                    Mobile (React Native) repository profile
  admin.md                     Admin (React) repository profile
contracts/
  README.md                    Contract-first policy and contract lifecycle
agents/
  orchestrator.md              Lead orchestrator role and protocols
  backend-agent.md             Backend agent role
  mobile-agent.md              Mobile agent role
  admin-agent.md               Admin agent role
  qa-agent.md                  QA / integration agent role
templates/
  task-template.md             Single-task document template
  feature-template.md          Cross-repository feature template
```

## 5. Quick start for agents

1. Read `project/overview.md` and your role file in `agents/`.
2. Read `project/roadmap.md` and claim a `READY` task that matches your role.
3. Work on the branch named in the task; update the task status as you go.
4. Open a pull request that references the task/feature/contract IDs.
5. Hand off through the task file — not through private messages.

## 6. Discovery status

Verified facts are stated plainly. Unknown repository-specific facts carry the marker **`PENDING DISCOVERY`** and are tracked in the discovery backlog in `project/overview.md §8`.

As of 2027-01-01, the product repository URLs are known (provided by the project owner):

- Backend: `https://github.com/ho3ain/YARA_BACKEND`
- Admin panel: `https://github.com/ho3ain/YARA_PANEL`
- Mobile app: `https://github.com/ho3ain/YARA_APP`

The GitHub connection in this session could not read them while they were private (`403`). The owner then made all three public for read-only discovery. Discovery Phase 1 (metadata, layout, manifests, CI, and the backend OpenAPI file count) was completed on 2027-01-01 from the public repositories. The product repositories were **not modified**.

Discovery findings are recorded in `repositories/backend.md`, `repositories/mobile.md`, and `repositories/admin.md`.

**Where work is tracked:** `features/` (FEAT-NNN), `tasks/` (one file per repository task, TASK-<REPO>-NNN), and `contracts/api/` (API-NNN contracts).

**To start a new agent session:** open the role file in `agents/` (`orchestrator.md`, `backend-agent.md`, `mobile-agent.md`, `admin-agent.md`, or `qa-agent.md`) and copy the "Master prompt" section at its end into the new session. Items that still need reading (endpoint-level comparison, auth flows, entities, migrations, and test/CI details) remain `PENDING DISCOVERY`.

**Action items for the owner:**
- Decide whether the three repositories should go back to private.
- The admin repository tracks a `.env` file in Git. Check for real secrets and rotate them if needed.

## 7. How to contribute

See `agents/orchestrator.md` for the pull-request workflow and `templates/` for document templates.
