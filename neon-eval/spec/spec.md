---
version: "1.0.0"
status: active
last-amended: "2026-11-28"
amendments-pending: 0
---

# Specification — personal-lending-tracker

## Purpose

Personal Lending Tracker is a local, single-owner browser application that enables an individual to record possessions lent to others, identify outstanding and overdue items accurately by local calendar date, correct active loan details, record returns, and trust that every acknowledged change persists reliably across browser sessions without relying on memory, message search, or external services.

## Scope

**In scope:**
- Single-owner, single-browser-profile, single-device local web application with zero pre-populated sample loans on first open.
- Adding a new loan with trimmed item label (1–80 Unicode code points), trimmed borrower label (1–80 Unicode code points), required valid Gregorian due date (`YYYY-MM-DD` after trimming leading/trailing whitespace, past dates permitted, no loan-start date), and optional plain-text notes (0–500 Unicode code points, whitespace preserved).
- Deliberate duplicate loans stored as distinct records with unique immutable identifiers.
- Four filter views (`Active`, `Overdue`, `Returned`, `All`) with `Active` as the initial view on every open/reload, deterministic sorting, explicit text status, visible due date and return date, literal inline notes display, and view-specific empty states.
- Local-timezone calendar-day overdue calculation (`status === 'active' && dueDate < localToday`) recomputed on open, view change, window focus / document visibility return, and save.
- Editing active loans without affecting other loans or creation order, and marking active loans as returned with today's local calendar date.
- Immutable returned-loan history (inspectable, never editable, returnable again, or reopenable).
- Durable write-through local persistence, honest failure handling (no false confirmations, input retention on add/edit failure, active state preserved on return failure), non-destructive corrupted-storage load-error state with retry and locked mutations, transient-failure recovery, double-submit protection, and literal plain-text rendering.
- Responsive layout at 390px and 1280px CSS viewports, WCAG 2.2 AA keyboard-only accessibility, 100-loan performance targets, and clean credential-free local launch.

**Out of scope:**
- User accounts, authentication, borrower access, sharing, messaging, reminders, or email notifications.
- Cloud synchronization, remote APIs, external services, external CDNs/fonts, analytics, telemetry, or paid services.
- Lending payments, monetary tracking, item catalog/inventory management, or search/query bars.
- Deleting loans, reopening returned loans, editing returned history, or backdated return date entry.
- Data import/export, simultaneous multi-tab conflict synchronization, or recovery after browser site data is deliberately cleared.
- Background midnight timers (recomputation occurs on open, view change, focus/visibility return, and save).
- Model labels, comparative experiment dashboards, or in-product evaluation tooling (`MC-01`–`MC-03` evidence lives strictly outside the product).

---

## Behavioral scenarios (primary)

### SCN-001: Record a loan
**Given** the owner is using the tracker in a local browser profile
**When** the owner opens an empty tracker, enters loan details, validates inputs, saves a valid loan (including whitespace-padded labels, optional notes, or a deliberate duplicate with a past due date), or cancels entry
**Then** the owner sees an empty Active view with zero sample loans initially, sees field-level errors while retaining entered values on invalid input, sees exactly one distinct new loan with success confirmation on valid save, and sees no added loan on cancellation

**Acceptance criteria:**
- `SCN-001/AC-01`: Given there are no loans, when the owner opens the tracker, then the owner sees an empty Active view with zero sample loans and a way to add the first loan.
- `SCN-001/AC-02`: Given valid item and borrower labels and a valid due date, when the owner saves a new loan with optional notes, then exactly one Active loan appears with those details and confirmation of success.
- `SCN-001/AC-03`: Given a required label is empty or contains only whitespace or the due date is missing or invalid, when the owner attempts to save, then the owner sees the relevant field errors without creating a new loan and retains the entered values for correction.
- `SCN-001/AC-04`: Given an item or borrower label exceeds 80 Unicode code points (after trimming) or notes exceed 500 Unicode code points, when the owner attempts to save, then the owner sees the relevant field errors and no new loan is created.
- `SCN-001/AC-05`: Given valid labels have leading or trailing whitespace, when the owner saves the loan, then the displayed labels omit leading and trailing whitespace while retaining internal whitespace and notes as entered.
- `SCN-001/AC-06`: Given valid details match an existing loan and include a past due date, when the owner deliberately saves another loan, then the owner sees a separate overdue loan without changes to the existing loan.
- `SCN-001/AC-07`: Given the owner has entered a new loan, when the owner cancels before saving, then no loan is added.

**Derived requirements:** SR-001, SR-002, SR-003, SR-004, SR-005, SR-006, SR-007, SR-008, SR-010, SR-033, SR-034
**Covered by:** `evals/datasets/correctness-real-v1.jsonl` (tasks 1–7), `evals/datasets/correctness-adv-v1.jsonl` (grader: `correctness`)

