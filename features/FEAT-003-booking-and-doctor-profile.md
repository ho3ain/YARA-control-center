# FEAT-003: Doctor profile restore and appointment booking (YARA_APP + YARA_BACKEND)

| Field | Value |
| --- | --- |
| Status | `READY` for all items. D-6, D-7, D-8 resolved (see the orchestrator section at the end). |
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
| B-01 | Restore the doctor profile to its earlier state: services section, booking actions, and floating CTA. Remove only the items the owner marks as invented (`D-6`). | Every restored element uses real data only. Booking actions open the booking flow. The CTA is the floating bar of the pre-`bb7cdee` design. | OK-TO-START (`D-6` decided) |
| B-02 | Seed database: one approved doctor is not enough. Create a seed covering **all doctors and care staff** used in YARA, so that booking can be tested for each of them. Extend the existing seed, keep it idempotent, and keep the same test password convention. | Seed creates every listed doctor and staff member with approved status, services, and future slots. Running the seed twice gives the same result. A test file covers the seed. | OK-TO-START (list of people, see `D-7`) |
| B-03 | Booking flow works end to end against the seed: search or open a doctor, choose a service, choose a date and time, confirm, and see the booking. Cancel and reschedule behave as the backend allows. | Each step uses real endpoints from the contract. No fake slots. Errors show a real message. | OK-TO-START (`D-8` decided) |

## C. Decisions the owner must make

- **D-6** For each element in the `bb7cdee` list (from B-00): keep removed, or restore. The owner answers after the B-00 table is published.
- **D-7** List of doctors and care staff for the seed: names, roles (doctor, pharmacist, nurse, and so on), services each offers, and clinic or location if any. Without this, the seed uses placeholder names, which the owner has already rejected.
- **D-8** Booking flow details: which services are bookable, whether payment is part of the flow, and what happens on cancel and reschedule.

## Orchestrator decisions (2027-01-01)

Owner delegated these decisions. Source of truth for every item: the product repos (read-only discovery), not invented copy.

### D-6 Profile restore (B-01), per element
- **Restore** the services section, but only from the real endpoint `GET /booking/providers/{providerUserId}/services`. Only service types that exist in the backend are shown. Today the only seeded service is `in_person_visit` ("نوبت ویزیت حضوری").
- **Restore** the booking action and the floating CTA. Both open the booking flow (B-03).
- **Restore** "اولین نوبت آزاد" (first free slot), from the availability endpoint. This is real data.
- **Do not restore** the eight removed service quadrants that have no backend service type (online text consult, phone consult, lab analysis, drug-interaction review, pharmacy delivery, supplement guide, and so on).
- **Do not restore** the stat tiles "مشاوره موفق", "میانگین پاسخ", and "شاخص رضایت". They have no API source.
- **Do not restore** the pharmacist-only service lines. Pharmacist services use the same services endpoint, so they appear only if the backend returns them.

### D-7 Doctors and staff for the seed (B-02)
Source: seed files in `YARA_BACKEND/qa/` (`seed-doctor-booking-slots.mjs`, `seed-community-doctors-posts.mjs`, `seed-manual-testing.mjs`). Fixed UUIDs. Test password convention stays as in the existing seeds (not recorded here).

| Person | Role in seed | Specialty (seed) | user_id | Email |
|---|---|---|---|---|
| علیرضا عمرانی | doctor | قلب و عروق, پرفشاری خون, آریتمی | 70000000-0000-0000-0000-000000000701 | dr.booking@yara.health |
| احسان باقری | doctor | قلب و عروق, مداخلات قلبی, نارسایی قلبی | 20000000-0000-0000-0000-000000000101 | dr.bagheri@yara.health |
| مریم صادقی | doctor (flag, see below) | داروسازی بالینی, فارماکوتراپی | 20000000-0000-0000-0000-000000000102 | dr.sadeghi@yara.health |
| علی رستمی | doctor | مغز و اعصاب, سردرد و میگرن, اختلالات خواب | 20000000-0000-0000-0000-000000000103 | dr.rostami@yara.health |
| نیما فرهادی | doctor | غدد و متابولیسم, دیابت, تیروئید | 20000000-0000-0000-0000-000000000104 | dr.farhadi@yara.health |
| حمیدرضا رضایی | doctor | قلب و عروق | 20000000-0000-0000-0000-000000000001 | dr.rezaei@yara.care |
| مریم تهرانی | doctor | مغز و اعصاب | 20000000-0000-0000-0000-000000000002 | dr.tehrani@yara.care |
| فرزاد شریفی | pharmacist | داروساز | 30000000-0000-0000-0000-000000000105 | pharm.sharifi@yara.health |
| فرزاد شریفی | pharmacist | — | 30000000-0000-0000-0000-000000000001 | pharmacist@yara.care |

