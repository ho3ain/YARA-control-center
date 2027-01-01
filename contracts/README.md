# Contracts

> The contract-first policy and contract lifecycle for YARA. This file defines **how** contracts are made. It deliberately contains **no API specifications** — those are written only from verified sources.

## 1. Purpose

A contract is the agreed, versioned interface between a producer (normally `backend`) and its consumers (`admin`, `mobile`). Contracts are the only sanctioned way that repositories depend on each other at runtime.

## 2. Contract-first policy

1. **No implementation before approval.** A contract PR must be approved before the corresponding implementation PR merges.
2. **No invented specifications.** Every endpoint, field, enum, and error must come from a verified source (the actual code or an explicit owner decision). Unknowns are marked `PENDING DISCOVERY`.
3. **No database schema leakage.** Contracts describe the API, not the storage model.
4. **Consumers review.** Every consumer agent must review a contract that affects it.
5. **Breaking changes are explicit.** They require a new major version and a migration note.

## 3. Lifecycle

| Status | Meaning | Exit criterion |
| --- | --- | --- |
| `DRAFT` | Being written from discovery | Content complete and sourced |
| `REVIEW` | Under review | All required reviewers approve |
| `APPROVED` | Agreed and versioned | Orchestrator merges the contract PR |
| `IMPLEMENTED` | Producer ships it | Implementation PR merged |
| `DEPRECATED` | Replaced by a newer version | Consumers migrated |

## 4. File layout

```
contracts/
  README.md                 This file
  api/
    API-NNN-<slug>.md       One contract per API area
  decisions/
    ADR-NNN-<slug>.md       Cross-repository decisions (created on demand)
```

## 5. Required sections in every contract

1. **Header** — ID, status, version, owner, consumers, last updated.
2. **Overview** — what the API area does, in one paragraph.
3. **Source of truth** — where the content was verified (repository/file/commit). No source, no contract.
4. **Endpoints / operations** — PENDING DISCOVERY until read from source.
5. **Requests / responses** — PENDING DISCOVERY until read from source.
6. **Errors** — PENDING DISCOVERY until read from source.
7. **Versioning & compatibility** — version, deprecation policy, migration notes.
8. **Change log** — dated entries.

## 6. Review matrix

| Contract change | Backend agent | Admin agent | Mobile agent | QA agent | Orchestrator |
| --- | --- | --- | --- | --- | --- |
| New contract | Owns | Reviews if consumer | Reviews if consumer | Reviews | Approves |
| Breaking change | Owns | Reviews | Reviews | Reviews | Approves + migration |
| Deprecation | Owns | Acknowledges | Acknowledges | Reviews | Approves |

## 7. Compatibility rules

- Additive changes (new optional fields, new endpoints) are minor versions.
- Removing or renaming anything is a major version.
- Clients pin a contract version; upgrades are separate tasks.
- Deprecated operations keep working for at least one client upgrade cycle.

## 8. Contract register

| ID | Title | Status | Version | Consumers | Scope | Last updated |
| --- | --- | --- | --- | --- | --- | --- |
| `API-001` | Backend OpenAPI V1 (`YARA_BACKEND` → `openapi/openapi-v1.yaml`) | `APPROVED` for FEAT-001 scope (10 endpoints, section 4 of the file) | V1.7.0 | Mobile, Admin | Full spec published; consumer review only for FEAT-001 scope | 2027-01-01 |

| `API-002` | Calendar month read (new `GET /calendar/month`) and inventory/booking scope (documents existing `GET /medication/my/inventory/{patientMedicationId}` and `GET /booking/mine`) | `DRAFT` | V1.8.0 (additive over API-001 V1.7.0) | Mobile | FEAT-002 T-12/T-13 header calendar sheet (D-3); inventory GET documented as API-001 §4 gap (D-2/R-07) | 2027-01-01 |

Details, verification results, and known issues: `contracts/api/API-001-backend-openapi-v1.md`, `contracts/api/API-002-calendar.md`.

Verification on 2027-01-01 (backend scripts on a read-only clone at `b37590f`): lint passed (0 errors, 133 warnings); code and spec paths match (920/920, 0 undocumented, 0 method mismatches); 2 breaking changes vs the stale V1.0.0 baseline are not yet in the changelog.

## 9. Explicit prohibitions

- Do not create example endpoints, JSON payloads, or schemas that are not backed by a verified source.
- Do not copy contracts from other projects.
- Do not treat this README as an API specification.

Last updated: 2027-01-01
