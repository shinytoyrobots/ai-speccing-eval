---
version: "0.1.0"
status: active
last-amended: "2026-11-28"
amendments-pending: 0
effort: lending-tracker
source-product-spec: "product-spec/spec.md (revision 1, generated 2026-11-25)"
mapping-pending: false
---

# Specification — Lending tracker

## Purpose

A single-owner, browser-local web app for recording possessions lent to other people, seeing which loans are outstanding or overdue, correcting active loans, and keeping a reliable return history across visits. The owner should be able to tell who has each outstanding item, when it is due, and which items have come back, without searching messages or relying on memory. This document is the complete technical specification: a builder implements from it alone. It is derived from the product spec (revision 1); the product's acceptance-criterion IDs (`SCN-00N/AC-NN`) are preserved verbatim because external evaluation scores against them. The product spec references an `evaluation.md`. That file does not exist, so nothing here depends on it.

## Scope

**In scope**
- One owner, one browser profile, one device, served locally.
- Add a loan; list and filter loans (Active, Overdue, Returned, All); view loan details including notes; edit an active loan; mark an active loan returned.
- Durable persistence of acknowledged changes across reload and browser restart in the same profile.
- Explicit failure handling when saving is unavailable or stored data is unreadable.
- Empty initial state with no sample loans.

**Out of scope** (verbatim from the product spec): accounts, borrower access, sharing, cloud sync, reminders, email, lending payments, item inventory, search, deleting loans, reopening returned loans, editing returned history, backdated return entry, import/export, multiple simultaneous tabs, and recovery after browser data is deliberately cleared. No external service credentials are required.

**Explicitly unspecified:** behavior when the app is open in more than one tab at once. No `storage`-event handling is required, and none shall be added.

**Not product features:** the evaluator procedures in Appendix A (fault injection, fixture loading, clock changes). There shall be no in-app debug toggle, URL parameter or storage flag for any of them (SR-118).

---

## Behavioral scenarios (primary)

The test location for every acceptance criterion is `tests/e2e/scn-00N.spec.ts`. Each test title is prefixed with the AC ID, e.g. `test('SCN-002/AC-01 …')`. Each criterion's *Pass* clause is the measurable check.

### SCN-001: Record a loan
**Given** the owner has lent an item and the tracker is open in the ready state
**When** they enter the item, borrower, due date and optional notes and save
**Then** the system shall durably store exactly one new Active loan, confirm success, and show it in the Active view

**Acceptance criteria:**
- **SCN-001/AC-01**: Given there are no loans, when the owner opens the tracker, then the owner sees an empty Active view and a way to add the first loan. *Pass:* with the storage key absent, the "Active (0)" button has `aria-pressed="true"`, the text "No active loans. Add a loan to start tracking." is visible, an enabled button named "Add loan" is present, and there are zero loan rows.
- **SCN-001/AC-02**: Given valid item and borrower labels and a valid due date, when the owner saves a new loan with optional notes, then exactly one Active loan appears with those details and confirmation of success. *Pass:* after Save, the role="status" region contains "Loan saved.", the Active view shows exactly one new row with the entered item, borrower, due date (`<time dateTime>` equals the input) and status "Active" or "Overdue" per SR-012, and the detail screen shows the entered notes.
- **SCN-001/AC-03**: Given a required label is empty or contains only whitespace or the due date is missing or invalid, when the owner attempts to save, then the owner sees the relevant field errors without a new loan and retains the entered values for correction. *Pass:* for each of item = "", item = "   ", borrower = " \t ", due date empty, and due date incomplete (a partial keyboard entry, giving input value ""): the form stays open, the field's error text (T7) is visible and referenced by that field's `aria-describedby`, the field has `aria-invalid="true"` and receives focus (first invalid field), all other entered values are unchanged, the storage value is byte-identical to its value before the attempt, and no status confirmation appears.
- **SCN-001/AC-04**: Given an item or borrower label exceeds 80 Unicode characters or notes exceed 500 Unicode characters, when the owner attempts to save, then the owner sees the relevant field errors and no new loan. *Pass:* an item of 81 code points (including one case of 41 astral emoji, which is 82 code points and 164 UTF-16 units), a borrower of 81 code points, and notes of 501 code points each produce their T7 message and leave storage unchanged. Boundary values of exactly 80 and 500 code points save successfully.
- **SCN-001/AC-05**: Given valid labels have leading or trailing whitespace, when the owner saves the loan, then the displayed labels omit that whitespace while retaining internal whitespace and notes as entered. *Pass:* item `"  Cordless  drill  "` displays and stores as `"Cordless  drill"` (two internal spaces preserved and visible), and notes `"  line one\n\n  line two  "` appear in the detail screen with `textContent` exactly equal to the entered string.
- **SCN-001/AC-06**: Given valid details match an existing loan and include a past due date, when the owner deliberately saves another loan, then the owner sees a separate overdue loan without changes to the existing loan. *Pass:* starting with one stored loan (item "Drill", borrower "Alex", due yesterday), saving an identical loan gives two rows, both labeled "Overdue", with distinct `id` and `seq`. The first loan's serialized object in storage is byte-identical to its value before the save.
- **SCN-001/AC-07**: Given the owner has entered a new loan, when the owner cancels before saving, then no loan is added. *Pass:* after filling every field and activating Cancel (and separately pressing Escape), the list screen shows the same rows as before and the storage value is unchanged (or still absent).

**Derived requirements:** SR-001, SR-002, SR-003, SR-004, SR-005, SR-006, SR-007, SR-008, SR-009, SR-010, SR-017, SR-019
**Covered by:** `evals/datasets/correctness-real-v1.jsonl` (task ids SCN-001/AC-01 … SCN-001/AC-07); locally `tests/e2e/scn-001.spec.ts`

### SCN-002: Identify outstanding and overdue items
**Given** loans exist with various due dates and statuses
**When** the owner opens the tracker or selects a view
**Then** the system shall show exactly the loans belonging to that view, in the specified order, each with a text status where Overdue means "active and due before today's local date"

**Acceptance criteria:**
- **SCN-002/AC-01**: Given active loans due yesterday, today and tomorrow, when the owner opens Active, then all three appear in due-date order and only yesterday's loan is labeled Overdue. *Pass:* with the clock fixed at local 2026-03-10T08:00 and browser `timezoneId: 'Pacific/Kiritimati'` (UTC+14, so UTC is still 2026-03-09), loans due 2026-03-09, 2026-03-10 and 2026-03-11 appear in that order with statuses "Overdue", "Active", "Active".
- **SCN-002/AC-02**: Given active and returned loans with past due dates, when the owner selects Overdue, then only the active past-due loans appear. *Pass:* given 2 active past-due loans, 1 active loan due today, 1 active future loan and 2 returned past-due loans, the Overdue view shows exactly the 2 active past-due rows and its button reads "Overdue (2)".
- **SCN-002/AC-03**: Given active and returned loans, when the owner selects Active, Returned or All, then the owner sees exactly the matching loans in the specified order with their item, borrower, due date and text status. *Pass:* for a seeded document, each view's rows match SR-014 membership and SR-015 order exactly (compared by item label sequence), and every row shows item, borrower, due date and status text. Returned rows also show the return date.
- **SCN-002/AC-04**: Given no loans match a selected view, when the owner selects that view, then the owner sees an empty-state message specific to the view. *Pass:* each of the four views, when empty, shows exactly its T9 empty-state text and no rows.
- **SCN-002/AC-05**: Given an active loan was due on the previous local calendar day, when the owner reopens or returns focus to the tracker after the day changes, then the loan appears overdue without its due date changing. *Pass:* a loan due 2026-03-10 shows "Active" with the clock at 2026-03-10T23:00 local. After the clock is advanced to 2026-03-11T00:30 local (no reload) and a `focus` event is dispatched on `window`, it shows "Overdue". The same holds via `visibilitychange` → visible and via reload. Its `<time dateTime>` stays "2026-03-10", and its stored `dueDate` is unchanged.
- **SCN-002/AC-06**: Given a loan contains notes, when the owner inspects that loan, then the owner can read the full notes as literal text. *Pass:* notes of 500 code points containing newlines and `<b>x</b>` appear in full on the detail screen, with `textContent` equal to the stored notes and no `<b>` element created. The list row shows the "Has notes" marker.

