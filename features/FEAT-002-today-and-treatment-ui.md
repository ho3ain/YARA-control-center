# FEAT-002: Today page and treatment report — UI corrections (YARA_APP)

| Field | Value |
| --- | --- |
| Status | `READY` for all items. Decisions D-1 to D-5 are resolved (see the orchestrator section at the end). T-12 monthly report waits for the API-002 contract (D-3). |
| Owner | Orchestrator |
| Repository | `YARA_APP` (mobile) |
| Depends on | `FEAT-001` data scope (`API-001` section 4). |
| Tasks | `TASK-MB-002` (Today) and `TASK-MB-003` (treatment report). |
| Created | 2027-01-01 |

Every item below has an ID. A PR closes items by ID. Each item is checked on a device before it is marked done.

## A. Today: week strip and date navigation (`TASK-MB-002`)

| ID | Requirement (owner) | Acceptance | Status |
| --- | --- | --- | --- |
| T-01 | On first load, show the **current** week. Today it shows next week. | On a fresh load, the strip contains today's week (Sun–Sat in app locale). | OK-TO-START |
| T-02 | Today's circle: remove the square with shadow behind it. Redesign the circle cleanly. | No square or shadow behind today's circle. Selected and today states are distinct and readable. | OK-TO-START |
| T-03 | Selecting another day: smooth animation, not an abrupt switch. | Transition uses an easing animation of 200–300 ms. No jank on a mid-range device. | OK-TO-START |
| T-04 | "Today" button: animated carousel scroll back to today, not an instant jump. | Tapping "Today" slides the strip to today's week with the same easing as T-03. | OK-TO-START |
| T-05 | Previous and next week buttons move to the **far left and far right edges** of the component. Today they sit beside the date text. | Left and right arrows are anchored to the component edges. The date label is centered between them. | OK-TO-START |
| T-06 | Swiping the carousel moves exactly **one week** per swipe. Today it jumps two weeks. | One swipe = one week, forward or backward. Verified at slow and fast swipes. | OK-TO-START |
| T-07 | When the selected day is not today, the task cards of that day replace the current cards with a slide from the right (previous day) or left (next day), like slides in a presentation. | Direction matches navigation direction. The old cards leave as the new ones enter. | OK-TO-START |

## B. Today: task cards (`TASK-MB-002`)

| ID | Requirement (owner) | Acceptance | Status |
| --- | --- | --- | --- |
| T-08 | Medication cards must show the **real** medication name, real icon, real background color, and the **real** amount of each item. Today they show a generic "داروی تجویزی" label, a fixed icon, and "1 واحد". The completed section must follow the same rule. The struck-through name and the leftover "داروی تجویزی" label in the completed section must be removed. | Name, icon, color, and amount come from the server data (`reminder.metadata` and `patient_medication`, see `API-001`). If a field is missing, show nothing for it. Never show a placeholder. | OK-TO-START (verify the fields in the API first, see `D-2`) |
| T-09 | Remove the "تاخیر" label next to the time. For overdue items, change the **background** (not the font) to a very soft, low-opacity red, and tint the completion circle slightly red. | No "تاخیر" text. Overdue items: soft red background and red-tinted circle. Text color unchanged. | OK-TO-START |
| T-10 | Care task cards are not RTL and do not match the design of the other cards on this page. Make them RTL and visually consistent. | Same layout, spacing, typography, and RTL alignment as medication cards. | OK-TO-START |

## C. Today: day status sheet (`TASK-MB-002`)

| ID | Requirement (owner) | Acceptance | Status |
| --- | --- | --- | --- |
| T-11 | The day-status button is shown **only when Today is selected**. Replace the current modal with a **full-screen popup**, no margin, green background, with a share button (icon-only circle) and the day's report. The copy and layout depend on the user's status for the day (for example: all done, partly done, nothing scheduled, missed items). Choose the best wording for each status. | Button hidden on other days. Popup covers the full screen, green, no margin. Share button works. Five or more status variants each have their own copy, reviewed by the owner. | OK-TO-START (copy decided, `D-5`) |

