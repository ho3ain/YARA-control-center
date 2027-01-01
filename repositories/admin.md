# Admin Repository Profile

> Profile of the `admin` product repository. Only the stack is verified; everything else is `PENDING DISCOVERY` until read from the actual repository.

## 1. Summary

| Field | Value | Status |
| --- | --- | --- |
| Slug | `admin` | Verified |
| Product | Admin web application | Verified |
| Stack | React | Verified (project owner) |
| Role | Web client application consuming the backend API | Expected — PENDING DISCOVERY |
| Agent | `agents/admin-agent.md` | Verified |
| Repository URL / owner | `https://github.com/ho3ain/YARA_PANEL` (owner-provided) | Read access denied — access required (D3) |
| Default branch | — | PENDING DISCOVERY (D4) |
| Package manager | — | PENDING DISCOVERY (D5) |
| Build tool / runtime | — | PENDING DISCOVERY (D5) |
| Networking / API client | — | PENDING DISCOVERY (D6) |
| Auth handling | — | PENDING DISCOVERY (D8) |
| Test framework | — | PENDING DISCOVERY (D9) |
| CI / hosting | — | PENDING DISCOVERY (D9) |

## 2. Interfaces

- **Provides:** PENDING DISCOVERY.
- **Consumes:** the backend API — endpoints PENDING DISCOVERY.

## 3. Ownership and rules

- Content owner: admin agent.
- Must review: orchestrator, QA agent.
- All work follows `agents/admin-agent.md`.
- Branches: `feat/FEAT-NNN-<slug>`, `fix/TASK-AD-NNN-<slug>`.
- No direct pushes to the default branch (PENDING DISCOVERY).

## 4. Discovery checklist

- [ ] Repository URL and access confirmed (D3)
- [ ] Default branch confirmed (D4)
- [ ] Toolchain and versions confirmed (D5)
- [ ] API client and consumed endpoints read (D6)
- [ ] Auth handling read (D8)
- [ ] Test framework, CI, and hosting read (D9)

Last updated: 2027-01-01