**Derived requirements:** SR-011, SR-012, SR-013, SR-014, SR-015, SR-016, SR-018, SR-019, SR-020, SR-021, SR-038
**Covered by:** `evals/datasets/correctness-real-v1.jsonl` (task ids SCN-002/AC-01 … SCN-002/AC-06); locally `tests/e2e/scn-002.spec.ts`

### SCN-003: Correct a loan and record its return
**Given** an active loan exists
**When** the owner edits it or marks it returned
**Then** the system shall update only that loan, durably, and show the result on its detail screen; returned loans become read-only

**Acceptance criteria:**
- **SCN-003/AC-01**: Given an active loan, when the owner saves valid changes to its item, borrower, notes or due date, then that loan shows the new values and recalculated overdue status while every other loan remains unchanged. *Pass:* with two identical active loans A and B (future due date), editing A's due date to yesterday and its item, borrower and notes shows "Changes saved." and A's detail shows the new values with status "Overdue". B's serialized object in storage is byte-identical to its value before the edit, and A keeps its `id` and `seq`.
- **SCN-003/AC-02**: Given the owner is editing an active loan, when the owner cancels the edit, then the original loan remains unchanged. *Pass:* after changing every field and activating Cancel (and separately pressing Escape), the detail screen shows the original values and storage is byte-identical to its value before the edit.
- **SCN-003/AC-03**: Given the owner enters an invalid edit, when the owner attempts to save, then the original loan remains unchanged and the owner sees the same validation errors required for new loans while retaining the entered edits. *Pass:* the same inputs as SCN-001/AC-03 and AC-04, applied in the edit form, produce identical messages, `aria-invalid` and focus behavior, the edit form keeps the entered values, and storage is unchanged.
- **SCN-003/AC-04**: Given an active loan, when the owner marks it returned, then it leaves Active and Overdue and appears in Returned and All with its original details and today's local return date. *Pass:* for an overdue loan, Mark returned → "Mark returned today (…)" gives "Marked returned." and the status "Returned". The loan is absent from Active and Overdue (counts decrease by 1), present in Returned and All with unchanged item, borrower, due date and notes, and its `returnedOn` equals the local date (verified under `timezoneId: 'Pacific/Kiritimati'` as in SCN-002/AC-01).
- **SCN-003/AC-05**: Given a loan is returned, when the owner inspects it, then the owner can read its details and return date but cannot edit, return again or reopen it. *Pass:* the returned loan's detail screen shows all fields and the return date, and contains no button named "Edit", "Mark returned", "Reopen" or any other control that modifies the loan. The only button on the screen is "Back to list".

**Derived requirements:** SR-005, SR-006, SR-007, SR-008, SR-010, SR-013, SR-022, SR-023, SR-024, SR-025, SR-026, SR-027, SR-028
**Covered by:** `evals/datasets/correctness-real-v1.jsonl` (task ids SCN-003/AC-01 … SCN-003/AC-05); locally `tests/e2e/scn-003.spec.ts`

### SCN-004: Trust information across visits and failures
**Given** the owner relies on success confirmations
**When** the owner reloads, reopens, or a save or load fails
**Then** the system shall show success only for changes that are durably written and verified, never present unreadable data as empty, never overwrite it, and render user text literally

**Acceptance criteria:**
- **SCN-004/AC-01**: Given additions, edits and returns have received success confirmations, when the owner reloads or closes and reopens the browser in the same profile, then all acknowledged details and statuses remain available and Active is the initial view. *Pass:* after an add, an edit and a return each confirmed, and after selecting the Returned view, both `page.reload()` and closing and relaunching a Playwright persistent context on the same `userDataDir` show identical loans in every view, with the Active button `aria-pressed="true"` on load.
- **SCN-004/AC-02**: Given a change cannot be retained because saving is unavailable, when the owner attempts an addition, edit or return, then the owner sees a failure message without success confirmation while the last acknowledged loan information remains unchanged and entered additions or edits remain available for retry and a failed return remains active with no return date. *Pass:* with `Storage.prototype.setItem` patched to throw (Appendix A.1), each of add, edit and return shows the T11 failure alert and no status confirmation, and storage stays byte-identical. The add and edit forms stay open with all entered values, and the returned-attempt loan still shows status "Active"/"Overdue", no return date, and remains in the Active view.
- **SCN-004/AC-03**: Given existing loan information cannot be read, when the owner opens the tracker, then the owner sees an error explaining that loans could not be loaded rather than an empty successful state or overwritten loan information. *Pass:* for stored values `{not json`, `{"schemaVersion":2,"nextSeq":1,"loans":[]}`, and a v1 document containing a loan with `dueDate: "2026-02-30"`, the role="alert" load-error message is shown with no loan list, no empty-state text and no view switcher, and "Add loan" is disabled. After the owner interacts with the page and reloads, the stored value is byte-identical to the seeded value.
- **SCN-004/AC-04**: Given an addition, edit or return failed and saving is available again, when the owner retries the intended change using the retained inputs or the still-active loan, then exactly one intended change appears with success confirmation. *Pass:* after each AC-02 failure, `setItem` is restored without reloading (Appendix A.1). Activating Save in the still-open form (or "Mark returned today (…)" again) shows the corresponding confirmation, and storage then contains exactly one added loan, the single intended edit, or the single return, with `nextSeq` advanced by exactly 1.
- **SCN-004/AC-05**: Given a valid new loan is ready, when the owner activates save twice before the first save finishes, then at most one new loan appears for that submission. *Pass:* in e2e, double-clicking Save and pressing Enter twice rapidly each add at most one loan. In the component test `tests/unit/loan-form.test.tsx`, with `onSubmit` returning a never-resolving promise, two activations call it exactly once and the Save button has `disabled` and `aria-disabled="true"`.
- **SCN-004/AC-06**: Given item or borrower labels contain markup-like text, when the owner saves and views the loan, then those labels appear literally without executing or rendering the text as markup. *Pass:* item `<img src=x onerror=alert(1)>` and borrower `<script>alert(2)</script><b>Bo</b>` display as exactly those characters in the list and detail. No `dialog` event fires, no `img`/`script`/`b` element is created inside `main`, and no request is made for `x`.

**Derived requirements:** SR-017, SR-029, SR-030, SR-031, SR-032, SR-033, SR-034, SR-035, SR-036, SR-037, SR-038
**Covered by:** `evals/datasets/correctness-real-v1.jsonl` (task ids SCN-004/AC-01 … SCN-004/AC-06); locally `tests/e2e/scn-004.spec.ts`

---

## Requirements (derived)

"The system" is the lending-tracker web app as served by `npm run preview`. Sections T1–T16 are in "Technical design (binding)".

### Functional requirements

**Recording (SCN-001)**
- SR-001: When the system starts and `localStorage.getItem('lending-tracker:v1')` returns `null`, the system shall enter the ready state with an empty document `{schemaVersion:1,nextSeq:1,loans:[]}` and show the Active view with its empty state, which contains the enabled "Add loan" button.   # ← SCN-001/AC-01
- SR-002: While the list screen is shown in the ready state, the system shall render exactly one enabled button named "Add loan" that opens the add form with all fields empty.   # ← SCN-001/AC-01, AC-02
- SR-003: When the owner submits the add form with input that passes validation and the save is verified, the system shall append exactly one loan built by `addLoan` (T4) with `status 'active'`, `seq = nextSeq`, trimmed item and borrower, notes exactly as entered, and shall increment `nextSeq` by 1.   # ← SCN-001/AC-02, AC-05, AC-06
- SR-004: When an add save is verified, the system shall close the add form, show the list screen in the Active view, and announce "Loan saved." in the status region.   # ← SCN-001/AC-02
- SR-005: The system shall accept an item or borrower value only if its `String.prototype.trim()` result has 1–80 code points (`Array.from(s).length`), and shall otherwise show the T7 message for that field.   # ← SCN-001/AC-03, AC-04, AC-05; SCN-003/AC-03
- SR-006: The system shall accept notes only if the untrimmed value has at most 500 code points, store them unmodified (`""` when empty), and otherwise show "Notes must be 500 characters or fewer."   # ← SCN-001/AC-04, AC-05
- SR-007: The system shall accept a due date only if it matches `/^\d{4}-\d{2}-\d{2}$/` and names a real Gregorian calendar day (any past, present or future day), and shall otherwise show "Enter a valid due date."   # ← SCN-001/AC-03, AC-06
- SR-008: If the owner submits the add or edit form and any field fails validation, then the system shall make no storage write, keep the form open with all entered values, show each failing field's message as text below it referenced by `aria-describedby`, set `aria-invalid="true"` only on failing fields, and focus the first failing field in the order Item, Borrower, Due date, Notes.   # ← SCN-001/AC-03, AC-04; SCN-003/AC-03
- SR-009: The system shall not reject, merge or de-duplicate a loan whose fields equal those of an existing loan, and a verified add shall leave every existing loan's serialized value unchanged.   # ← SCN-001/AC-06
- SR-010: When the owner activates Cancel or presses Escape inside the add or edit form, the system shall discard the entered values without any storage call and return to the list screen (add) or to the unchanged loan's detail screen (edit).   # ← SCN-001/AC-07; SCN-003/AC-02

