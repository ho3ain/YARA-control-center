# FEAT-003: Doctor profile restore and appointment booking (YARA_APP + YARA_BACKEND)

| Field | Value |
| --- | --- |
| Status | `READY` for B-00 and B-02 (investigation and seed). B-01 and B-03 wait for `D-6`. |
| Owner | Orchestrator |
| Repositories | `YARA_APP` (profile, booking UI), `YARA_BACKEND` (seed data) |
| Tasks | `TASK-MB-004` (profile and booking), `TASK-BE-002` (seed) |
| Created | 2027-01-01 |

## Facts verified on 2027-01-01

- Commit `bb7cdee` ("remove invented content", 2026-12-31) removed from `ProfessionalProfileView.tsx` and `PublicProfessionalScreen.tsx`: the four-quadrant **services** section, the **booking** actions (`onBookAppointment`, "نوبت ویزیت حضوری", "داروساز..."), and the **floating CTA**. The deletion is about 3,400 lines.
- The same content exists in the parent commit `901c48d`. It can be restored from there. The file was not deleted for a technical reason. The commit removed content the author considered invented, so a blind restore would bring back invented content.
- The backend has a manual-test seed `qa/seed-doctor-booking-slots.mjs` (npm script `seed:doctor-booking-slots`). It creates **one** approved doctor with slots. It is local and staging only and must never run in production.

## B. Items

| ID | Requirement | Acceptance | Status |
| --- | --- | --- | --- |
| B-00 | Investigate: list every element removed by `bb7cdee` from the doctor profile, with file and line, and mark each as "restore" or "invented" by comparing it with the API data. | A table in the PR: element, source line in `901c48d`, does the API return the data (yes/no), recommendation. | OK-TO-START |
| B-01 | Restore the doctor profile to its earlier state: services section, booking actions, and floating CTA. Remove only the items the owner marks as invented (`D-6`). | Every restored element uses real data only. Booking actions open the booking flow. The CTA is the floating bar of the pre-`bb7cdee` design. | DECISION (`D-6`) |
| B-02 | Seed database: one approved doctor is not enough. Create a seed covering **all doctors and care staff** used in YARA, so that booking can be tested for each of them. Extend the existing seed, keep it idempotent, and keep the same test password convention. | Seed creates every listed doctor and staff member with approved status, services, and future slots. Running the seed twice gives the same result. A test file covers the seed. | OK-TO-START (list of people, see `D-7`) |
| B-03 | Booking flow works end to end against the seed: search or open a doctor, choose a service, choose a date and time, confirm, and see the booking. Cancel and reschedule behave as the backend allows. | Each step uses real endpoints from the contract. No fake slots. Errors show a real message. | DECISION (`D-8`, flow details) |

## C. Decisions the owner must make

- **D-6** For each element in the `bb7cdee` list (from B-00): keep removed, or restore. The owner answers after the B-00 table is published.
- **D-7** List of doctors and care staff for the seed: names, roles (doctor, pharmacist, nurse, and so on), services each offers, and clinic or location if any. Without this, the seed uses placeholder names, which the owner has already rejected.
- **D-8** Booking flow details: which services are bookable, whether payment is part of the flow, and what happens on cancel and reschedule.
