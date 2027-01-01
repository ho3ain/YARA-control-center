# Dependencies

> Defines dependency types, the dependency graph, and the rules that keep dependencies explicit and acyclic. Product-internal dependencies are **PENDING DISCOVERY**.

## 1. Dependency types

| Type | Meaning | Recorded in |
| --- | --- | --- |
| Runtime | One product needs another at runtime | `repositories/*.md` |
| Contract | A consumer depends on a producer's API contract | `contracts/` |
| Coordination | A task/feature depends on another task/feature | `templates/`, task files |
| Tooling | Shared CI, packages, environments | PENDING DISCOVERY |

## 2. Repository dependency graph

```mermaid
flowchart TB
  CC[control-center<br/>docs] -. plans .-> BE[backend]
  CC -. plans .-> MB[mobile]
  CC -. plans .-> AD[admin]
  AD -->|consumes API| BE
  MB -->|consumes API| BE
```

- The control center has **no runtime dependency** on any product repository.
- The clients (`admin`, `mobile`) depend on `backend` at runtime through a versioned contract.
- No circular dependencies are allowed.

## 3. Coordination dependency rules

- Dependencies form a DAG; cycles are forbidden.
- A dependency is always expressed as an ID, never as prose.
- Cross-repository dependencies are always mediated by a contract.
- A blocked task's `Blocked by` list is validated by the orchestrator.
- Finishing a task requires its `Blocks` list to be updated.

## 4. Dependency register

| Dependency | From | To | Type | Contract | Status |
| --- | --- | --- | --- | --- | --- |
| D-R1 | `admin` | `backend` | Runtime | PENDING DISCOVERY | PENDING DISCOVERY |
| D-R2 | `mobile` | `backend` | Runtime | PENDING DISCOVERY | PENDING DISCOVERY |

No real dependencies are registered until the repositories are discovered and their APIs are read.

## 5. Versioning

- Contracts are versioned independently of the backend release.
- Clients pin a contract version; upgrading is an explicit task.
- Breaking changes bump the major contract version and require a migration note.

## 6. Tooling dependencies

Shared CI, registries, environments, and package ecosystems are `PENDING DISCOVERY` (D5, D9, D10).

Last updated: 2027-01-01