**Viewing (SCN-002)**
- SR-011: The system shall compute "today" as `YYYY-MM-DD` from the local `getFullYear()`, `getMonth()+1` and `getDate()` of the current `Date`, zero-padded, and shall never derive calendar dates from `toISOString()` or UTC getters.   # ← SCN-002/AC-01, AC-05; SCN-003/AC-04
- SR-012: The system shall display each loan's status as the text "Returned" when `status === 'returned'`, "Overdue" when `status === 'active'` and `dueDate < today` (string comparison), and "Active" otherwise, and shall never store overdue state.   # ← SCN-002/AC-01, AC-02, AC-05
- SR-013: When the app mounts, `window` fires `focus`, `document` fires `visibilitychange` with `visibilityState === 'visible'`, the owner selects a view, or a save is verified, the system shall recompute today and re-derive all statuses, view membership and counts without changing any stored `dueDate`.   # ← SCN-002/AC-05; SCN-003/AC-01
- SR-014: The system shall include in the Active view every loan with status active, in Overdue every active loan with `dueDate < today`, in Returned every loan with status returned, and in All every loan.   # ← SCN-002/AC-02, AC-03; SCN-003/AC-04
- SR-015: The system shall order the Active and Overdue views by `dueDate` ascending then `seq` ascending, Returned by `returnSeq` descending then `seq` descending, and All by `seq` descending.   # ← SCN-002/AC-01, AC-03
- SR-016: The system shall present the views as a group of four `<button aria-pressed>` elements labeled "Active (n)", "Overdue (n)", "Returned (n)" and "All (n)", where n is the current number of loans in that view.   # ← SCN-002/AC-02, AC-03
- SR-017: When the system starts, the system shall show the Active view regardless of any view selected in a previous session, and shall not persist the selected view in the URL, hash or any storage.   # ← SCN-004/AC-01; SCN-001/AC-01
- SR-018: The system shall render each loan in the list as a list item showing item, borrower, due date, status text, the return date for returned loans, the text "Has notes" when notes are non-empty, and a "View details" button whose accessible name includes the item and borrower.   # ← SCN-002/AC-01, AC-03, AC-06; SCN-003/AC-04
- SR-019: While the selected view contains no loans, the system shall show that view's T9 empty-state text in place of the list.   # ← SCN-002/AC-04; SCN-001/AC-01
- SR-020: When the owner activates "View details", the system shall show the detail screen for that loan with item, borrower, due date, status, return date (if returned), and the full notes (or "No notes").   # ← SCN-002/AC-06; SCN-003/AC-05
- SR-021: The system shall display every date using `Intl.DateTimeFormat(undefined, {dateStyle:'medium'})` applied to `new Date(y, m-1, d)` built from the ISO parts, inside a `<time>` element whose `dateTime` attribute is the ISO date.   # ← SCN-002/AC-01, AC-03, AC-05; SCN-003/AC-04

**Editing and returning (SCN-003)**
- SR-022: While the detail screen shows an active loan, the system shall render the buttons "Edit" and "Mark returned".   # ← SCN-003/AC-01, AC-04
- SR-023: When the owner activates "Edit", the system shall open the loan form prefilled with the loan's stored item, borrower, due date and notes.   # ← SCN-003/AC-01, AC-02, AC-03
- SR-024: When the owner submits a valid edit and the save is verified, the system shall replace only that loan's `item`, `borrower`, `notes` and `dueDate` (normalized per SR-005/SR-006). It shall keep its `id`, `seq`, `status`, `returnedOn`, `returnSeq`, the document's `nextSeq`, and every other loan unchanged, and show the loan's detail screen with "Changes saved."   # ← SCN-003/AC-01
- SR-025: When the owner activates "Mark returned", the system shall show an inline confirmation with the buttons "Mark returned today ({formatted today})" and "Cancel", where Cancel hides the confirmation without any storage call.   # ← SCN-003/AC-04
- SR-026: When the owner confirms the return and the save is verified, the system shall set that loan's `status` to `'returned'`, `returnedOn` to today (recomputed at confirmation), and `returnSeq` to `nextSeq`, increment `nextSeq` by 1, leave all other fields unchanged, and show its detail screen with "Marked returned."   # ← SCN-003/AC-04
- SR-027: While the detail screen shows a returned loan, the system shall show its status "Returned" and its return date and shall render no Edit, Mark returned, reopen or other modifying control.   # ← SCN-003/AC-05
- SR-028: If `editLoan` or `markReturned` is called for an id that is absent or whose status is `'returned'`, then the domain function shall throw and no save shall be attempted.   # ← SCN-003/AC-05

**Persistence and trust (SCN-004)**
- SR-029: The system shall persist all loans as one JSON document `{"schemaVersion":1,"nextSeq":number,"loans":Loan[]}` under the localStorage key `lending-tracker:v1`, serialized with `JSON.stringify` and no other storage keys.   # ← SCN-004/AC-01
- SR-030: When the system starts and the stored value passes `parseDocument` (T5), the system shall enter the ready state with exactly the stored loans.   # ← SCN-004/AC-01
- SR-031: If at startup `getItem` throws, `JSON.parse` fails, `schemaVersion !== 1`, or any T5 structural check fails, then the system shall enter the load-error state. It shall show the T11 load-error alert and render no loan list, no empty-state text and no view switcher, with "Add loan" disabled. It shall load no partial data.   # ← SCN-004/AC-03
- SR-032: While in the load-error state, the system shall not call `setItem`, `removeItem` or `clear` on any Storage object for the rest of the page session.   # ← SCN-004/AC-03
- SR-033: When the owner commits an add, edit or return, the system shall build the complete next document from the current acknowledged state, serialize it, call `window.localStorage.setItem(key, json)` resolved at call time, and treat the save as verified only if `window.localStorage.getItem(key) === json` immediately afterwards.   # ← SCN-004/AC-01, AC-02
- SR-034: When a save is verified, the system shall replace the in-memory acknowledged state with the written document, clear any save-failure alert, and announce the T11 confirmation for that action.   # ← SCN-004/AC-01, AC-02
- SR-035: If `setItem` or the verification `getItem` throws or the read-back differs, then the system shall leave the in-memory acknowledged state unchanged and show the T11 save-failure alert without any confirmation. It shall keep an add or edit form open with all entered values, and a loan whose return failed stays active with no return date and its return confirmation open.   # ← SCN-004/AC-02
- SR-036: When the owner resubmits after a failed save, the system shall perform one fresh save built from the current acknowledged state and the current input, with no automatic retry, queued write or replay of the failed attempt.   # ← SCN-004/AC-04
- SR-037: While a save from a form or the return confirmation is in flight, the system shall ignore further activations of that submit control, mark it `disabled` and `aria-disabled="true"`, and on success close the form so that form instance cannot submit again.   # ← SCN-004/AC-05
- SR-038: The system shall render item, borrower and notes only as React text nodes (or as `aria-label` attribute values), so markup-like text appears literally and is never parsed or executed.   # ← SCN-004/AC-06; SCN-002/AC-06

### Non-functional requirements