## D. Today: header calendar sheet (`TASK-MB-002`)

| ID | Requirement (owner) | Acceptance | Status |
| --- | --- | --- | --- |
| T-12 | The date icon next to the fire icon in the header opens a bottom toast/sheet with: row 1 = month navigation (left/right arrows) and the month label (for example "مهر ۱۴۰۴"); row 2 = a monthly calendar that shows days on which a medication runs out, days with an appointment or doctor visit, and the streak. Tapping a day opens **Today** on that day, with its details. The monthly report of the displayed month appears below the calendar inside the sheet. | All four markers render correctly. Tapping a day navigates Today to that day. The report below the calendar matches the displayed month. | OK-TO-START (sources decided, `D-3`; monthly report waits for API-002) |
| T-13 | The streak block at the bottom of the sheet shows the streak count. A "?" icon expands the sheet and shows this text, translated to Persian: "What is a streak?" / "Mark all tasks on Today as confirmed or skipped. This keeps your streak alive." / "No tasks scheduled? Your streak continues automatically!" / "Missed a day? Resolve past tasks (up to 7 days) to restore your streak." The streak logic must match this text. | Text translated and shown. Streak logic matches the text. Conflicts are resolved first (see `D-1`). | OK-TO-START (`D-1` decided) |

## E. Treatment progress report (`TASK-MB-003`)

| ID | Requirement (owner) | Acceptance | Status |
| --- | --- | --- | --- |
| R-01 | Replace the page header with a better-worded copyright header. | Header text replaced with the owner's text. | OK-TO-START (`D-4` decided) |
| R-02 | The filter button moves below the tab row. Remove the word "فیلتر". The "customize cards" button at the bottom of the page moves into the filter area, and the bottom button is removed. | Filter button under tabs, no label text. Customize action available in the filter area. No bottom button. | OK-TO-START |
| R-03 | The health recipient row has a **transparent** background (no white). In the recipient sheet: remove the recorder button, center the title, remove the subtitle. Recipients are RTL boxes. The list must include people saved **locally on this device** (not only caregiver-linked people), and the user must be able to select them and see their report. | Row transparent. Sheet title centered, no recorder, no subtitle. Local and caregiver-linked people both listed, RTL, selectable. Selecting a local person shows that person's report. | OK-TO-START |
| R-04 | The records list is fully RTL, with Persian text right-aligned. Its overall layout stays as it is. | All boxes RTL, Persian text right-aligned. | OK-TO-START |
| R-05 | Charts and trends: remove the extra texts "آخرین ثبت", "امروز", and "مصرف کردم". Above the circle: if only one day was taken, show that day's date. If more days were taken, show the last 7 days. | Extra texts gone. Single-day shows date. Multi-day shows last 7 days. | OK-TO-START |
| R-06 | The detail page of a task or medication lists **every date** on which it was taken. | Full list of dates, newest first, with a clear empty state. | OK-TO-START |
| R-07 | Today: each medication must show its **current inventory** (for example "۱۲ عدد مانده"). Today it shows "موجودی نامشخص". | Inventory value shown from the server. If the server has none, show no inventory label. Never show "موجودی نامشخص". | OK-TO-START (verify the inventory endpoint, see `D-2`) |

## F. Decisions the owner must make

- **D-1 Streak rule conflict.** The owner text says: no tasks scheduled → streak continues; skipped → keeps the streak. The backend rule (`GET /reminders/streak`) says a day with zero tasks is **not** successful, and a skipped task **breaks** the day. Owner to choose:
  - (a) keep the backend rule and change the text (recommended, no backend change), or
  - (b) change the backend rule (behaviour change, needs contract review).
