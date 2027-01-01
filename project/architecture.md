# Architecture

> This file describes (a) the **coordination architecture** of the control center and (b) the **boundary architecture** between the product repositories. Application-internal architecture is **PENDING DISCOVERY** — it lives in the product repositories and must not be invented here.

## 1. Scope

- **In scope:** how the three repositories relate, where contracts live, and how work and information flow during development.
- **Out of scope:** module structure, internal APIs, database schema, and deployment internals of any product repository.

## 2. Coordination architecture (hub and spoke)

The control center is the hub; each product repository is a spoke. All planning and contract artifacts flow through the hub; product code never flows through it.

```mermaid
flowchart TB
  O[Orchestrator<br/>control-center]
  BE[Backend agent<br/>backend repo]
  MB[Mobile agent<br/>mobile repo]
  AD[Admin agent<br/>admin repo]
  QA[QA agent<br/>integration]
  O --- BE
  O --- MB
  O --- AD
  O --- QA
  BE -. contracts .- AD
  BE -. contracts .- MB
  QA -. verifies .- BE
  QA -. verifies .- MB
  QA -. verifies .- AD
```

Rules:

- The orchestrator is the only node that connects to every other node.
- Product agents exchange requirements only through contracts routed by the orchestrator.
- QA verifies the integrated result, not individual repositories.

## 3. Boundary architecture

The only *expected* runtime relationship is that the client applications consume the backend API:

```mermaid
flowchart LR
  AD[Admin<br/>React] -->|HTTP API<br/>PENDING DISCOVERY| BE[Backend<br/>NestJS]
  MB[Mobile<br/>React Native] -->|HTTP API<br/>PENDING DISCOVERY| BE
  BE --> DS[(Data storage<br/>PENDING DISCOVERY)]
```

> The client/server split above is inferred from the stated stacks and is **not verified**. Confirm or correct it during discovery (D6, D7, D10). Do not treat it as an approved design.

Boundary principles:

- The **API contract is the stable boundary**; clients must not depend on backend internals.
- Contracts are versioned; clients pin a version.
- No client-to-client calls; admin and mobile never call each other.
- No shared database between repositories.

## 4. Coordination data flow

1. The orchestrator authors a `FEAT` and its contracts.
2. Contract PRs are reviewed and approved.
3. Repo agents implement against the approved contract on `feat/...` branches.
4. Repo PRs are reviewed and merged independently.
5. QA runs cross-repository integration in the agreed environment.
6. The orchestrator marks the feature `DONE` only after the integration gate passes.

## 5. Architecture decision records

Decisions that affect more than one repository are recorded as `ADR-NNN` under `contracts/decisions/` (directory created on first decision). Each ADR states context, decision, consequences, and the repositories affected.

## 6. Non-goals

- Defining application internals.
- Choosing product tooling before discovery.
- Creating speculative contracts.

Last updated: 2027-01-01