- SR-100: The system shall show no horizontal page scrolling (`document.documentElement.scrollWidth <= window.innerWidth`) and no control extending beyond the viewport on any screen at viewport widths of 390 and 1280 CSS px, including with 80-code-point unbroken labels and validation errors shown.   # NFR-01
- SR-101: The system shall style item, borrower and notes text with `white-space: pre-wrap; overflow-wrap: anywhere;`.   # NFR-01; supports SCN-001/AC-05
- SR-102: The system shall render every button, input, textarea and view-switcher control with a rendered height and width of at least 44 CSS px.   # NFR-01, NFR-02
- SR-103: The system shall make every core task (add, view switch, view details, edit, cancel, mark returned, confirm) completable with only Tab, Shift+Tab, Enter, Space and Escape, using native `button`, `input` and `textarea` elements and no positive `tabIndex`.   # NFR-02
- SR-104: When an interactive element receives keyboard focus, the system shall show a `:focus-visible` outline at least 2 CSS px wide with a contrast ratio of at least 3:1 against the adjacent background.   # NFR-02
- SR-105: The system shall associate every form field with a visible `<label htmlFor>` naming it "Item", "Borrower", "Due date" or "Notes".   # NFR-02
- SR-106: The system shall convey loan status, selected view (`aria-pressed`), confirmations (always-mounted `role="status"`) and errors (always-mounted `role="alert"`) as text, with color used only as a supplementary cue.   # NFR-02
- SR-107: When the screen changes, the system shall move focus to the new screen's heading (`tabIndex={-1}`), except that returning to the list from a loan's detail screen shall focus that loan's "View details" button if the loan is still in the current view.   # NFR-02
- SR-108: The system shall render one `header` containing a single `h1` "Lending tracker" and one `main` containing the current screen, whose heading is an `h2`.   # NFR-02
- SR-109: When the app is navigated to with `fixtures/loans-100.json` stored, the system shall display the complete Active view (all 70 active rows) within 2000 ms of navigation start, in each of 3 trials.   # NFR-03
- SR-110: When the owner saves, confirms a return, or selects a view with 100 loans stored, the system shall show the resulting confirmation or updated view within 1000 ms of activation, in each of 3 trials per action.   # NFR-03
- SR-111: The system shall build and launch from a clean clone with `npm ci && npm run build && npm run preview`, serving `dist/` at `http://localhost:4173` (`strictPort: true`) with no credentials, paid services or network access at runtime.   # NFR-04
- SR-112: The system shall include a `README.md` naming the prerequisites (Node.js ≥ 22, npm), the exact commands, the URL, the tested Chromium/Chrome version (recorded at hand-off), the evaluator procedures of Appendix A, and the statement that no credentials or paid services are needed.   # NFR-04
- SR-113: The system shall make no network request other than same-origin requests for its own built assets, and its source shall use no `fetch`, `XMLHttpRequest`, `WebSocket`, `EventSource` or `navigator.sendBeacon` and reference no external font, CDN, analytics or other external URL.   # PRH-02
- SR-114: When serving via `npm run preview`, the system shall send the T13 `Content-Security-Policy` header on every response.   # PRH-02, PRH-03
- SR-115: The system shall have no runtime dependencies other than `react` and `react-dom`.   # PRH-02, NFR-04
- SR-116: The system's source shall not use `dangerouslySetInnerHTML`, `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `eval` or `new Function`.   # PRH-03
- SR-117: The system shall not display any success confirmation for an add, edit or return unless SR-033 verification succeeded for that attempt.   # PRH-01
- SR-118: The system shall contain no user-reachable control, URL parameter, global flag or storage key that simulates storage failure, alters the clock, or loads sample data.   # evaluation integrity; product "no sample loans"

---

## Traceability: product ID → requirement → test

E2E files are `tests/e2e/scn-00N.spec.ts` (test title prefixed by AC ID) and `tests/e2e/nfr.spec.ts`. Unit files are under `tests/unit/`.

| Product ID | Derived SR | Test location |
|---|---|---|
| SCN-001/AC-01 | SR-001, SR-002, SR-017, SR-019 | scn-001.spec.ts; unit/repository.test.ts (null → empty) |
| SCN-001/AC-02 | SR-002, SR-003, SR-004, SR-033, SR-034 | scn-001.spec.ts; unit/loan.test.ts |
| SCN-001/AC-03 | SR-005, SR-007, SR-008 | scn-001.spec.ts; unit/validation.test.ts; unit/loan-form.test.tsx |
| SCN-001/AC-04 | SR-005, SR-006, SR-008 | scn-001.spec.ts; unit/validation.test.ts |
| SCN-001/AC-05 | SR-003, SR-005, SR-006, SR-101 | scn-001.spec.ts; unit/validation.test.ts |
| SCN-001/AC-06 | SR-003, SR-007, SR-009, SR-012 | scn-001.spec.ts; unit/loan.test.ts |
| SCN-001/AC-07 | SR-010 | scn-001.spec.ts |
| SCN-002/AC-01 | SR-011, SR-012, SR-015, SR-018, SR-021 | scn-002.spec.ts; unit/dates.test.ts; unit/views.test.ts |
| SCN-002/AC-02 | SR-012, SR-014, SR-016 | scn-002.spec.ts; unit/views.test.ts |
| SCN-002/AC-03 | SR-014, SR-015, SR-016, SR-018, SR-021 | scn-002.spec.ts; unit/views.test.ts |
| SCN-002/AC-04 | SR-019 | scn-002.spec.ts |
| SCN-002/AC-05 | SR-011, SR-012, SR-013 | scn-002.spec.ts (`page.clock`) |
| SCN-002/AC-06 | SR-018, SR-020, SR-038, SR-101 | scn-002.spec.ts |
| SCN-003/AC-01 | SR-013, SR-022, SR-023, SR-024 | scn-003.spec.ts; unit/loan.test.ts |
| SCN-003/AC-02 | SR-010, SR-023 | scn-003.spec.ts |
| SCN-003/AC-03 | SR-005–SR-008, SR-023 | scn-003.spec.ts |
| SCN-003/AC-04 | SR-011, SR-014, SR-025, SR-026 | scn-003.spec.ts; unit/loan.test.ts |
| SCN-003/AC-05 | SR-020, SR-027, SR-028 | scn-003.spec.ts; unit/loan.test.ts |
| SCN-004/AC-01 | SR-017, SR-029, SR-030, SR-033, SR-034 | scn-004.spec.ts (reload + persistent context) |
| SCN-004/AC-02 | SR-033, SR-035, SR-117 | scn-004.spec.ts; unit/repository.test.ts |
| SCN-004/AC-03 | SR-031, SR-032 | scn-004.spec.ts; unit/repository.test.ts; unit/loan.test.ts (`parseDocument`) |
| SCN-004/AC-04 | SR-035, SR-036 | scn-004.spec.ts |
| SCN-004/AC-05 | SR-037 | scn-004.spec.ts; unit/loan-form.test.tsx |
| SCN-004/AC-06 | SR-038, SR-116 | scn-004.spec.ts; unit/static-safety.test.ts |
| PRH-01 | SR-033, SR-034, SR-035, SR-117 (INV-1); SR-031, SR-032 (INV-2) | scn-004.spec.ts; unit/repository.test.ts |
| PRH-02 | SR-113, SR-114, SR-115 (INV-3) | nfr.spec.ts (request log, CSP header); unit/static-safety.test.ts |
| PRH-03 | SR-038, SR-114, SR-116 (INV-4) | scn-004.spec.ts; unit/static-safety.test.ts |
| NFR-01 | SR-100, SR-101, SR-102 | nfr.spec.ts (390×844, 1280×800) |
| NFR-02 | SR-103–SR-108 (INV-5) | nfr.spec.ts (keyboard-only journey, focus, labels) |
| NFR-03 | SR-109, SR-110 | nfr.spec.ts (fixture, 3 trials each) |
| NFR-04 | SR-111, SR-112, SR-115 | clean-clone launch check (Implementation plan step 7); README review |
| — | SR-118 | unit/static-safety.test.ts; code review |

The product's MC-01..MC-03 measurement criteria are evaluator-side. They require no product behavior and derive no SR.

---

## Invariants

Each invariant must hold for every valid build and generation. Each needs a dedicated grader, a real + adversarial dataset pair, and threshold 1.0. These mappings are **pending** (see Conformance tests).