Rules for the seed:
- Every doctor above gets: approved status, `in_person_visit` service, location, and future slots (8 days, 09:00 to 12:00 Tehran time, 4 per day, as in the existing seed). The current seed creates slots for `dr.booking` only. That gap is the B-02 work.
- Two Sharifi accounts exist in two seeds. **Owner answer: keep both.** They are test accounts.
- Sadeghi: role `doctor` in the seed, specialty "داروسازی بالینی". **Owner answer: role does not matter for the test.** The seed keeps `doctor`.
- Profile text in these seeds (awards, experience, education) is **test data**. It is not copied into the UI. The owner rejected invented content in the product, so the UI must show only what the API returns.
- **Owner answer: all accounts are test accounts, and more is better.** The seed may add more test doctors and care staff (for example nurses or other roles) to widen test coverage. Each added account must be clearly a test account, must be deterministic (fixed UUID), and must follow the same trust workflow. Nothing is taken from production data.

### D-8 Booking flow (B-03)
- **Bookable services:** only the ones the backend returns for the provider. In the seed: `in_person_visit` only.
- **Flow:** open doctor profile → choose service (`GET /booking/providers/{id}/services`) → choose slot (`GET /booking/providers/{id}/availability?service_type_key=in_person_visit`) → create hold (`POST /booking/holds`, TTL from service config, 15 min in the seed) → payment (`POST /booking/{id}/payment/initiate` or `/payment/wallet`, then `/payment/verify`) → booking status (lifecycle: HELD, PENDING_CONFIRMATION, CONFIRMED, …) → list (`GET /booking/mine`).
- **Payment:** part of the flow. **Currency: تومان (IRT), owner answer.** The seed price is 3,500,000 minor units. Backend confirms the minor-unit convention for IRT (PENDING). The staging gateway test mode is still open (owner has not answered). The mobile and backend sessions must not hard-code a gateway.
- **Cancel:** `POST /booking/{id}/cancel` with optional reason, as the backend allows.
- **Reschedule:** `POST /booking/{id}/reschedule` with `new_slot_id`. Allowed only when the cancellation policy says so (`reschedule_allowed`, `reschedule_until_minutes`, from `GET` policy data). The UI shows no rule the backend does not return.
- **Errors:** show the real backend error message. No fake slots, no local booking state that the server does not confirm.

Item statuses after these decisions: B-00 `READY`; B-02 `READY` (list above); B-01 `READY` (D-6); B-03 `READY` (D-8, payment currency and gateway are PENDING DISCOVERY inside the session).

## B-00 accepted and decisions for B-01 and B-03 (2027-01-01)

B-00 table from the mobile session (app02) is accepted. The full table is in the session report. Summary of decisions:

**Restore (B-01):**
- Services container, populated only from `GET /booking/providers/{id}/services`. Only the service types returned by the backend are shown.
- Booking entry actions open the booking flow (B-03): the profile booking action and the booking half of the floating CTA.
- "اولین نوبت آزاد" from the earliest slot in `GET /booking/providers/{id}/availability`. Not the hardcoded 18:30.

**Keep removed (invented or no API source):** all other stat tiles, the non-`in_person_visit` service quadrants, direct messaging, reviews (preview and full screen), FAQs (including the 3-hour rule), all hardcoded fallbacks and identity or insurance claims, the hardcoded community feed with its like, bookmark, poll, and membership UI, the bookmark toggle, the share no-op, the presence dot, and the rating row. The animated tab switcher is not restored (static tabs stay).

**Membership (B5):** stays removed in this scope. It needs a separate decision on the doctor-community contract.

**Direct booking flag:** `parseProfessional` in `src/features/professionals/api.ts` rejects a profile unless `consultation.direct_booking_enabled === false` and `provider_selection_enabled === false`. Decision: do not change that guard. Booking goes through the `/booking/*` endpoints regardless of the profile flags. Verify against the seed that the profile returns `false`. If the backend returns `true` for any seeded doctor, report it; do not relax the guard in the mobile app.

**Typecheck:** the same 166-error baseline as FEAT-002. Changed files must have zero errors, and the total must not increase.

**Branch:** the mobile session is fixed to `arena/c28a3273-yara-app`. Use that branch for B-01 and B-03, in separate commits. Open one PR per item when the item is complete. Do not rename the branch.

**Dependency:** B-03 tests against the seed in `YARA_BACKEND` (PR #2, pending merge by the owner). Unit tests use mocked endpoints. Device or staging tests only with a real `EXPO_PUBLIC_API_BASE_URL` provided by the owner. Do not guess a base URL.
