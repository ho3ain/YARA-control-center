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

| ID | Title | Status | Version | Consumers | Last updated |
| --- | --- | --- | --- | --- | --- |
| CANDIDATE-001 | Backend OpenAPI spec `openapi/openapi-v1.yaml` in `YARA_BACKEND` (OpenAPI 3.0.0, 920 path entries, changelog version V1.7.0) | Not yet registered. Orchestrator must decide whether to adopt it as `API-001` and verify it against the source. | V1.7.0 (per its changelog) | admin, mobile | 2027-01-01 |

Phase 2 static evidence (approximate, not a sign-off):
- Spec: 920 path entries, 1,084 operations. Backend code scan: about 1,035 of about 1,071 routes found in the spec. About 36 routes exist only in code and about 49 only in the spec.
- Mobile: all 76 literal API calls match a spec path and method.
- Admin: about 304 of about 344 path-like literals match. Most unmatched items are UI routes.

The backend spec is **not** an `APPROVED` contract. Before approval it needs: (1) the route differences resolved by the backend agent, (2) consumer review by the mobile and admin agents, and (3) an orchestrator decision recorded as `API-001` with a `DRAFT → REVIEW → APPROVED` transition.

## 9. Explicit prohibitions

- Do not create example endpoints, JSON payloads, or schemas that are not backed by a verified source.
- Do not copy contracts from other projects.
- Do not treat this README as an API specification.

Last updated: 2027-01-01