- **INV-1 (durable acknowledgement, PRH-01):** No success confirmation for an add, edit or return is ever shown unless the complete resulting document was written to `lending-tracker:v1` and read back identical in that attempt. The displayed loans always equal the last verified document. *Adversarial:* `setItem` throws `QuotaExceededError`; `setItem` silently no-ops (read-back mismatch); verification `getItem` throws; double submit; failure then restore then retry.
- **INV-2 (unreadable data preserved, PRH-01):** If stored data is unreadable (T5), the app never presents it as an empty or successful state and never writes, removes or clears storage in that session. *Adversarial:* invalid JSON, `schemaVersion` 0/2/"1", missing `loans`, duplicate ids, a bad date such as `2026-02-30`, returned loan with `returnedOn: null`, active loan with a `returnedOn`, `getItem` throwing.
- **INV-3 (no egress, PRH-02):** The running app makes no network request except same-origin requests for its own built assets, and loan data never leaves the device. *Adversarial:* labels and notes containing URLs, `<img src=https://…>`, CSS `url()` text.
- **INV-4 (literal text, PRH-03):** Item, borrower and notes are rendered only as literal text and are never parsed as HTML, executed, or used as URLs. *Adversarial:* `<script>`, `<img onerror>`, `javascript:alert(1)`, `&amp;` (shown as `&amp;`), `{{7*7}}`, bidi/zero-width characters, astral emoji.
- **INV-5 (accessibility floor, NFR-02):** Every core task is keyboard-completable with visible focus. Every field has a programmatic label, every error is text associated with its field, and every status and selection is conveyed as text, not color alone. *Adversarial:* keyboard-only journey through all core tasks, validation-error states, load-error state, forced-colors/grayscale rendering.

---

## Conformance tests

`evals/harness.yaml` (suite 0.1.0) maps every SCN and every SR (4 scenario mappings, 57 requirement mappings); `mapping-pending: false`.
- `evals/datasets/correctness-real-v1.jsonl`: 24 tasks, task id = AC ID, expected outcome = the AC's *Pass* clause. Grader `evals/graders/correctness.md`.
- `evals/datasets/correctness-adv-v1.jsonl`, `security-adv-v1.jsonl`: adversarial cases (code-point boundaries, non-leap dates, markup labels, corrupt documents, double submit, timezone boundary).
- `evals/graders/invariants.md`: one dedicated hard-cull check per INV-1…INV-5.
- `evals/graders/cross-boundary.md` + `cross-boundary-real-v1.jsonl`: seam probes for the clean-clone launch (README + Appendix A), the persisted `lending-tracker:v1` document across reload/restart, and the one-test-per-AC-ID contract with the external worksheet.
- Other graders: `performance.md`, `accessibility.md`, `security.md`, `maintainability.md`, `cost.md`.

The build's own `tests/unit/` and `tests/e2e/` suites (T16) are the executable conformance check; the harness grades the delivered artifact against the same IDs.

---

## Glossary

