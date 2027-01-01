# Mobile Repository Profile

> Profile of the `mobile` product repository. Only the stack is verified; everything else is `PENDING DISCOVERY` until read from the actual repository.

## 1. Summary

| Field | Value | Status |
| --- | --- | --- |
| Slug | `mobile` | Verified |
| Product | Mobile application | Verified |
| Stack | React Native | Verified (project owner) |
| Role | Client application consuming the backend API | Expected — PENDING DISCOVERY |
| Agent | `agents/mobile-agent.md` | Verified |
| Repository URL / owner | `https://github.com/ho3ain/YARA_APP` (owner-provided) | Read access denied — access required (D2) |
| Default branch | — | PENDING DISCOVERY (D4) |
| Package manager | — | PENDING DISCOVERY (D5) |
| Runtime / JS engine / native targets | — | PENDING DISCOVERY (D5) |
| Networking / API client | — | PENDING DISCOVERY (D6) |
| Auth handling | — | PENDING DISCOVERY (D8) |
| Test framework | — | PENDING DISCOVERY (D9) |
| CI / distribution | — | PENDING DISCOVERY (D9) |

## 2. Interfaces

- **Provides:** PENDING DISCOVERY.
- **Consumes:** the backend API — endpoints PENDING DISCOVERY.

## 3. Ownership and rules

- Content owner: mobile agent.
- Must review: orchestrator, QA agent.
- All work follows `agents/mobile-agent.md`.
- Branches: `feat/FEAT-NNN-<slug>`, `fix/TASK-MB-NNN-<slug>`.
- No direct pushes to the default branch (PENDING DISCOVERY).

## 4. Discovery checklist

- [ ] Repository URL and access confirmed (D2)
- [ ] Default branch confirmed (D4)
- [ ] Toolchain, targets, and versions confirmed (D5)
- [ ] API client and consumed endpoints read (D6)
- [ ] Auth handling read (D8)
- [ ] Test framework, CI, and distribution read (D9)

Last updated: 2027-01-01