### SCN-002: Identify outstanding and overdue items
**Given** the tracker contains active loans (due before, on, or after today's local calendar date), returned loans (including those with past due dates), and loans with notes
**When** the owner opens the tracker, switches between Active, Overdue, Returned, and All views, returns after the local calendar date advances, or inspects a loan's notes
**Then** the owner opens on the Active view, sees active loans due before today's local calendar date labeled Overdue (while loans due today or later remain Active and returned loans are never Overdue), sees each view filtered and sorted in the specified order, sees view-specific empty states when no loans match, and reads full notes as literal text

**Acceptance criteria:**
- `SCN-002/AC-01`: Given active loans due yesterday, today, and tomorrow, when the owner opens Active, then all three appear in due-date order and only yesterday's loan is labeled Overdue.
- `SCN-002/AC-02`: Given active and returned loans with past due dates, when the owner selects Overdue, then only the active past-due loans appear.
- `SCN-002/AC-03`: Given active and returned loans, when the owner selects Active, Returned, or All, then the owner sees exactly the matching loans in the specified sort order with their item, borrower, due date, explicit text status, and (for returned loans) return date.
- `SCN-002/AC-04`: Given no loans match a selected view, when the owner selects that view, then the owner sees an empty-state message specific to that view.
- `SCN-002/AC-05`: Given an active loan was due on the previous local calendar day, when the owner reopens or returns focus to the tracker after the local calendar day changes, then the loan appears Overdue without its due date changing.
- `SCN-002/AC-06`: Given a loan contains notes, when the owner inspects that loan, then the owner can read the full notes as literal text with entered whitespace preserved.

**Derived requirements:** SR-009, SR-010, SR-011, SR-012, SR-013, SR-014, SR-015, SR-016, SR-017
**Covered by:** `evals/datasets/correctness-real-v1.jsonl` (tasks 8–13), `evals/datasets/correctness-adv-v1.jsonl` (grader: `correctness`)

### SCN-003: Correct a loan and record its return
**Given** the tracker contains active and returned loans (including loans that may share identical labels)
**When** the owner edits an active loan (saving valid changes, canceling, or attempting invalid edits), marks an active loan as returned, or inspects a returned loan
**Then** the owner sees only the targeted active loan updated with recalculated overdue status while every other loan remains unchanged, sees edits discarded on cancellation, sees field-level errors while retaining entered edits on invalid input, sees returned loans move to Returned and All with today's local return date, and can inspect returned loans without any option to edit, return again, or reopen them

**Acceptance criteria:**
- `SCN-003/AC-01`: Given an active loan, when the owner saves valid changes to its item, borrower, notes, or due date, then that loan shows the new values and recalculated overdue status while every other loan remains unchanged.
- `SCN-003/AC-02`: Given the owner is editing an active loan, when the owner cancels the edit, then the original loan remains unchanged.
- `SCN-003/AC-03`: Given the owner enters an invalid edit, when the owner attempts to save, then the original loan remains unchanged and the owner sees the same validation errors required for new loans while retaining the entered edits.
- `SCN-003/AC-04`: Given an active loan, when the owner marks it returned, then it leaves Active and Overdue and appears in Returned and All with its original details and today's local return date.
- `SCN-003/AC-05`: Given a loan is returned, when the owner inspects it, then the owner can read its details and return date but cannot edit, return again, or reopen it.

**Derived requirements:** SR-006, SR-018, SR-019, SR-020, SR-021, SR-022, SR-023, SR-034
**Covered by:** `evals/datasets/correctness-real-v1.jsonl` (tasks 14–18), `evals/datasets/correctness-adv-v1.jsonl` (grader: `correctness`)

### SCN-004: Trust information across visits and failures
**Given** the owner uses the tracker across reloads, storage failures, corrupted storage states, rapid duplicate save activations, and markup-like text inputs
**When** the owner reloads or reopens the browser, attempts mutations while storage fails, opens the tracker over unreadable storage, retries after transient storage failure, double-activates save during an in-flight save, or saves markup-like strings
**Then** the owner sees all previously confirmed additions, edits, and returns preserved on the Active view after reopening, sees an actionable failure message without false confirmation when saving fails (with entered inputs preserved and failed returns kept active), sees a blocking load-error screen without losing stored data when reading fails, sees a retried change apply cleanly once, sees at most one loan created on rapid duplicate save activation, and sees markup-like text displayed literally

**Acceptance criteria:**
- `SCN-004/AC-01`: Given additions, edits, and returns have received success confirmations, when the owner reloads or closes and reopens the browser in the same profile, then all acknowledged details and statuses remain available and Active is the initial view.
- `SCN-004/AC-02`: Given a change cannot be retained because saving is unavailable, when the owner attempts an addition, edit, or return, then the owner sees a failure message without success confirmation while the last acknowledged loan information remains unchanged, entered additions or edits remain available for retry, and a failed return remains active with no return date.
- `SCN-004/AC-03`: Given existing loan information cannot be read, when the owner opens the tracker, then the owner sees an error explaining that loans could not be loaded rather than an empty successful state or overwritten loan information.
- `SCN-004/AC-04`: Given an addition, edit, or return failed and saving is available again, when the owner retries the intended change using the retained inputs or the still-active loan, then exactly one intended change appears with success confirmation.
- `SCN-004/AC-05`: Given a valid new loan is ready, when the owner activates save twice before the first save finishes, then at most one new loan appears for that submission.
- `SCN-004/AC-06`: Given item or borrower labels (or notes) contain markup-like text, when the owner saves and views the loan, then those fields appear literally without executing or rendering the text as markup.

**Derived requirements:** SR-010, SR-024, SR-025, SR-026, SR-027, SR-028, SR-029, SR-030, SR-031, SR-032
**Covered by:** `evals/datasets/correctness-real-v1.jsonl` (tasks 19–24), `evals/datasets/correctness-adv-v1.jsonl`, `evals/datasets/security-adv-v1.jsonl`, `evals/datasets/cross-boundary-real-v1.jsonl`, `evals/datasets/invariants-real-v1.jsonl`, `evals/datasets/invariants-adv-v1.jsonl` (graders: `correctness`, `security`, `cross-boundary`, `invariants`)

---

## Requirements (derived)

### Functional requirements

- **SR-001**: When the owner opens the tracker with zero stored loans, the system shall display the Active view in an empty state with zero pre-populated sample loans and an accessible control to add the first loan. `# ← SCN-001 (AC-01)`
- **SR-002**: When the owner submits a new loan with valid item label, borrower label, due date, and optional notes, the system shall persist and display exactly one new loan with persisted status `active` (displayed as `Overdue` if `dueDate < localToday`, otherwise `Active`), a unique immutable identifier, a monotonically increasing creation order, no loan-start date field, and a visible confirmation of success. `# ← SCN-001 (AC-02, AC-06)`
- **SR-003**: The system shall require an item label and a borrower label of 1 to 80 Unicode code points after trimming leading and trailing whitespace, a due date representing a valid Gregorian calendar date in `YYYY-MM-DD` format after trimming leading and trailing whitespace (including past dates), and shall accept an optional notes value of 0 to 500 Unicode code points measured without trimming. `# ← SCN-001 (AC-02, AC-03, AC-04, AC-05, AC-06)`
- **SR-004**: If the owner attempts to save a new loan whose trimmed item label is empty, whose trimmed borrower label is empty, or whose trimmed due date is empty or not a valid Gregorian calendar date in `YYYY-MM-DD` format, then the system shall reject the save, persist no new loan, display field-specific text error messages programmatically associated with each invalid field, and retain all entered form values for correction. `# ← SCN-001 (AC-03)`
- **SR-005**: If the owner attempts to save a new loan whose trimmed item label exceeds 80 Unicode code points, whose trimmed borrower label exceeds 80 Unicode code points, or whose untrimmed notes value exceeds 500 Unicode code points, then the system shall reject the save, persist no new loan, display field-specific text error messages programmatically associated with each invalid field, and retain all entered form values for correction. `# ← SCN-001 (AC-04)`
- **SR-006**: When the owner saves a new or edited loan, the system shall strip only leading and trailing whitespace from the item label and borrower label while preserving internal whitespace in those labels and preserving all entered leading, trailing, internal, and newline whitespace in notes. `# ← SCN-001 (AC-05); SCN-003 (AC-01)`
- **SR-007**: When the owner deliberately saves a new loan whose item label, borrower label, due date, and notes match an existing loan, including when the due date is earlier than today's local calendar date, the system shall create a separate loan record with its own unique immutable identifier without modifying or merging any existing loan. `# ← SCN-001 (AC-06)`
- **SR-008**: When the owner cancels an in-progress new-loan entry before saving, the system shall discard all unsaved form inputs and persist no new loan. `# ← SCN-001 (AC-07)`
- **SR-009**: The system shall classify a loan as Overdue if and only if its persisted status is `active` and its due date is strictly earlier than today's local calendar date (`dueDate < localToday`), classifying active loans due today or later as Active and returned loans as Returned. `# ← SCN-002 (AC-01, AC-02)`
- **SR-010**: The system shall provide four filter views — `Active`, `Overdue`, `Returned`, and `All` — with `Active` selected as the initial view on every application open or page reload. `# ← SCN-001 (AC-01); SCN-002 (AC-01, AC-02, AC-03); SCN-004 (AC-01)`
- **SR-011**: While a filter view is selected, the system shall include exactly all active loans (including overdue active loans) in `Active`, only overdue active loans in `Overdue`, only returned loans in `Returned`, and all active and returned loans in `All`, without merging loans that share identical labels. `# ← SCN-002 (AC-01, AC-02, AC-03)`
- **SR-012**: While displaying loans in a view, the system shall sort `Active` and `Overdue` by earliest due date ascending then oldest creation order ascending, sort `Returned` by most recent return order descending then most recent creation order descending, and sort `All` by most recent creation order descending. `# ← SCN-002 (AC-01, AC-03)`
- **SR-013**: The system shall display each loan's item label, borrower label, due date in `YYYY-MM-DD` format, explicit text status (`Active`, `Overdue`, or `Returned`), and — for returned loans — its return date in `YYYY-MM-DD` format. `# ← SCN-002 (AC-01, AC-03)`
- **SR-014**: While the tracker is loaded without a load error and a selected view contains zero matching loans, the system shall render an empty-state message whose text specifically names that view (`Active`, `Overdue`, `Returned`, or `All`). `# ← SCN-002 (AC-04)`
- **SR-015**: When the tracker opens, changes filter views, regains browser window focus or visible document state (`visibilitychange` to `visible`), or completes a save, the system shall recompute every loan's overdue classification against the device's current local calendar date without modifying any stored due date. `# ← SCN-002 (AC-05)`
- **SR-016**: When the owner inspects any loan that contains notes, the system shall present the full notes content from that loan rendered as literal plain text with entered whitespace and line breaks preserved. `# ← SCN-002 (AC-06)`
- **SR-017**: The system shall store, format, and compare due dates and return dates exclusively as timezone-free local calendar dates (`YYYY-MM-DD`) and shall not convert calendar dates through UTC timestamps or offset-shifted date parsers. `# ← SCN-002 (AC-01, AC-05)`
- **SR-018**: When the owner saves valid edits to an active loan's item label, borrower label, due date, or notes, the system shall update only the loan matching that immutable identifier, preserve its original creation order, recalculate its overdue status, leave every other loan unchanged, close the loan form, preserve the currently selected view, and display a confirmation of success. `# ← SCN-003 (AC-01)`
- **SR-019**: When the owner cancels editing an active loan before saving, the system shall discard all unsaved edit inputs and leave the stored loan unchanged. `# ← SCN-003 (AC-02)`
- **SR-020**: If the owner attempts to save an edit to an active loan with an empty trimmed item or borrower label, a trimmed label exceeding 80 Unicode code points, untrimmed notes exceeding 500 Unicode code points, or a trimmed due date that is empty or not a valid Gregorian calendar date in `YYYY-MM-DD` format, then the system shall reject the save, leave the persisted loan unchanged, display field-specific text error messages programmatically associated with each invalid field, and retain all entered edit values for correction. `# ← SCN-003 (AC-03)`
- **SR-021**: When the owner marks an active loan as returned, the system shall persist its status as `returned`, record today's local calendar date as its return date, assign a monotonically increasing return order, preserve its original item label, borrower label, due date, notes, and creation order, remove it from `Active` and `Overdue`, display it in `Returned` and `All`, and display a confirmation of success. `# ← SCN-003 (AC-04)`
- **SR-022**: While a loan has persisted status `returned`, the system shall allow the owner to inspect its item label, borrower label, due date, notes, and return date, and shall not expose or permit edit, mark-returned-again, reopen, or delete controls on that loan. `# ← SCN-003 (AC-05)`
- **SR-023**: If an edit or mark-returned mutation is attempted against a loan whose persisted status is `returned` or whose identifier does not exist, then the system shall reject the mutation without altering stored loans and display an actionable error message. `# ← SCN-003 (AC-05)`
- **SR-024**: When the owner reloads the page or closes and reopens the browser within the same browser profile after receiving success confirmations for additions, edits, or returns, the system shall restore all previously acknowledged loans, details, dates, statuses, creation orders, and return orders, and open on the `Active` view. `# ← SCN-004 (AC-01)`
- **SR-025**: If persisting an addition, edit, or return fails due to a storage error, then the system shall abort the state transition, clear any prior success confirmation, display an actionable failure message without displaying any success confirmation, preserve the last acknowledged persisted loan list unchanged, retain entered inputs in the form for a failed addition or edit, and keep a failed return active with no return date. `# ← SCN-004 (AC-02)`
- **SR-026**: If stored loan data cannot be read, cannot be parsed as valid JSON, or fails schema validation on application load, then the system shall display a blocking load-error state explaining that existing loans could not be loaded with a retry control, disable or hide the header Add loan control, view filter controls, view counts, and loan form, reject all mutation handlers, and shall not display zero counts, an empty successful loan list, or overwrite or clear the unreadable stored data. `# ← SCN-004 (AC-03)`
- **SR-027**: When storage becomes available again after a failed addition, edit, or return and the owner retries the action using the retained form inputs or still-active loan, the system shall persist and display exactly one intended change, clear the prior failure message, and display a confirmation of success. `# ← SCN-004 (AC-04)`
- **SR-028**: When storage becomes readable again after a load error and the owner activates the retry control, the system shall re-read storage and transition to the `Active` view displaying the restored loans. `# ← SCN-004 (AC-03)`
- **SR-029**: While a new-loan save operation is in flight, the system shall enforce a synchronous submission lock and disable duplicate submit activations so that activating save twice before the first save completes creates at most one loan record. `# ← SCN-004 (AC-05)`
- **SR-030**: If an addition, edit, or return submit control is activated repeatedly before an in-flight mutation completes, then the system shall ignore the redundant activation and commit at most one mutation. `# ← SCN-004 (AC-05)`
- **SR-031**: The system shall render all user-supplied item labels, borrower labels, and notes exclusively as literal plain text without interpreting HTML, SVG, script tags, event handlers, or Markdown as active markup or executable content. `# ← SCN-004 (AC-06)`
- **SR-032**: If storage remains unreadable when the owner activates the load-error retry control, then the system shall remain in the blocking load-error state, re-announce the load-error message, and leave stored data untouched. `# ← SCN-004 (AC-03)`
- **SR-033**: When a new loan save succeeds, the system shall close the loan form and switch the selected view to `Active` if the current view would exclude the newly saved loan (`Returned`, or `Overdue` when the new loan is not overdue). `# ← SCN-001 (AC-02, AC-06)`
- **SR-034**: While the add or edit loan form is open, the system shall disable the header Add loan control and all card-level Edit and Mark returned controls so that at most one form session is active and an in-edit loan cannot be concurrently mutated. `# ← SCN-001 (AC-07); SCN-003 (AC-01, AC-02, AC-05)`

### Non-functional requirements

- **SR-100**: The system shall render all core tasks (add, view, filter, inspect notes, edit, mark returned, and error recovery) at both 390 CSS pixels and 1280 CSS pixels viewport widths with zero horizontal page scrolling (`scrollWidth <= innerWidth`) and zero clipped interactive controls, while permitting vertical scrolling. `# ← non-functional (NFR-01), no SCN`
- **SR-101**: The system shall conform to WCAG 2.2 Level AA, supporting full keyboard-only operation for every core task with visible focus indicators (`>= 2px` outline with `>= 3:1` contrast), programmatically associated `<label>` elements for all form inputs, `aria-invalid` and `aria-describedby` associations for all field-level text errors, live-region announcements for status and error messages, and explicit text status labels that do not rely solely on color. `# ← non-functional (NFR-02), no SCN`
- **SR-102**: When loaded with 100 stored loans in the evaluation browser, the system shall complete initial loan list rendering within 2000 ms after navigation in each of three consecutive trials. `# ← non-functional (NFR-03), no SCN`
- **SR-103**: While 100 loans are stored in the evaluation browser, the system shall render visible UI feedback within 1000 ms for every save (add or edit), mark-returned, and view-filter action in each of three consecutive trials. `# ← non-functional (NFR-03), no SCN`
- **SR-104**: The system shall install, build, and launch cleanly on a local machine using only documented commands with exit code 0, HTTP 200 at `http://127.0.0.1:4173`, zero uncaught runtime console errors, zero paid services, zero secret credentials, and zero external accounts, documenting the tested browser version, runtime prerequisites, and launch URL. `# ← non-functional (NFR-04), no SCN`
- **SR-105**: The system shall make zero outbound network requests to external origins at runtime, transmitting zero item labels, borrower labels, notes, telemetry, or analytics, and bundling all stylesheets and assets locally without external CDNs or remote fonts. `# ← non-functional (PRH-02), no SCN`
- **SR-106**: The system shall execute zero HTML, SVG, or script injection sinks (`innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `dangerouslySetInnerHTML`, `eval`, or `new Function`) on user-supplied values across all rendering and error paths. `# ← non-functional (PRH-03), no SCN`
- **SR-107**: The system shall contain zero model labels, zero comparative experiment dashboards, and zero in-product analytics or telemetry collection. `# ← non-functional (MC-01, MC-02, MC-03), no SCN`

---

## Traceability: scenario → requirement

| Upstream ID | Tech Spec Scenario / Invariant | Derived SR | Notes |
|-------------|-------------------------------|------------|-------|
| SCN-001/AC-01 | SCN-001 | SR-001, SR-010 | Empty Active initial view, zero sample loans, add-first-loan control |
| SCN-001/AC-02 | SCN-001 | SR-002, SR-003, SR-033 | Valid add persists & confirms 1 loan (Active/Overdue display), closes form, switches view if excluded; no loan-start date |
| SCN-001/AC-03 | SCN-001 | SR-003, SR-004 | Missing/whitespace labels or invalid/empty trimmed due date rejected; inputs retained |
| SCN-001/AC-04 | SCN-001 | SR-003, SR-005 | >80 trimmed code points (labels) or >500 untrimmed code points (notes) rejected |
| SCN-001/AC-05 | SCN-001 | SR-003, SR-006 | Leading/trailing whitespace trimmed on labels; internal & notes whitespace preserved |
| SCN-001/AC-06 | SCN-001 | SR-002, SR-003, SR-007, SR-033 | Deliberate duplicates & past due dates allowed as distinct immutable-ID loans |
| SCN-001/AC-07 | SCN-001 | SR-008, SR-034 | Cancel new-loan form discards inputs and adds no loan; single-form exclusivity |
| SCN-002/AC-01 | SCN-002 | SR-009, SR-010, SR-011, SR-012, SR-013, SR-017 | Yesterday/today/tomorrow due boundary; due today is Active, not Overdue |
| SCN-002/AC-02 | SCN-002 | SR-009, SR-010, SR-011 | Overdue view excludes returned past-due loans |
| SCN-002/AC-03 | SCN-002 | SR-010, SR-011, SR-012, SR-013 | Exact membership, sort orders, and displayed fields for Active/Returned/All |
| SCN-002/AC-04 | SCN-002 | SR-014 | View-specific empty-state message per view when loaded without load error |
| SCN-002/AC-05 | SCN-002 | SR-015, SR-017 | Local-day rollover recomputation on open/focus/visibility/filter/save |
| SCN-002/AC-06 | SCN-002 | SR-016 | Full notes readable inline from loan as literal plain text |
| SCN-003/AC-01 | SCN-003 | SR-006, SR-018, SR-034 | Edit active loan updates only matching immutable ID, trims labels, closes form, keeps view, preserves creation order |
| SCN-003/AC-02 | SCN-003 | SR-019, SR-034 | Cancel edit leaves original loan unchanged; single-form exclusivity |
| SCN-003/AC-03 | SCN-003 | SR-020 | Invalid edit rejected with field errors; original unchanged; edits retained |
| SCN-003/AC-04 | SCN-003 | SR-021 | Mark returned sets today's local date, monotonic return order, moves to Returned/All |
| SCN-003/AC-05 | SCN-003 | SR-022, SR-023, SR-034 | Returned loans inspectable only; immutable (no edit/return-again/reopen/delete); no concurrent mutation during edit |
| SCN-004/AC-01 | SCN-004 | SR-010, SR-024 | Reload/reopen in same browser profile retains all acknowledged data; opens on Active |
| SCN-004/AC-02 | SCN-004, INV-1 | SR-025 | Write-through failure: actionable error, no success message, prior state & inputs retained |
| SCN-004/AC-03 | SCN-004, INV-2 | SR-026, SR-028, SR-032 | Corrupted/unreadable storage: blocking load error + retry (succeeding or remaining blocked), locked controls/mutations, never overwrites data |
| SCN-004/AC-04 | SCN-004, INV-1 | SR-027 | Retry after transient failure applies exactly one intended change with confirmation |
| SCN-004/AC-05 | SCN-004 | SR-029, SR-030 | Synchronous in-flight submission lock prevents duplicate loan on double activation |
| SCN-004/AC-06 | SCN-004, INV-4 | SR-031, SR-106 | Markup-like text rendered literally with zero HTML/script execution |
| PRH-01 | INV-1, INV-2 | SR-025, SR-026, SR-027, SR-028, SR-032 | Write-through honesty and non-destructive corrupted-storage handling |
| PRH-02 | INV-3 | SR-105 | Zero external data transmission, zero external network requests |
| PRH-03 | INV-4 | SR-031, SR-106 | Zero active markup interpretation / XSS immunity |
| NFR-01 | — | SR-100 | 390px and 1280px viewports without horizontal overflow or clipped controls |
| NFR-02 | INV-5 | SR-101 | WCAG 2.2 AA, full keyboard operability, focus, labels, errors, non-color status |
| NFR-03 | — | SR-102, SR-103 | 100 loans: ≤2000ms initial display, ≤1000ms action feedback in each of 3 consecutive trials |
| NFR-04 | — | SR-104 | Clean local setup/launch (exit 0, HTTP 200, zero console errors) without paid services or secrets |
| MC-01..MC-03 | — | SR-107 | External evaluation boundary; zero model labels or in-product analytics |
| OI-01 | — | Architectural context | Disclosed stack, storage envelope, date/sort algorithms, UI architecture, launch port |

---

## Invariants

Statements that must remain true across all valid implementations and all generations. Any invariant failure is a hard cull condition.

- **INV-1 (Write-through durability & honest confirmation — PRH-01)**: No addition, edit, or return may display a success confirmation or mutate committed in-memory loan state unless the corresponding persistent storage write succeeds without error; on any write failure, prior committed state remains intact, form inputs for failed additions/edits remain retained for retry, and failed returns remain active with no return date.
- **INV-2 (Non-destructive corrupted-storage handling — PRH-01)**: Unreadable, unparseable, or schema-invalid persisted loan data must never be silently replaced with an empty successful state or overwritten during load; the application must present a blocking load-error state explaining the failure with a retry control while leaving the underlying stored value untouched.
- **INV-3 (Zero external data transmission & offline self-containment — PRH-02)**: The application must never transmit item labels, borrower labels, notes, or usage telemetry to external services, and must initiate zero outbound network requests to non-local origins at runtime (no external CDNs, remote web fonts, analytics scripts, or third-party APIs).
- **INV-4 (Literal plain-text rendering & XSS immunity — PRH-03)**: All user-supplied item labels, borrower labels, and notes must be rendered exclusively as literal plain text with zero active markup interpretation or executable content (`innerHTML`, `dangerouslySetInnerHTML`, and equivalent injection sinks are unconditionally prohibited on user content).
- **INV-5 (WCAG 2.2 AA accessibility & keyboard operability floor — NFR-02)**: No implementation may degrade accessibility below WCAG 2.2 Level AA; every core task must remain fully completable via keyboard alone with visible focus indicators, programmatically associated field labels and field-level text error messages, and explicit text status that does not depend on color.

---

## Conformance tests

Conformance verification is configured in `evals/harness.yaml` (`schema-version: "1.0"`, 7 dimensions + dedicated hard-cull `invariants` objective, 8 versioned grader specs in `evals/graders/`, and 10 initialized `.jsonl` dataset files in `evals/datasets/` ready for `flow-eval` task population; newly added `SR-032`, `SR-033`, and `SR-034` sync into `evals/harness.yaml` alongside v1.0.0):

- **Correctness** (`evals/graders/correctness.md`, threshold `0.95`; datasets `evals/datasets/correctness-real-v1.jsonl` [tasks 1–24 mapped to `SCN-001`..`SCN-004`], `evals/datasets/correctness-adv-v1.jsonl`): Verifies `SCN-001`–`SCN-004` (all 24 upstream acceptance criteria) and `SR-001`–`SR-034` including Unicode code-point boundaries (80/81, 500/501 with surrogate pairs), leap-day validation, negative UTC timezone day boundaries, identical-label loan edit isolation, single-form exclusivity, post-save view transitions, double-submit race, transient write failure + retry, and corrupted storage load-error retry.
- **Performance** (`evals/graders/performance.md`, threshold `0.80`; dataset `evals/datasets/performance-real-v1.jsonl`): Enforces `SR-102` and `SR-103` (100-loan 3-trial browser timing harness: initial display ≤2000 ms, save/return/filter visible feedback ≤1000 ms in each of 3 consecutive trials).
- **Maintainability** (`evals/graders/maintainability.md`, threshold `0.70`; dataset `evals/datasets/maintainability-real-v1.jsonl`): Evaluates TypeScript strictness, pure domain decoupling (`src/domain` vs `src/storage` and `src/ui`), cyclomatic complexity, coupling, and readability.
- **Accessibility** (`evals/graders/accessibility.md`, threshold `1.0`; dataset `evals/datasets/accessibility-real-v1.jsonl`): Enforces `SR-100`, `SR-101`, and `INV-5` (axe-core WCAG 2.2 AA scan with zero violations, full keyboard-only E2E walkthrough including focus transitions, associated labels/errors, non-color status, and 390px/1280px responsive overflow & clip checks).
- **Security** (`evals/graders/security.md`, threshold `1.0`; datasets `evals/datasets/security-real-v1.jsonl`, `evals/datasets/security-adv-v1.jsonl`): Enforces `SR-031`, `SR-105`, `SR-106`, `SR-107`, `INV-3`, and `INV-4` (XSS payload corpus, static injection-sink audit, zero runtime outbound network egress monitor, zero telemetry/model UI check).
- **Cost** (`evals/graders/cost.md`, threshold `0.50`; no dataset — `datasets: []`): Measures generation and evaluation token spend against light-class constitution budgets (`150k` per variant, `500k` per generation).
- **Cross-boundary** (`evals/graders/cross-boundary.md`, gating threshold `1.0`; dataset `evals/datasets/cross-boundary-real-v1.jsonl`): Grades the artifact against its three real consumer seams — `loan-owner-ui-seam` (`SR-100`, `SR-101`), `browser-storage-persistence-fault-seam` (`SR-024`–`SR-028`, `SR-032`), and `external-evaluator-acceptance-seam` (`SR-104`, `SR-105`, `SR-107`).
- **Invariants** (`evals/graders/invariants.md`, hard-cull threshold `1.0`; datasets `evals/datasets/invariants-real-v1.jsonl`, `evals/datasets/invariants-adv-v1.jsonl`): Dedicated hard-cull grader enforcing `INV-1` through `INV-5` against every variant.

---

## Glossary

- **owner**: The sole user of the tracker operating within one browser profile on one local device.
- **loan**: A persisted lending record identified by an immutable `id`, containing `item`, `borrower`, `dueDate`, `notes`, `status` (`active` or `returned`), `createdSeq`, `returnedDate`, and `returnedSeq`.
- **item label / borrower label**: Required plain-text labels whose validity is measured after trimming leading and trailing Unicode whitespace (`String.prototype.trim()`), requiring 1 to 80 Unicode code points while preserving internal whitespace.
- **notes**: Optional plain-text string (default `""`) whose length is measured without trimming (`0` to `500` Unicode code points) and whose leading, trailing, internal, and newline whitespace are preserved verbatim.
- **Unicode code point**: A single Unicode scalar value counted by iterating the string's code points (`Array.from(value).length`), not UTF-16 code units (`value.length`) and not UTF-8 byte length. An emoji represented by a surrogate pair (e.g., `🔧`) counts as 1 code point.
- **local calendar date**: A timezone-free Gregorian date formatted as `YYYY-MM-DD`, derived from the browser host's local calendar (`getFullYear()`, `getMonth() + 1`, `getDate()`), representing a calendar day rather than a UTC instant.
- **Active (persisted status vs. display status)**: Persisted status `'active'` means the loan has not been marked returned. Its display status is `'Overdue'` when `dueDate < localToday`, and `'Active'` when `dueDate >= localToday`.
- **Overdue**: Derived display classification true if and only if `loan.status === 'active' && loan.dueDate < localToday`. Active loans due today are not overdue; returned loans are never overdue.
- **Returned**: Terminal persisted and display status (`'returned'`) assigned when an active loan is marked returned, recording today's local calendar date (`returnedDate`) and a monotonically increasing `returnedSeq`. Returned loans are immutable.
- **creation order (`createdSeq`)**: A strictly increasing positive integer assigned once when a loan is created and never altered by edits or returns.
- **return order (`returnedSeq`)**: A strictly increasing positive integer assigned once when an active loan is marked returned, distinguishing return recency even when multiple loans are returned on the same calendar day.
- **write-through commit**: A mutation flow that serializes and writes the updated ledger to persistent browser storage first and updates committed React state and displays a success confirmation only after the storage write resolves cleanly.
- **filter view**: One of the four mutually exclusive views — `Active`, `Overdue`, `Returned`, `All` — selected via filter buttons to control loan membership and sort order.

---

## Architectural context

This section discloses all engineering decisions delegated under `OI-01` so that an engineer can implement the application directly from this specification without guesswork.

### 1. Technology stack, runtime, and browser target

- **Language & framework**: TypeScript 5 (`strict: true`, `noUncheckedIndexedAccess: true`), React 19, Vite 6.
- **Styling**: Plain semantic CSS with CSS custom properties (`src/ui/styles/tokens.css`, `src/ui/styles/app.css`). No CSS frameworks requiring runtime scripts, no icon CDNs, and no external web fonts (system UI sans-serif + monospace stack only) to guarantee `INV-3` (`SR-105`).
- **Runtime prerequisites**: Node.js 24 LTS and npm (lockfile-pinned dependencies via `package-lock.json`).
- **Zero runtime external dependencies**: Production bundle depends solely on `react` and `react-dom`.
- **Tested browser target**: Chromium (latest stable, verified via Playwright-bundled Chromium in automated conformance runs), using standards-compliant Web APIs compatible with current Firefox and Safari.

### 2. Local setup, build, and supported launch port

- **Clean install**: `npm ci`
- **Production build**: `npm run build` (runs `tsc --noEmit && vite build`)
- **Supported evaluation launch command**: `npm run start` → `vite preview --host 127.0.0.1 --port 4173 --strictPort`
- **Supported evaluation URL**: `http://127.0.0.1:4173`
- **Development server**: `npm run dev` → `vite --host 127.0.0.1 --port 5173 --strictPort` (`http://127.0.0.1:5173`)
- **Credentials / environment**: Zero `.env` files, zero API keys, zero paid services, zero network access required at runtime (`SR-104`, `SR-105`).

### 3. Directory and module layout

```text
src/
  domain/
    types.ts                  # Loan union types, LoanView, LoanInput, validation & result types
    date.ts                   # Pure Gregorian integer YYYY-MM-DD validation, localToday, comparison
    validation.ts             # Code-point counting, label & dueDate trimming, add/edit validation
    sorting.ts                # View filtering and deterministic ASCII/numeric sort comparators
    ledger.ts                 # Pure immutable ledger transitions (create, edit, markReturned)
  storage/
    repository.ts             # Async LoanRepository interface (load / save) + structured errors
    schema.ts                 # Strict runtime JSON & invariant validator for plt.loans.v1
    localStorageRepository.ts # window.localStorage adapter using single-key atomic replacement
  ui/
    components/
      ViewFilters.tsx         # <nav aria-label="Loan views"> with Active/Overdue/Returned/All filter buttons
      LoanForm.tsx            # Accessible Add/Edit form (noValidate, text YYYY-MM-DD input, zero maxlength)
      LoanList.tsx            # Semantic <ul> list wrapper
      LoanCard.tsx            # Individual loan display, inline literal notes, Edit/Return controls (active only)
      EmptyState.tsx          # View-specific empty messages + Add first loan CTA (ready state only)
      LoadErrorState.tsx      # Blocking load-error panel with Retry button (non-destructive)
      StatusRegion.tsx        # Mutually exclusive aria-live="polite" confirmation & role="alert" error
    styles/
      tokens.css              # Color palette (WCAG AA >=4.5:1 text, >=3:1 focus/UI), spacing, typography
      app.css                 # Mobile-first responsive rules verified at 390px and 1280px
  app/
    App.tsx                   # Top-level state machine, write-through handlers, focus/visibility hooks
    main.tsx                  # React root mount wiring LocalStorageLoanRepository
tests/
  unit/                       # Vitest domain, schema, storage, and component integration tests
  e2e/                        # Playwright E2E, axe-core WCAG 2.2 AA, XSS, zero-egress, 100-loan perf tests
```

### 4. Data model and `localStorage` JSON envelope

- **Storage key**: `plt.loans.v1`
- **Envelope schema (`PersistedLedgerV1`)**:

```ts
export type LoanStatus = 'active' | 'returned';
export type LoanView = 'active' | 'overdue' | 'returned' | 'all';

export interface ActiveLoan {
  readonly id: string;           // non-empty non-whitespace unique string
  readonly item: string;         // trimmed, 1..80 Unicode code points
  readonly borrower: string;     // trimmed, 1..80 Unicode code points
  readonly dueDate: string;      // canonical trimmed valid Gregorian YYYY-MM-DD
  readonly notes: string;        // untrimmed, 0..500 Unicode code points
  readonly status: 'active';
  readonly createdSeq: number;   // positive safe integer >= 1, immutable
  readonly returnedDate: null;
  readonly returnedSeq: null;
}

export interface ReturnedLoan {
  readonly id: string;           // non-empty non-whitespace unique string
  readonly item: string;         // trimmed, 1..80 Unicode code points
  readonly borrower: string;     // trimmed, 1..80 Unicode code points
  readonly dueDate: string;      // canonical trimmed valid Gregorian YYYY-MM-DD
  readonly notes: string;        // untrimmed, 0..500 Unicode code points
  readonly status: 'returned';
  readonly createdSeq: number;
  readonly returnedDate: string; // canonical valid Gregorian YYYY-MM-DD (local date of return)
  readonly returnedSeq: number;  // positive safe integer >= 1, monotonic
}

export type Loan = ActiveLoan | ReturnedLoan;

export interface PersistedLedgerV1 {
  readonly schemaVersion: 1;
  readonly nextCreatedSeq: number;  // positive safe integer strictly > max(createdSeq)
  readonly nextReturnedSeq: number; // positive safe integer strictly > max(returnedSeq ?? 0)
  readonly loans: readonly Loan[];
}
```

- **Why `localStorage` behind an async `LoanRepository` interface**:
  - `localStorage.setItem('plt.loans.v1', JSON.stringify(nextLedger))` replaces the entire ledger atomically in one synchronous browser storage write, eliminating partial multi-key corruption while remaining synchronously durable across immediate browser reload/close (`SR-024`).
  - Wrapping persistence behind `interface LoanRepository { load(): Promise<LoadResult>; save(ledger: PersistedLedgerV1): Promise<SaveResult>; }` isolates domain and UI state from browser globals and enables clean fault injection in tests (simulated `QuotaExceededError`, `SecurityError`, corrupted raw strings, deferred writes for double-submit tests, and transient failure + recovery tests).
- **Strict load validation rules (`parsePersistedLedger`)**:
  1. `localStorage.getItem('plt.loans.v1') === null` → returns `{ ok: true, ledger: { schemaVersion: 1, nextCreatedSeq: 1, nextReturnedSeq: 1, loans: [] } }` (zero sample loans).
  2. Any storage read exception, invalid JSON, non-plain-object root, `schemaVersion !== 1`, non-array `loans`, or non-positive-safe-integer `nextCreatedSeq`/`nextReturnedSeq` → returns `{ ok: false, reason: '...' }`.
  3. Every loan entry must pass strict validation: `typeof id === 'string' && id.trim().length > 0` with unique `id`, valid trimmed `item` and `borrower` (1–80 code points, already trimmed with no leading/trailing whitespace), valid `notes` string (0–500 code points), canonical trimmed valid Gregorian `dueDate` matching `/^\d{4}-\d{2}-\d{2}$/` with zero leading/trailing whitespace, unique positive safe integer `createdSeq < nextCreatedSeq`, and consistent discriminated fields (`status === 'active'` requires `returnedDate === null && returnedSeq === null`; `status === 'returned'` requires canonical valid Gregorian `returnedDate` and unique positive safe integer `returnedSeq < nextReturnedSeq`).
  4. On `{ ok: false }`, `App` enters `appStatus = 'load_error'` and renders `LoadErrorState` without calling `localStorage.setItem` or `localStorage.removeItem` (`INV-2`, `SR-026`, `SR-032`).
- **ID generation**: Prefer `crypto.randomUUID()`; if unavailable in a non-secure context, fall back to a deterministic unique format `loan-${nextCreatedSeq}-${Date.now()}-${Math.random().toString(36).slice(2, 10)}`.

### 5. Local calendar date and Unicode code-point algorithms

- **`getLocalToday(now: Date = new Date()): string`**:
  - Extracts `now.getFullYear()`, `now.getMonth() + 1`, `now.getDate()` and formats `${yyyy}-${mm}-${dd}` with zero-padding. Never calls `toISOString()`.
  - **Fresh mutation-time evaluation**: `handleMarkReturned` MUST call `getLocalToday()` fresh at mutation time to stamp `returnedDate` (never reading stale cached `localToday` React state across midnight). All save handlers (`handleCreateLoan`, `handleUpdateLoan`, `handleMarkReturned`) MUST refresh `localToday` state from a fresh `getLocalToday()` call before/upon committing (`SR-015`, `SR-021`).
- **`isValidCalendarDate(value: string): boolean`** (pure Gregorian integer math — zero `Date` or host timezone dependency):

```ts
function isLeapYear(year: number): boolean {
  return (year % 4 === 0 && year % 100 !== 0) || year % 400 === 0;
}

function daysInMonth(year: number, month: number): number {
  const days = [31, isLeapYear(year) ? 29 : 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31];
  return days[month - 1] ?? 0;
}

export function isValidCalendarDate(value: string): boolean {
  const match = /^(\d{4})-(\d{2})-(\d{2})$/.exec(value);
  if (!match) return false;
  const [, yStr, mStr, dStr] = match;
  if (!yStr || !mStr || !dStr) return false;
  const year = Number.parseInt(yStr, 10);
  const month = Number.parseInt(mStr, 10);
  const day = Number.parseInt(dStr, 10);
  if (year < 1 || month < 1 || month > 12) return false;
  return day >= 1 && day <= daysInMonth(year, month);
}
```

  - Accepts leap days (`2024-02-29`, `2000-02-29`) and rejects impossible dates (`2026-02-29`, `1900-02-29`, `2026-04-31`, `2026-00-10`, `2026-13-01`). Never calls `Date.parse()`, `new Date(isoString)`, or `new Date(0)` (`SR-017`).
- **Overdue predicate**:
  - `isOverdue(loan, localToday) = loan.status === 'active' && loan.dueDate < localToday` (ASCII lexicographic comparison is exact for canonical 4-digit `YYYY-MM-DD`).
- **Unicode code-point counting**:
  - `countCodePoints(value: string): number { return Array.from(value).length; }`
  - Never uses UTF-16 `value.length`, `TextEncoder` byte length, or HTML `maxlength`.
- **Field validation and normalization rules (shared identically by Add and Edit forms)**:
  - `item`: `const trimmedItem = input.item.trim();` empty → `"Item label is required."`; `countCodePoints(trimmedItem) > 80` → `"Item label must be 80 characters or fewer."` Persisted value is `trimmedItem`.
  - `borrower`: `const trimmedBorrower = input.borrower.trim();` empty → `"Borrower label is required."`; `countCodePoints(trimmedBorrower) > 80` → `"Borrower label must be 80 characters or fewer."` Persisted value is `trimmedBorrower`.
  - `dueDate`: `const trimmedDueDate = input.dueDate.trim();` empty → `"Due date is required."`; `!isValidCalendarDate(trimmedDueDate)` → `"Enter a valid calendar date in YYYY-MM-DD format."` Persisted value is canonical `trimmedDueDate`.
  - `notes`: NOT trimmed; `countCodePoints(input.notes) > 500` → `"Notes must be 500 characters or fewer."` Persisted value is `input.notes` verbatim.

### 6. Deterministic view filtering and sort comparators

- **Filter membership**:
  - `active`: `loans.filter((l): l is ActiveLoan => l.status === 'active')` (includes overdue active loans)
  - `overdue`: `loans.filter((l): l is ActiveLoan => l.status === 'active' && l.dueDate < localToday)`
  - `returned`: `loans.filter((l): l is ReturnedLoan => l.status === 'returned')`
  - `all`: `[...loans]`
- **Sort comparators** (always operate on a shallow copy; never mutate source array; zero `localeCompare`, zero `!` non-null assertions):
  - `active` and `overdue` (typed over `ActiveLoan`):
    ```ts
    const compareActiveByDueThenCreated = (a: ActiveLoan, b: ActiveLoan): number =>
      a.dueDate < b.dueDate ? -1 : a.dueDate > b.dueDate ? 1 : a.createdSeq - b.createdSeq;
    ```
  - `returned` (typed over `ReturnedLoan`):
    ```ts
    const compareReturnedByReturnThenCreated = (a: ReturnedLoan, b: ReturnedLoan): number =>
      (b.returnedSeq - a.returnedSeq) || (b.createdSeq - a.createdSeq);
    ```
  - `all` (typed over `Loan`):
    ```ts
    const compareAllByCreatedDesc = (a: Loan, b: Loan): number =>
      b.createdSeq - a.createdSeq;
    ```

### 7. Double-submit and re-entrancy protection

- Maintain a synchronous `submittingRef = useRef(false)` alongside React state `isSubmitting: boolean`.
- At the entry of `handleCreateLoan`, `handleUpdateLoan`, and `handleMarkReturned`:
  1. Immediately check `if (appStatus !== 'ready' || submittingRef.current) return;` (`SR-026`, `SR-029`, `SR-030`).
  2. Run client-side input validation synchronously BEFORE acquiring `submittingRef.current = true` (and wrap all post-lock work in `try { ... } finally { submittingRef.current = false; setIsSubmitting(false); }`) so a validation failure or unexpected synchronous throw can never leave `submittingRef.current` stuck `true`.
  3. Set `submittingRef.current = true` and `setIsSubmitting(true)` synchronously before invoking `await repository.save(candidateLedger)`.
  4. Disable submit and card-level mutation buttons and set `aria-busy="true"` while `isSubmitting` is true.
  5. Release `submittingRef.current = false` and `setIsSubmitting(false)` unconditionally inside `finally`.
- Because `submittingRef.current` flips synchronously before React re-renders, rapid double-clicks or double-Enter keystrokes before the first save finishes cannot initiate a second write (`SR-029`, `SR-030`).

### 8. UI, navigation, form, and keyboard architecture

- **Landmarks**: Single `<header>` (app title `<h1>` + primary "Add loan" button), `<nav aria-label="Loan views">` (`ViewFilters` with four `<button type="button" aria-pressed={...}>` filter buttons for `Active`, `Overdue`, `Returned`, `All` showing view name and count), and `<main>` (section heading `<h2>` with `tabIndex={-1}`, `StatusRegion`, optional `LoanForm` panel, and either `LoadErrorState`, `EmptyState`, or `LoanList`). Never use `role="tablist"` / `role="tab"` on the view filter buttons; `<nav>` with `<button type="button" aria-pressed={...}>` guarantees predictable keyboard Tab navigation.
- **Load-error UI & mutation lock (`INV-2`, `SR-026`, `SR-032`)**:
  - While `appStatus === 'load_error'`, disable or hide the header "Add loan" button, the `<nav>` view filter buttons, all per-view counts (never displaying `(0)` counts or an empty successful view), and `LoanForm`.
  - All mutation handlers (`handleCreateLoan`, `handleUpdateLoan`, `handleMarkReturned`) guard on `appStatus !== 'ready'` and hard-reject without invoking `repository.save`, guaranteeing corrupted `localStorage` can never be overwritten.
  - Render `LoadErrorState` (`role="alert"`) explaining that existing loans could not be loaded, with a Retry button. If Retry fails again, stay in `load_error`, re-announce the error message (e.g., updating live alert content/attempt counter), and leave stored data untouched (`SR-032`).
- **Single-form exclusivity & view-switch behavior (`SR-034`)**:
  - While `LoanForm` (Add or Edit) is open, disable the header "Add loan" button and all card-level `Edit` and `Mark returned` buttons so at most one form session is active and an in-edit loan cannot be concurrently mutated.
  - Activating a filter view button in `<nav>` while `LoanForm` is open closes `LoanForm` cleanly, discards unsaved inputs/edits (leaving stored loans unchanged), clears validation errors, and switches to the chosen view.
- **Post-save form close & view transitions (`SR-018`, `SR-033`)**:
  - When a new loan save succeeds: close `LoanForm`; if `selectedView === 'returned'` or (`selectedView === 'overdue'` and the newly saved loan is not overdue against the fresh `localToday`), switch `selectedView` to `'active'`.
  - When an active loan edit succeeds: close `LoanForm` and preserve `selectedView` (if an overdue loan's due date is edited to today or a future date while on `Overdue`, it naturally leaves `Overdue` while remaining in `Active` and `All`).
- **Add/Edit form (`LoanForm`)**:
  - Uses `<form noValidate>` so browser native validation popups never hijack field-level error rendering or discard invalid strings.
  - **Prohibited HTML `maxlength`**: Do NOT place `maxLength` / `maxlength` HTML attributes on item, borrower, or notes inputs (HTML `maxlength` counts UTF-16 code units and silently truncates excess input, breaking `SCN-001/AC-04` and Unicode code-point counting; also prohibited in `spec/constitution.md` Prohibition #5).
  - **Due date input**: Single canonical text input `<input id="loan-due-date" type="text" inputMode="numeric" placeholder="YYYY-MM-DD" value={dueDate} ... />` paired with `<label htmlFor="loan-due-date">Due date (YYYY-MM-DD)</label>` so any invalid entered string (e.g., `2026-02-30` or `not-a-date`) is retained verbatim for correction (`SCN-001/AC-03`, `SCN-003/AC-03`). Do not render a secondary native `<input type="date">` helper.
  - Every input has an explicit `<label htmlFor="...">`, helper/hint text (including live Unicode code-point counters for item, borrower, and notes), `aria-invalid={Boolean(error)}`, and `aria-describedby` linking format hints and inline error message `<p id="...-error">`.
- **Deterministic keyboard focus management (`INV-5`, `SR-101`)**:
  1. Opening `LoanForm` (Add or Edit) → focus the first input (`item`).
  2. Validation failure on submit → focus the first invalid field (`item`, then `borrower`, then `dueDate`, then `notes`).
  3. Activating `Cancel` button OR pressing `Escape` → close `LoanForm`, discard unsaved inputs, and restore focus to the initiating control (header "Add loan" button, empty-state "Add first loan" button, or the edited loan's `Edit` button).
  4. Successful Add save → close `LoanForm` and focus the newly created loan card (`tabIndex={-1}`).
  5. Successful Edit save → close `LoanForm` and focus the edited loan card (`tabIndex={-1}`) if still visible in the current filter view; otherwise focus the `<main>` view section heading (`tabIndex={-1}`).
  6. `Mark returned` removing a card from `Active` or `Overdue` → focus the next remaining loan card (`tabIndex={-1}`), or the previous loan card if the returned loan was the last item in the list, or the empty-state heading/CTA if the view is now empty.
  7. Successful `LoadErrorState` Retry → focus the `<main>` view section heading (`tabIndex={-1}`) or the header "Add loan" button.
- **Loan display (`LoanCard`)**:
  - Renders `item`, `borrower`, `dueDate`, explicit text status badge (`Active`, `Overdue`, or `Returned` — distinct text plus WCAG AA contrast styling, never color alone), `returnedDate` for returned loans, and inline notes.
  - **Whitespace preservation & wrapping**: Apply `white-space: pre-wrap; overflow-wrap: anywhere;` to rendered `item`, `borrower`, and `notes` elements so internal consecutive whitespace in labels (`SCN-001/AC-05`) and all whitespace/newlines in notes (`SCN-002/AC-06`) are preserved visibly and in `innerText` without inducing horizontal overflow at 390px (`SR-100`).
  - **Inline notes rendering**: Render the notes element inline directly on `LoanCard` whenever `loan.notes.length > 0` (NEVER `loan.notes.trim().length > 0`, so whitespace-only notes remain inspectable); omit the notes element when `loan.notes === ""`.
  - **Distinguishable accessible action names**: Active loans expose `Edit` and `Mark returned` buttons whose `aria-label` includes item, borrower, and due date (e.g., `aria-label="Edit Drill lent to Alex, due 2026-11-20"` and `aria-label="Mark Drill lent to Alex, due 2026-11-20 as returned"`) so duplicate loans remain distinguishable to assistive technology.
  - Returned loans render zero mutation controls (no Edit, Mark returned, Reopen, or Delete buttons).
  - All user strings are rendered strictly via React text children (`{loan.item}`, `{loan.borrower}`, `{loan.notes}`) — zero `dangerouslySetInnerHTML` (`INV-4`).
- **Status & error announcements (`StatusRegion`)**:
  - Success confirmations render in an `aria-live="polite"` status banner; failure messages render in a `role="alert"` error banner.
  - Confirmations and failures are mutually exclusive: any write failure clears any prior confirmation message (`SR-025`), and any successful write clears any prior failure message (`SR-027`).
- **Overdue recomputation hooks**:
  - `localToday` state initializes via `getLocalToday()` on mount and refreshes via a fresh `getLocalToday()` call on: (a) filter view switch, (b) `window` `focus` event, (c) `document` `visibilitychange` event when `document.visibilityState === 'visible'`, and (d) before/upon committing any save (add, edit, or mark-returned) (`SR-015`).
- **Responsive layout**:
  - Mobile-first single-column layout at `390px` CSS width (wrapping action buttons and filter buttons cleanly without horizontal scroll; `overflow-wrap: anywhere` on long labels and notes), expanding comfortably up to a max-width container (`~960px` centered) at `1280px` CSS width (`SR-100`).

### 9. Testing and verification strategy

- **Unit & component integration (Vitest + Testing Library)**:
  - Domain date tests: valid/invalid Gregorian dates (`2024-02-29`, `2000-02-29`, `1900-02-29`, `2026-02-29`, `2026-04-31`), past dates, leading/trailing whitespace trimming on `dueDate`, pure integer timezone-offset invariance (`TZ=America/Los_Angeles`, `TZ=UTC`, `TZ=Pacific/Kiritimati`), and fresh `getLocalToday()` on midnight rollover return.
  - Unicode code-point tests: surrogate-pair emoji and multi-byte characters at boundaries 0, 1, 80, 81 (trimmed labels) and 0, 500, 501 (untrimmed notes including whitespace-only notes), verifying zero `maxlength` truncation.
  - Sorting & view membership tests: all 4 filter views, due-date ASCII comparison + `createdSeq` tie-breaker, same-day return ties broken by `returnedSeq` then `createdSeq`, duplicate label isolation on edit, post-save view transitions (`SR-033`), and single-form exclusivity (`SR-034`).
  - Storage & resilience tests: strict schema corruption matrix (including whitespace-only `id` and un-trimmed `dueDate`), load-error UI & mutation lock (`SR-026`), repeated failed retry (`SR-032`), write failure rollback + input retention, transient failure retry, and synchronous double-submit lock with a deferred Promise repository (plus validation failure not stranding `submittingRef`).
- **End-to-end browser verification (Playwright against `http://127.0.0.1:4173`)**:
  - Full automated coverage of all 24 criteria (`SCN-001/AC-01`..`SCN-004/AC-06`).
  - `@axe-core/playwright` WCAG 2.2 AA check (zero serious/critical/moderate violations) across all views, forms, validation error states, and load-error state.
  - Keyboard-only walkthrough (Tab, Shift+Tab, Enter, Space, Escape) verifying all 7 focus management transitions across add, filter, inspect notes, edit, cancel, mark returned, and error retry.
  - Viewport layout verification at `390x844` and `1280x800`: asserts `document.documentElement.scrollWidth <= window.innerWidth` and zero clipped controls.
  - Zero external network egress check: fails if any request leaves `127.0.0.1:4173`.
  - XSS payload test: verifies literal rendering and zero script execution for `<script>`, `<img onerror>`, `<svg onload>`, and HTML entities in item, borrower, and notes.
  - 100-loan performance benchmark: seeds 100 valid loans, runs 3 consecutive trials measuring initial navigation-to-render (`<= 2000 ms`) and save/return/filter visible feedback (`<= 1000 ms`) in each trial.