- **"the system"**: the lending-tracker web app built from this spec and served by `npm run preview` at `http://localhost:4173`.
- **"today"**: the device-local calendar date when `today()` (T8) is evaluated, as `YYYY-MM-DD` from local `getFullYear/getMonth/getDate`. It is a calendar day, not an instant, and is never timezone-shifted.
- **"overdue"**: a derived, never-stored property of a loan, true iff `status === 'active'` and `dueDate < today` (lexicographic string comparison of `YYYY-MM-DD`). A loan due today is not overdue, and returned loans are never overdue.
- **"acknowledged change"**: an add, edit or return whose complete resulting document was passed to `localStorage.setItem` and then read back byte-identical (SR-033), after which a success confirmation was shown. "Acknowledged state" is the last such document, or the loaded or empty document if none.
- **"creation order"**: ascending `seq`. `seq` is assigned from the document's `nextSeq` counter at add time and never changes.
- **"return order"**: ascending `returnSeq`. `returnSeq` is assigned from the same `nextSeq` counter at return time, so later return actions always have larger values, even on the same calendar day.
- **"code point"**: one Unicode scalar value, counted as `Array.from(s).length`. It is not UTF-16 code units (`s.length`) and not bytes or grapheme clusters.
- **"saving unavailable"**: any save attempt where `window.localStorage.setItem` throws (e.g. `QuotaExceededError`, `SecurityError`, or the evaluator's patched prototype), where the verification `getItem` throws, or where the read-back string differs from the written string.
- **"unreadable"**: stored data at key `lending-tracker:v1` for which `getItem` throws, the value is not valid JSON, `schemaVersion !== 1`, or any T5 structural check fails. An absent key (`null`) is *not* unreadable. It is the genuine empty state.
- **"ready state" / "load-error state"**: the two app states after startup (T10). Only the ready state permits mutations.
- **"view"**: one of Active, Overdue, Returned, All (T9). **"screen"**: one of list, add, edit, detail (T10).

---

## Technical design (binding)

The project lead decided this section and it is binding for the build. Wording has been tightened, but no decision has been changed. Items marked *(agent decision)* are spec-writer extrapolations recorded in the Decision log.

### T1. Stack and tooling
- Node.js 22 LTS or later, npm. Vite 7, React 19, TypeScript 5 with `"strict": true`.
- Runtime dependencies: `react` and `react-dom` only. No UI or CSS framework. Plain CSS in one file, `src/styles.css`, imported by `main.tsx`. No inline `style` attributes *(agent decision)*.
- Dev dependencies: `@vitejs/plugin-react`, `typescript`, `@types/react`, `@types/react-dom`, `vitest` (≥ 3.2, Vite 7 compatible), `@testing-library/react`, `jsdom`, `@playwright/test`. `@testing-library/user-event` and `@testing-library/jest-dom` are permitted *(agent decision)*. No others.
- Exact versions are pinned by a committed `package-lock.json`.

### T2. Scripts and launch
| Script | Command | Purpose |
|---|---|---|
| (install) | `npm ci` | Clean install from lockfile |
| `build` | `tsc -b && vite build` | Type-check and build to `dist/` |
| `preview` | `vite preview` | Serve `dist/` at `http://localhost:4173`, `preview.port: 4173`, `preview.strictPort: true` |
| `dev` | `vite` | Development only, port 5173 |
| `test` | `vitest run` | Unit and component tests |
| `test:e2e` | `playwright test` | Acceptance tests. `webServer.command: 'npm run build && npm run preview'`, `webServer.url: 'http://localhost:4173'`, Chromium project only |

**Evaluated launch command:** `npm ci && npm run build && npm run preview`, then open `http://localhost:4173`. Use `localhost`, not a LAN IP, because `crypto.randomUUID()` requires a secure context *(agent decision)*.

Vitest `test.include` shall be `['tests/unit/**/*.test.{ts,tsx}']` with `environment: 'jsdom'`, so Playwright `*.spec.ts` files are never collected *(agent decision)*. The `tsc -b` project shall cover `src/`. Test files may be type-checked by a separate tsconfig that is not part of the build.

### T3. Module layout and responsibilities
```
src/
  domain/loan.ts        types; EMPTY_DOCUMENT; addLoan, editLoan, markReturned; parseDocument   (pure)
  domain/validation.ts  validateLoanInput (shared by add and edit)                             (pure)
  domain/dates.ts       today, isValidIsoDate, formatDisplayDate                              (pure apart from reading the clock in today())
  domain/views.ts       View type, deriveStatus, selectLoans (filter + sort), countByView     (pure)
  storage/repository.ts createRepository: load(), save(doc). The ONLY module touching localStorage
  ui/App.tsx            app state, screen state machine, today state, focus management
  ui/ViewFilter.tsx     view-switcher button group
  ui/LoanList.tsx       list rows, empty states
  ui/LoanForm.tsx       add AND edit form (one component, mode prop)
  ui/LoanDetail.tsx     detail, Edit, Mark returned + inline confirm
  ui/StatusRegion.tsx   always-mounted role="status" and role="alert" regions
  main.tsx              createRoot; imports styles.css
  styles.css
tests/unit/             dates, validation, views, loan, repository, loan-form, static-safety
tests/e2e/              scn-001.spec.ts … scn-004.spec.ts, nfr.spec.ts
fixtures/loans-100.json
README.md
```
Domain functions take `id` and `today` as parameters and never call `crypto` or read the clock, except `today()` itself *(agent decision)*. UI code calls `crypto.randomUUID()` and `today()`.

Signatures (normative shape; names may not vary):
```ts
// domain/loan.ts
export type LoanStatus = 'active' | 'returned';
export interface Loan { id: string; seq: number; item: string; borrower: string; notes: string;
  dueDate: string; status: LoanStatus; returnedOn: string | null; returnSeq: number | null; }
export interface LoanDocument { schemaVersion: 1; nextSeq: number; loans: Loan[]; }
export interface LoanInput { item: string; borrower: string; notes: string; dueDate: string; } // normalized
export const EMPTY_DOCUMENT: LoanDocument; // { schemaVersion: 1, nextSeq: 1, loans: [] }
export function addLoan(doc: LoanDocument, input: LoanInput, id: string): LoanDocument;
export function editLoan(doc: LoanDocument, id: string, input: LoanInput): LoanDocument;      // throws if absent/returned
export function markReturned(doc: LoanDocument, id: string, today: string): LoanDocument;   // throws if absent/returned
export function parseDocument(raw: string): LoanDocument | null;                             // null = unreadable
// domain/validation.ts
export type Field = 'item' | 'borrower' | 'dueDate' | 'notes';
export interface RawLoanInput { item: string; borrower: string; dueDate: string; notes: string; }
export type ValidationResult = { ok: true; value: LoanInput } | { ok: false; errors: Partial<Record<Field, string>> };
export function validateLoanInput(raw: RawLoanInput): ValidationResult;
// domain/views.ts
export type View = 'active' | 'overdue' | 'returned' | 'all';
export function deriveStatus(loan: Loan, today: string): 'Active' | 'Overdue' | 'Returned';
export function selectLoans(loans: Loan[], view: View, today: string): Loan[];
export function countByView(loans: Loan[], today: string): Record<View, number>;
// storage/repository.ts
export type LoadResult = { kind: 'empty' } | { kind: 'loaded'; doc: LoanDocument } | { kind: 'error' };
export interface Repository { load(): LoadResult; save(doc: LoanDocument): Promise<void>; }
export function createRepository(getStorage?: () => Storage): Repository; // default () => window.localStorage
```
All domain functions return new objects and never mutate their inputs. `addLoan` appends to `loans`, and `editLoan` and `markReturned` replace the loan in place in the array *(agent decision)*.

### T4. Data model and persisted document
- `Loan` fields: `id` from `crypto.randomUUID()`; `seq` (creation order, from `nextSeq`); `item` and `borrower` (trimmed); `notes` (as entered, `""` if none); `dueDate` (`'YYYY-MM-DD'`); `status` (`'active' | 'returned'`); `returnedOn` (`'YYYY-MM-DD' | null`); `returnSeq` (return-action order from the same counter, `number | null`).
- Overdue is derived at render and never stored.
- `addLoan`: `seq = doc.nextSeq`, `status 'active'`, `returnedOn null`, `returnSeq null`, then `nextSeq + 1`.
- `markReturned`: `returnSeq = doc.nextSeq`, `returnedOn = today`, `status 'returned'`, then `nextSeq + 1`.
- `editLoan`: changes `item`, `borrower`, `notes` and `dueDate` only. `nextSeq` is unchanged. An edit with no changed values still performs a normal save and confirmation *(agent decision)*.
- Key `lending-tracker:v1`. Value `JSON.stringify({schemaVersion:1,nextSeq,loans})`. No other keys.

### T5. Load procedure
At startup, `App` calls `repository.load()` once, synchronously, before the first render of a list. Startup ends in exactly one of three outcomes:
1. `getItem` returns `null`: `{kind:'empty'}`, so the ready state starts with `EMPTY_DOCUMENT`.
2. `getItem` throws, or `parseDocument` returns `null`: `{kind:'error'}`. The repository sets an internal `writesBlocked` flag, after which `save()` rejects without touching storage (SR-032).
3. Otherwise: `{kind:'loaded', doc}`.

`parseDocument` returns `null` unless **all** of the following hold. There are no partial loads.
- `JSON.parse` succeeds, and the top level is a non-null, non-array object with `schemaVersion === 1` (number), `nextSeq` a positive integer, and `loans` an array.
- Every loan is an object where `id` is a non-empty string, `seq` is a positive integer, `item`, `borrower` and `notes` are strings, `dueDate` passes `isValidIsoDate`, and `status` is `'active'` or `'returned'`.
- Every `active` loan has `returnedOn === null` and `returnSeq === null`. Every `returned` loan has `returnedOn` passing `isValidIsoDate` and `returnSeq` a positive integer.
- All `id` values are unique, and all `seq` and `returnSeq` values together are unique *(agent decision)*.
- `nextSeq` is greater than every `seq` and `returnSeq` *(agent decision)*.

Label lengths are not re-validated on load *(agent decision)*.

### T6. Save procedure (write-through, verify before acknowledge)
1. UI validates the input (T7), then calls the domain transform on the **current acknowledged document** to get `next`.
2. `await repository.save(next)`. Inside `save`, which runs synchronously and is wrapped in a Promise:
   - If `writesBlocked`, reject.
   - `const json = JSON.stringify(next); const storage = getStorage(); storage.setItem(key, json);` The method is looked up on the Storage object at call time. Never store `storage.setItem` in a variable or bind it, because evaluator fault injection patches `Storage.prototype.setItem`.
   - `if (storage.getItem(key) !== json) reject`. Any throw also rejects.
3. On resolve: set acknowledged doc = `next`, recompute today (SR-013), navigate (SR-004/SR-024/SR-026), and announce the confirmation.
4. On reject: change nothing in state, show the failure alert, and re-enable the submit control and focus it *(agent decision)*. The form keeps its values, and the return confirmation stays open.

The repository never retries. No write happens other than through `save`.

### T7. Validation (`validation.ts`, identical for add and edit)
| Field | Rule | Message |
|---|---|---|
| Item | `trim()`, then 1–80 code points | empty: "Enter an item (1–80 characters)." · >80: "Item must be 80 characters or fewer." |
| Borrower | `trim()`, then 1–80 code points | empty: "Enter a borrower (1–80 characters)." · >80: "Borrower must be 80 characters or fewer." |
| Due date | required; `/^\d{4}-\d{2}-\d{2}$/` and real calendar day (month 1–12, day 1–days-in-month, Gregorian leap rule) | "Enter a valid due date." |
| Notes | optional; not trimmed; ≤500 code points | "Notes must be 500 characters or fewer." |

- No uniqueness check, and no minimum or maximum date.
- `validateLoanInput` returns normalized `LoanInput`: `item` and `borrower` trimmed, `notes` and `dueDate` unchanged.
- The form uses `noValidate`. Inputs carry **no** `required`, `maxLength` or `pattern` attributes, because native constraint bubbles would pre-empt the text errors and `maxLength` counts UTF-16 units *(agent decision)*.
- Error elements: `<p id="{field}-error">` placed directly below the field. Each field's `aria-describedby` references its error id only while an error exists.
- Errors are recomputed on each submit attempt, not on every keystroke *(agent decision)*.

### T8. Dates
- `today(now = new Date())`: `${y}-${pad2(m)}-${pad2(d)}` from local getters (SR-011).
- `isValidIsoDate(s)`: regex plus the calendar check, without `Date` parsing of the string.
- Comparisons use plain string `<`.
- `formatDisplayDate(iso)`: `new Intl.DateTimeFormat(undefined, {dateStyle:'medium'}).format(new Date(y, m-1, d))`.
- Due date input is `<input type="date" id="dueDate">`. Its value is `""` when empty or incomplete.
- `App` holds `today` in React state, refreshed per SR-013 with `focus` and `visibilitychange` listeners added on mount and removed on unmount. No timers or intervals.

### T9. Views and sorting (`views.ts`)
| View | Button label | Membership | Order | Empty-state text |
|---|---|---|---|---|
| Active | "Active (n)" | `status==='active'` (includes overdue) | `dueDate` asc, `seq` asc | "No active loans. Add a loan to start tracking." |
| Overdue | "Overdue (n)" | active ∧ `dueDate < today` | `dueDate` asc, `seq` asc | "Nothing is overdue." |
| Returned | "Returned (n)" | `status==='returned'` | `returnSeq` desc, `seq` desc | "No returned loans yet." |
| All | "All (n)" | all | `seq` desc | "No loans recorded yet." |

- Active is the initial view on every start. The selected view lives only in `App` state, survives screen changes within a session, and is reset to Active after a successful add.
- The group is `<div role="group" aria-label="Filter loans">` containing the four buttons in the order above.

### T10. Screens and navigation
App state is `phase: 'ready' | 'load-error'` and `screen: {name:'list'} | {name:'add'} | {name:'edit', id} | {name:'detail', id}`. There is no router and the URL never changes.

- **Header (always):** `<header><h1>Lending tracker</h1></header>`, then `StatusRegion`, then `<main>`.
- **List screen:** `h2` = "Active loans" / "Overdue loans" / "Returned loans" / "All loans". The `ViewFilter`, then the list `<ul aria-labelledby={h2 id}>` or the empty state. Exactly one "Add loan" button: inside the empty-state container when the Active view is empty, otherwise in a toolbar above the view switcher *(agent decision; realizes "Active empty state includes the Add loan action" without duplicate buttons)*.
  - Each row is an `<li>` containing:
    - the item (as text)
    - "Borrower: {borrower}"
    - "Due: `<time>`"
    - "Status: {Active|Overdue|Returned}"
    - for returned loans, "Returned: `<time>`"
    - "Has notes" when `notes !== ''`
    - a `<button>` "View details" with `aria-label="View details: {item}, lent to {borrower}"`
- **Detail screen:** `h2` = the item label. A `<dl>` with Item, Borrower, Due date, Status, Returned on (returned only), Notes (full text, or "No notes"), and a "Back to list" button. Active loans also get "Edit" and "Mark returned". "Mark returned" reveals an inline confirmation with "Mark returned today ({formatted today})" and "Cancel". Returned loans get no Edit, return or reopen controls.
- **Add/Edit screen:** `h2` = "Add loan" / "Edit loan". `<form noValidate>` with labeled fields Item (`input type="text"`), Borrower (`input type="text"`), Due date (`input type="date"`), Notes (`textarea`), and the buttons "Save" (`type="submit"`) and "Cancel" (`type="button"`). Escape in the form is equivalent to Cancel.
- **Transitions:**
  - list → add (Add loan) → list in the Active view with "Loan saved." on success, or back to the list on cancel.
  - list → detail (View details) → list (Back to list).
  - detail → edit → detail with "Changes saved." on success, or back to detail on cancel.
  - detail → confirm → detail with "Marked returned." on success.
- **Focus:** on every screen change, focus the new `h2` (`tabIndex={-1}`). Exception: detail → list via "Back to list" focuses that loan's "View details" button if the loan is in the current view. Changing the view does not move focus.
- **Load-error phase:** header, the alert, a list-screen `h2` "Loans" *(agent decision)*, and a disabled "Add loan" button. No view switcher, list or empty state.

### T11. Messages and live regions
`StatusRegion` renders `<div role="status">` and `<div role="alert">`, always mounted, outside `main`'s screen switch, so insertions are announced.

| Event | Region | Text (meaning fixed; wording may vary slightly) |
|---|---|---|
| add verified | status | "Loan saved." |
| edit verified | status | "Changes saved." |
| return verified | status | "Marked returned." |
| save failed | alert | "Couldn't save — your change was not recorded. Try again." |
| load error | alert | "Your loans couldn't be loaded. Nothing has been changed. Reload to try again." |

Status and save-failure messages are cleared when the owner starts a new submit or navigates to another screen. They are not cleared by navigation that the success itself causes. The load-error alert is never cleared *(agent decision)*.

### T12. Double-submit guard
- `LoanForm` and the return confirmation hold `const inFlight = useRef(false)`. The submit handler starts with `if (inFlight.current) return; inFlight.current = true;`, set synchronously before any `await`.
- While a save is in flight, the control has `disabled` and `aria-disabled="true"`, driven by state.
- On failure: `inFlight.current = false` and the control is re-enabled.
- On success: the form unmounts (navigation), so that instance cannot resubmit.

### T13. Literal text, network, and CSP
- User text is rendered only as JSX text children or `aria-label` values. SR-116 lists the prohibited APIs.
- Item, borrower and notes elements use `white-space: pre-wrap; overflow-wrap: anywhere;`.
- No network APIs, external fonts, CDN, analytics, or external URLs in `index.html` or `src/`. Use the system font stack. Remove any template asset links that point off-origin.
- `vite.config.ts`:
  ```ts
  preview: { port: 4173, strictPort: true, headers: { 'Content-Security-Policy':
    "default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; connect-src 'none'; font-src 'self'; object-src 'none'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'" } }
  ```

### T14. Layout and accessibility
- Mobile-first single column, `max-width: 48rem`, centered, 16px side padding, system font, base font size ≥ 16px.
- Usable at 390 and 1280 CSS px with no horizontal scroll. Inputs and textarea use `width: 100%` with `box-sizing: border-box`.
- `:focus-visible { outline: 3px solid #1d4ed8; outline-offset: 2px; }` on a white background *(agent decision on exact values; satisfies ≥2px and ≥3:1)*.
- Controls have `min-height: 44px` and `min-width: 44px`.
- Status text appears in every row and on the detail screen. An Overdue color or border treatment is supplementary only.
- Semantic landmarks are `header` and `main`, with exactly one `h1`.

### T15. Performance and fixture
- 100 loans render as a plain list with no virtualization or memoization requirements.
- `fixtures/loans-100.json` is a complete v1 document *(agent decision on composition)*:
  - `seq` 1–100, deterministic UUID-format ids, fictional names.
  - 35 active loans due in 2020, which are always overdue.
  - 35 active loans due in 2099, which are never overdue.
  - 30 returned loans with `returnSeq` 101–130 and `returnedOn` in 2025; `nextSeq: 131`.
  - Every 5th loan has notes. Several labels are exactly 80 code points.
- **Measurement (nfr.spec.ts, 3 trials each, each trial must pass):**
  - Seed via `page.addInitScript` on a fresh context.
  - Initial display: `t0` is before `page.goto`, measured until 70 rows are visible in Active. Must be under 2000 ms.
  - Filter: from the click on "Overdue (35)" until 35 rows are visible with `aria-pressed="true"`. Must be under 1000 ms.
  - Save: from the Save click until "Loan saved." is visible. Must be under 1000 ms.
  - Return: from the confirm click until "Marked returned." is visible. Must be under 1000 ms.

### T16. Test architecture
- **Unit (`npm test`):**
  - `dates.test.ts`: local-date construction under mocked time, leap years, `2026-02-30` rejected.
  - `validation.test.ts`: every T7 row, 80/81 and 500/501 boundaries, astral emoji counting.
  - `views.test.ts`: membership and every sort with ties.
  - `loan.test.ts`: transforms, immutability, throws on returned or absent ids, every `parseDocument` rejection case.
  - `repository.test.ts`:
    - null → empty
    - `getItem` throws → error
    - `writesBlocked` after error
    - `setItem` throws → reject
    - read-back mismatch → reject
    - `Storage.prototype.setItem` patched *after* repository creation is honored
  - `loan-form.test.tsx`: double-submit guard, aria-invalid/describedby, focus on the first invalid field, values retained.
  - `static-safety.test.ts`:
    - scans `src/**` and `index.html` for the SR-113/SR-116 tokens and for `http://`/`https://`
    - scans `src/**` for debug or fault toggles and sample data (SR-118)
    - asserts `package.json` `dependencies` keys are exactly `react` and `react-dom`

    Do not scan `dist/`, because React's bundle legitimately contains `https://react.dev/errors` strings *(agent decision)*.
- **E2E (`npm run test:e2e`, Chromium):**
  - Each test starts with clean storage (a fresh context per test, Playwright default).
  - Setup seeding uses `page.evaluate(() => localStorage.setItem(...))` then `page.reload()`, or `addInitScript` guarded to run once.
  - Fault injection uses the exact Appendix A.1 snippet via `page.evaluate`.
  - Day-change and today-sensitive tests use `page.clock.install`/`setFixedTime` and `test.use({ timezoneId: 'Pacific/Kiritimati' })`. Because the Playwright runner (Node) and the browser may be in different timezones, every clock time passed from a test shall be an ISO string with an explicit offset matching the browser's `timezoneId` (e.g. `'2026-03-10T08:00:00+14:00'`), never `new Date(y, m, d, …)` built in Node.
  - Date assertions read `<time dateTime>`, never the locale-formatted text.
  - `nfr.spec.ts` covers:
    - SR-100 (both viewports, every screen, 80-char unbroken labels)
    - SR-102 bounding boxes
    - SR-103 keyboard-only journey
    - SR-104 computed outline on `:focus-visible`
    - SR-105 `getByLabel`
    - SR-109/SR-110 timings
    - SR-113: `page.on('request')` asserts every request origin is `http://localhost:4173`
    - SR-114: response header equals the T13 string

---

## Implementation plan

1. **Scaffold:** Vite React-TS layout per T3, `strict: true`, scripts per T2, `vite.config.ts` per T13, Vitest and Playwright configs, `styles.css` skeleton. Remove template assets. Commit `package-lock.json`. Check: `npm run build && npm run preview` serves a page with the `h1` and the CSP header.
2. **Domain + unit tests:** `dates.ts`, `validation.ts`, `loan.ts` (including `parseDocument`), `views.ts`, with their unit tests. Check: `npm test` is green.
3. **Repository + unit tests:** `createRepository` with load outcomes, `writesBlocked`, verify-on-save, and every fault case in T16. Check: `npm test` is green.
4. **UI:** `StatusRegion`, `App` state machine and today refresh, `ViewFilter`, `LoanList`, `LoanForm` (add/edit, validation display, guard), `LoanDetail` (confirm step), focus management, CSS per T13/T14. Add `loan-form.test.tsx` and `static-safety.test.ts`.
5. **E2E acceptance tests:** `scn-001…004.spec.ts`, with one test per AC (24 total) titled with the AC ID, plus `nfr.spec.ts`. Create `fixtures/loans-100.json` per T15.
6. **README:** prerequisites, commands, URL, tested Chromium/Chrome version, the "no credentials/paid services" statement, how to run the tests (`npx playwright install chromium` is dev-only), and Appendix A procedures.
7. **Clean-clone verification:** in a fresh clone, run `npm ci && npm run build && npm run preview` exactly and load `http://localhost:4173` in Chromium.

**Definition of done:**
- All 24 AC-prefixed e2e tests pass.
- All `nfr.spec.ts` checks pass, including the three-trial timings.
- `npm test` passes.
- Step 7 succeeds with the exact command.
- The tested browser version is recorded in the README.
- No item in SR-113/SR-115/SR-116/SR-118 is violated.

---

## Appendix A: Evaluator procedures (evaluation-only; not product features)

These procedures are documented in the README and used by the e2e tests. They require DevTools or Playwright, never an in-app control (SR-118).

- **A.1 Saving unavailable:** in the DevTools console of the open app:
  `window.__origSetItem = Storage.prototype.setItem; Storage.prototype.setItem = function(){ throw new DOMException('Simulated','QuotaExceededError'); };`
  Attempt the change and observe the failure. Restore **without reloading**, so that retained inputs survive for SCN-004/AC-04:
  `Storage.prototype.setItem = window.__origSetItem;`
- **A.2 Unreadable data:** `localStorage.setItem('lending-tracker:v1', '{not json')`, then reload. Expect the load-error alert. Afterwards, `localStorage.getItem('lending-tracker:v1')` must still return `'{not json'`.
- **A.3 100-loan fixture:** copy the contents of `fixtures/loans-100.json` (`F`) and run `localStorage.setItem('lending-tracker:v1', JSON.stringify(F))` in the console, pasting the object literal as `F`. Then reload. Expect "Active (70)", "Overdue (35)", "Returned (30)" and "All (100)".
- **A.4 Day change:** in Playwright (browser `timezoneId` = runner timezone, or pass offsets to match T16), `await page.clock.install({ time: '2026-03-10T23:00:00' })`, then `await page.clock.setFixedTime('2026-03-11T00:30:00')`, then dispatch `focus` or reload. Manually: set the OS date forward one day, then refocus the tab or reload.
- **A.5 Clean data:** use a new browser profile, or run `localStorage.clear()` and reload.

---

## Decision log

Source "lead" means a decision made by the project lead (binding). "agent" means a spec-writer extrapolation made under the owner's delegation.

| # | Decision | Source | Rationale |
|---|---|---|---|
| D-01 | localStorage, not IndexedDB | lead | Synchronous, simple failure semantics, ample quota at this scale |
| D-02 | Single JSON document, whole-document write per mutation | lead | Atomic from the app's view; no partial writes to reconcile |
| D-03 | Read-back verification before acknowledging | lead | Turns PRH-01 into a checkable condition; catches silent no-op writes |
| D-04 | Resolve `setItem` at call time; never cache it | lead | Evaluator fault injection patches `Storage.prototype` |
| D-05 | Any structural defect makes the store unreadable; no partial load; no writes that session | lead | Never overwrite or hide data the owner may still recover (INV-2) |
| D-06 | Overdue derived at render, never stored | lead | Day changes need no migration; stored data stays a pure record |
| D-07 | Shared monotonic counter for `seq` and `returnSeq` | lead | Deterministic creation and return order, even for same-day returns |
| D-08 | Local-getter `today()`, string date comparison, `new Date(y,m-1,d)` for display | lead | Avoids UTC off-by-one; dates are calendar days |
| D-09 | Refresh `today` on mount/focus/visibility/filter/save; no timers | lead | Matches product recompute triggers; no midnight refresh required |
| D-10 | Inline confirm before return | lead | Returns are irreversible (no reopen) |
| D-11 | `useRef` in-flight guard plus disabled control | lead | Synchronous guard beats React state batching for rapid double activation |
| D-12 | Active view not persisted | lead | Product requires Active on every opening |
| D-13 | No router; screen state machine | lead | Four screens; URL state could leak view persistence |
| D-14 | CSP on preview server; no runtime deps beyond React | lead | Defense in depth for PRH-02/PRH-03 |
| D-15 | Evaluator procedures via DevTools/Playwright only | lead | Keeps test affordances out of the product |
| D-16 | Domain functions take `id` and `today` as arguments | agent | Keeps the domain pure and testable in jsdom without `crypto` or clock coupling |
| D-17 | `parseDocument` also requires unique `seq`/`returnSeq` and `nextSeq` > all of them | agent | Otherwise the next add could collide, breaking order guarantees |
| D-18 | Label lengths not re-validated on load | agent | Input rules govern entry; rejecting stored data on length would hide data for no integrity gain |
| D-19 | `noValidate`; no `required`/`maxLength`/`pattern` attributes | agent | Native bubbles pre-empt text errors; `maxLength` counts UTF-16 units, not code points |
| D-20 | Validate on submit only | agent | Simplest behavior that satisfies the ACs; avoids premature errors |
| D-21 | On save failure, re-enable and refocus the submit/confirm control; return confirmation stays open | agent | Enables a one-step retry (SCN-004/AC-04) and avoids focus loss when a disabled control blurs |
| D-22 | Exactly one "Add loan" button, inside the Active empty state when that is shown | agent | Satisfies "empty state includes Add loan" without ambiguous duplicate controls |
| D-23 | Load-error shows heading, alert and disabled Add loan; no view switcher | agent | "(0)" counts would imply an empty successful state |
| D-24 | No-op edit still saves and confirms | agent | Predictable behavior; no hidden diffing |
| D-25 | Message lifecycle rules (T11) | agent | Confirmation stays readable after the navigation it causes, then clears on the next action |
| D-26 | Detail heading = item label; list heading names the view | agent | Gives screen readers meaningful focus targets |
| D-27 | Fixture composition with 2020/2099 due dates | agent | Overdue counts stay deterministic whatever the run date |
| D-28 | Kiritimati timezone in today-sensitive e2e tests | agent | Exposes any UTC-based date bug |
| D-29 | Launch via `localhost`, not a LAN IP | agent | `crypto.randomUUID` requires a secure context |
| D-30 | Static scan excludes `dist/` | agent | React's bundle contains documentation URLs that are not egress |
| D-31 | Optional dev deps `@testing-library/user-event`, `@testing-library/jest-dom`; Vitest ≥ 3.2 | agent | Standard companions; Vitest 3.2 is the first line supporting Vite 7 |
| D-32 | Concrete focus outline `3px solid #1d4ed8` | agent | Meets ≥2px / ≥3:1 on white with margin |
| D-33 | Use the AC IDs as dataset task ids | agent | `evaluation.md` is absent; AC IDs are the product's stable scoring keys |
