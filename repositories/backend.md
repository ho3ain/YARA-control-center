# Backend Repository Profile

> Profile of the `backend` product repository. Only the stack is verified; everything else is `PENDING DISCOVERY` until read from the actual repository.

## 1. Summary

| Field | Value | Status |
| --- | --- | --- |
| Slug | `backend` | Verified |
| Product | Backend service | Verified |
| Stack | NestJS | Verified (project owner) |
| Role | Server-side API / business logic | Expected — PENDING DISCOVERY |
| Agent | `agents/backend-agent.md` | Verified |
| Repository URL / owner | `https://github.com/ho3ain/YARA_BACKEND` (owner-provided) | Read access denied — access required (D1) |
| Default branch | — | PENDING DISCOVERY (D4) |
| Package manager | — | PENDING DISCOVERY (D5) |
| Runtime / Node version | — | PENDING DISCOVERY (D5) |
| API style (REST / GraphQL / gRPC / …) | — | PENDING DISCOVERY (D6) |
| Endpoints | — | PENDING DISCOVERY (D6) |
| Data storage / ORM | — | PENDING DISCOVERY (D7) |
| Auth model | — | PENDING DISCOVERY (D8) |
| Test framework | — | PENDING DISCOVERY (D9) |
| CI | — | PENDING DISCOVERY (D9) |

## 2. Interfaces

- **Provides:** the API consumed by `admin` and `mobile` — endpoints PENDING DISCOVERY.
- **Consumes:** PENDING DISCOVERY.

## 3. Ownership and rules

- Content owner: backend agent.
- Must review: orchestrator, QA agent.
- All work follows `agents/backend-agent.md`.
- Branches: `feat/FEAT-NNN-<slug>`, `fix/TASK-BE-NNN-<slug>`, `contract/API-NNN-<slug>`.
- No direct pushes to the default branch (PENDING DISCOVERY).

## 4. Discovery checklist

- [ ] Repository URL and access confirmed (D1)
- [ ] Default branch confirmed (D4)
- [ ] Toolchain and versions confirmed (D5)
- [ ] API surface read and summarized (D6)
- [ ] Data storage and schema read (D7)
- [ ] Auth model read (D8)
- [ ] Test framework and CI read (D9)

Last updated: 2027-01-01