- **D-2 Fields for T-08 and R-07.** Confirm that the reminder response (and the medication inventory endpoint) provide the name, icon, color, amount, and inventory. The mobile agent verifies this against `API-001`. If a field is missing, it becomes a backend task, not a mobile guess.
- **D-3 Calendar data for T-12.** Refill-runout days, appointment days, and monthly reports may need **new read endpoints**. Any new endpoint must go through a new contract first. The owner approves the scope before the backend implements it.
- **D-4 Copyright header text** for R-01.
- **D-5 Status copy for T-11.** The owner approves the wording for each status.

## Orchestrator decisions (2027-01-01)

Owner delegated these decisions ("best decision, no copy needed, new endpoints allowed"). The owner can still override any item later.

| Decision | Result |
|---|---|
| **D-1 Streak** | Keep the **backend rule** (`GET /reminders/streak`). Change the Persian text to match it, not the backend. Text to show: "Mark all tasks as done or skipped to keep the streak. A day with no scheduled tasks does not count as a success. A skipped task breaks the streak for that day." The mobile session must verify the exact "breaks" semantics against the backend before writing the text. |
| **D-2 Fields (T-08, R-07)** | Verified in backend DTO (`src/modules/reminder-core/dto/reminder-response.dto.ts`, `medication/controllers/medicationInventory.controller.ts`). Name: `patient_medication.custom_name` and `medication.name`. Icon: `patient_medication.appearance_icon`. Color: `patient_medication.appearance_color`. Amount: `override_dose` (field is in the response DTO; mobile verifies it is populated on Today rows). Inventory: `GET /medication/my/inventory/{patientMedicationId}` returns `remaining_count`. Rule: a field that is null is not shown. If the mobile session finds a field missing in practice, the fix is an additive change through the contract, not a client guess. |
| **D-3 Calendar data (T-12)** | Approved: new read endpoints are allowed. Each goes through a contract entry first (API-002 draft), then the backend implements it. Reuse first: streak and history from `/reminders/streak` and `/reminders/history`; appointment days from `GET /booking/mine`; refill-runout days from the inventory GET. Add one monthly read endpoint only if the reuse does not cover the monthly report. Name and shape to be decided in API-002. |
| **D-4 Header (R-01)** | Header text: `© YARA · گزارش درمان`. |
| **D-5 Status copy (T-11)** | Five variants (statuses as backend lowercase values): `all_done` → "همه داروهای امروز مصرف شد." · `partial` → "بخشی از داروهای امروز باقی مانده است." · `none_scheduled` → "امروز داروی برنامه‌ریزی‌شده‌ای ندارید." · `missed` → "برخی موارد از دست رفته‌اند. در صورت نیاز با پزشک خود مشورت کنید." · `pending` → "داروهای باقی‌مانده امروز را در زمان خود مصرف کنید." |

Item statuses after these decisions: T-08, R-07 are `READY` (mobile verifies fields). T-11, T-12, T-13, R-01 are `READY` (decisions above). Backend work for T-12 waits for the API-002 contract entry.

## Orchestrator decisions for the implementation sessions (2027-01-01, from reports)

- **Typecheck baseline (app01 report):** `YARA_APP` `main` has 166 pre-existing TypeScript errors. Not fixed in this feature. Rule: changed files must have zero errors, and the PR must not increase the total count. Repo-wide cleanup is a separate task (to be created).
- **Amount (T-08):** show `override_dose` if set, otherwise `reminder.schedule_config.quantity_per_dose`. If both are empty, show nothing. Remove the hardcoded "1 واحد" fallback.
- **Icon and color (T-08):** if `appearance_icon` or `appearance_color` is null, show nothing. No dosage-form glyph fallback. Color null means the card uses the neutral default style, without a fake color.
- **Name (T-08):** the resolved name is used on pending and completed rows. Remove the hardcoded "داروی تجویزی" label on completed rows (`ReminderTimelineItem.tsx`, `TodayScreen.tsx`).
- **Inventory (R-07):** uses `GET /medication/my/inventory/{patientMedicationId}` (`remaining_count`). A 404 means show nothing. Remove "موجودی نامشخص" from the Treatment tab.
- **Contract (API-001 §4):** the inventory GET is added to the contract scope through `API-002`, as documentation of an existing endpoint.
