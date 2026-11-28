---
type: reference
status: draft
created: 2026-11-25
domain: invention
slug: personal-lending-tracker
situation: greenfield
revision: 1
record-pin:
  base: null
  amendments: []
generated-on: 2026-11-25
---

# Personal lending tracker product spec

## How to read this spec {#how-to-read}

Build a small personal lending tracker from this document alone. Requirements describe observable behavior; technical architecture and presentation remain the technical-spec author's choices. Stable criterion IDs allow identical acceptance tests for both builds. All expanded decisions are agent-authored under Robin's instruction to use best judgment. This is a complete content draft, independently reviewable, not a Git-frozen or script-approved suite artifact. Field authorship is in spec.meta.yaml; no human confirmations are asserted.

## Commander's Intent {#CI}

- **Purpose:** Know where lent possessions are and which need following up.
- **Key tasks:** (1) Keep an accurate account of each loan; (2) identify outstanding and overdue items; (3) keep reliable return history across visits.
- **End state:** The owner can tell who has each outstanding item, when it is due, and which items have come back, without searching messages or relying on memory.
- **If the plan diverges:** Prioritize this purpose while satisfying the acceptance criteria.

## Purpose and scope {#purpose-scope}

**Problem:** After lending a drill to a friend, a person forgets the promised return date and searches old messages to decide whether to follow up. This is an illustrative product premise, not a researched user finding.

**In scope:** A browser-based tracker for one person, in one browser profile on one device: add a loan, list and filter loans, correct an active loan, mark a return, and retain acknowledged changes across reopening. The empty initial state contains no sample loans.

**Loan information:** Item label and borrower label each contain 1–80 Unicode characters after leading and trailing whitespace is trimmed; notes are optional and limited to 500 Unicode characters; due date is a required valid calendar date. Count Unicode code points, not bytes. Item and borrower need no uniqueness rule: two identical loans may be intentional. No loan-start date is collected. Past due dates are allowed for recording existing loans. Notes preserve their entered whitespace and are plain text.

**Dates and status:** A loan begins Active. An active loan is Overdue exactly when its due date is earlier than today's date in the device's local timezone. Due today is not overdue. Returned loans are never overdue. Dates represent calendar days, not moments to be timezone-shifted. Marking a return records today's local calendar date. Recompute overdue status on opening, changing filters, returning focus to the tracker, and saving a change; no midnight background refresh is required.

**Views:** Active is the initial view on each opening. Available views are Active, Overdue, Returned and All, with explicit text status and visible item, borrower and due date; returned entries also show return date. Notes must be available from the loan. Active and Overdue sort by earliest due date, then oldest creation order; Returned sorts by most recent return action, then most recent creation order; All sorts by most recent creation order. Equal labels do not merge entries.

**Out of scope:** Accounts, borrower access, sharing, cloud sync, reminders, email, lending payments, item inventory, search, deleting loans, reopening returned loans, editing returned history, backdated return entry, import/export, multiple simultaneous tabs, and recovery after browser data is deliberately cleared. No external service credentials are required.

**Product success:** Both evaluated builds support all 24 core criteria below. Comparative scoring is outside the product; no model labels, experiment dashboard or analytics collection is required.

## Learning sentence {#learning-sentence}

We will learn whether one precise product spec is sufficient for two independently derived technical specs to produce a lending tracker that supports the same core tasks, and which resulting build better satisfies the agreed criteria under matched build conditions.

## Scenarios {#scenarios}

### SCN-001: Record a loan {#SCN-001}

Serves: CI key task 1.

Why: Accurate entries replace uncertain memory; for example, recording a drill lent to Alex with a due date.

- SCN-001/AC-01: Given there are no loans, when the owner opens the tracker, then the owner sees an empty Active view and a way to add the first loan.
- SCN-001/AC-02: Given valid item and borrower labels and a valid due date, when the owner saves a new loan with optional notes, then exactly one Active loan appears with those details and confirmation of success.
- SCN-001/AC-03: Given a required label is empty or contains only whitespace or the due date is missing or invalid, when the owner attempts to save, then the owner sees the relevant field errors without a new loan and retains the entered values for correction.
- SCN-001/AC-04: Given an item or borrower label exceeds 80 Unicode characters or notes exceed 500 Unicode characters, when the owner attempts to save, then the owner sees the relevant field errors and no new loan.
- SCN-001/AC-05: Given valid labels have leading or trailing whitespace, when the owner saves the loan, then the displayed labels omit that whitespace while retaining internal whitespace and notes as entered.
- SCN-001/AC-06: Given valid details match an existing loan and include a past due date, when the owner deliberately saves another loan, then the owner sees a separate overdue loan without changes to the existing loan.
- SCN-001/AC-07: Given the owner has entered a new loan, when the owner cancels before saving, then no loan is added.

### SCN-002: Identify outstanding and overdue items {#SCN-002}

Serves: CI key task 2.

Why: Clear due-date boundaries prevent unnecessary chasing; a loan due today must not appear overdue.
- SCN-002/AC-01: Given active loans due yesterday, today and tomorrow, when the owner opens Active, then all three appear in due-date order and only yesterday's loan is labeled Overdue.
- SCN-002/AC-02: Given active and returned loans with past due dates, when the owner selects Overdue, then only the active past-due loans appear.
- SCN-002/AC-03: Given active and returned loans, when the owner selects Active, Returned or All, then the owner sees exactly the matching loans in the specified order with their item, borrower, due date and text status.
- SCN-002/AC-04: Given no loans match a selected view, when the owner selects that view, then the owner sees an empty-state message specific to the view.
- SCN-002/AC-05: Given an active loan was due on the previous local calendar day, when the owner reopens or returns focus to the tracker after the day changes, then the loan appears overdue without its due date changing.
- SCN-002/AC-06: Given a loan contains notes, when the owner inspects that loan, then the owner can read the full notes as literal text.

### SCN-003: Correct a loan and record its return {#SCN-003}

Serves: CI key task 1.

Why: Owners make mistakes and items come back; corrections must not alter another identical-looking loan.
- SCN-003/AC-01: Given an active loan, when the owner saves valid changes to its item, borrower, notes or due date, then that loan shows the new values and recalculated overdue status while every other loan remains unchanged.
- SCN-003/AC-02: Given the owner is editing an active loan, when the owner cancels the edit, then the original loan remains unchanged.
- SCN-003/AC-03: Given the owner enters an invalid edit, when the owner attempts to save, then the original loan remains unchanged and the owner sees the same validation errors required for new loans while retaining the entered edits.
- SCN-003/AC-04: Given an active loan, when the owner marks it returned, then it leaves Active and Overdue and appears in Returned and All with its original details and today's local return date.
- SCN-003/AC-05: Given a loan is returned, when the owner inspects it, then the owner can read its details and return date but cannot edit, return again or reopen it.

### SCN-004: Trust information across visits and failures {#SCN-004}

Serves: CI key task 3.

Why: A success message must mean the owner can rely on the change later; losing a recorded return defeats the tracker.
- SCN-004/AC-01: Given additions, edits and returns have received success confirmations, when the owner reloads or closes and reopens the browser in the same profile, then all acknowledged details and statuses remain available and Active is the initial view.
- SCN-004/AC-02: Given a change cannot be retained because saving is unavailable, when the owner attempts an addition, edit or return, then the owner sees a failure message without success confirmation while the last acknowledged loan information remains unchanged and entered additions or edits remain available for retry and a failed return remains active with no return date.
- SCN-004/AC-03: Given existing loan information cannot be read, when the owner opens the tracker, then the owner sees an error explaining that loans could not be loaded rather than an empty successful state or overwritten loan information.
- SCN-004/AC-04: Given an addition, edit or return failed and saving is available again, when the owner retries the intended change using the retained inputs or the still-active loan, then exactly one intended change appears with success confirmation.
- SCN-004/AC-05: Given a valid new loan is ready, when the owner activates save twice before the first save finishes, then at most one new loan appears for that submission.
- SCN-004/AC-06: Given item or borrower labels contain markup-like text, when the owner saves and views the loan, then those labels appear literally without executing or rendering the text as markup.

## Measurement criteria {#measurement}
<!-- What the build must record so the record's verdict rule can be computed. No developer or tester appears as an actor. -->

### MC-01: Evidence is readable {#MC-01}

- **Goal (user, in plain words):** Make a comparison based on observed results.
- **Signal (what is observable):** A separate evaluation packet can be opened even if a tracker fails.
- **Recorded:** `missing_evidence` — true if any required manifest, criterion result or scored-dimension evidence is absent or unreadable.
- **Trigger:** At evaluation close, inspect both packets.
- **Response measure:** Pass when every required entry has a result and accessible evidence; record false for missing_evidence, otherwise true.
- **Serves:** V-01
- **Baseline:** None: new sample product; no measured prior performance.
- **Done gate:** Prepare and verify the external worksheet before evaluation begins; evaluation completes before declaring success.
- **Stored:** External evaluation worksheet and evidence folder, separate from both trackers; no in-product analytics required.
- **Read window:** Before computing any verdict.
- **Read by:** Robin or a delegated evaluator.

### MC-02: Comparison conditions match {#MC-02}

- **Goal (user, in plain words):** Know the two builds received the same opportunity.
- **Signal (what is observable):** The input identities, conditions and budget logs match the protocol.
- **Recorded:** `controls_valid` — true only if all comparison controls in evaluation.md match.
- **Trigger:** At hand-off and again at evaluation close, compare the two manifests.
- **Response measure:** Pass when the common inputs and permitted conditions match and neither build saw the other output.
- **Serves:** V-02
- **Baseline:** None: new sample product; no measured prior performance.
- **Done gate:** Prepare and verify the external worksheet before evaluation begins; evaluation completes before declaring success.
- **Stored:** External evaluation worksheet and evidence folder, separate from both trackers; no in-product analytics required.
- **Read window:** Before computing a product or comparative verdict.
- **Read by:** Robin or a delegated evaluator.

### MC-03: Core tasks succeed {#MC-03}

- **Goal (user, in plain words):** Record loans, follow up overdue items and retain return history.
- **Signal (what is observable):** Observed results for every core acceptance criterion and each launch attempt.
- **Recorded:** `launch_a`, `launch_b` — success only if launch was demonstrated within budget and the unchanged delivered artifact also launches during post-deadline verification, otherwise failure; `core_pass_a`, `core_pass_b` — number passed out of the 24 core criteria for each build, with criterion IDs and failure evidence.
- **Trigger:** Capture a launch demonstration before each build deadline, then verify the unchanged delivered artifact launches after the deadline and attempt each acceptance criterion on independent clean data; post-deadline repairs are forbidden.
- **Response measure:** A criterion passes only if every stated result holds; a nonlaunching build receives zero core passes and explicit launch-failure evidence.
- **Serves:** V-03, V-04
- **Baseline:** None: new sample product; no measured prior performance.
- **Done gate:** Prepare and verify the external worksheet before evaluation begins; evaluation completes before declaring success.
- **Stored:** External evaluation worksheet and evidence folder, separate from both trackers; no in-product analytics required.
- **Read window:** After both budgets end and before any repairs.
- **Read by:** Robin or a delegated evaluator.

## Prohibitions {#prohibitions}

These restrictions preserve trust and keep the comparison focused on the same product.

- PRH-01: Never show success for an addition, edit or return that cannot be retained, or replace unreadable existing loans with an apparently empty successful state; show an actionable error instead.
- PRH-02: Never transmit borrower labels, item labels or notes to external services; no tracking, external account or paid service is part of this product.
- PRH-03: Never interpret item labels, borrower labels or notes as active markup or executable content; show entered text literally.
## Non-functional requirements {#nfr}

These targets apply to the same evaluation environment for both builds; each target is an agent-selected product requirement.

- NFR-01: At viewport widths of 390 and 1280 CSS pixels, all core tasks remain available without horizontal page scrolling or clipped controls; vertical scrolling is allowed.
- NFR-02: All core tasks can be completed using the keyboard alone, with visible focus, programmatically associated field labels, text error messages associated with their fields, and text status that does not rely on color.
- NFR-03: With 100 loans in the same evaluation browser, initial loan display completes within two seconds after navigation and each save, return or filter action gives visible feedback within one second; measure three trials and require each trial to meet its limit.
- NFR-04: A clean local setup and launch succeeds using the supplied instructions without paid services or secret credentials; the hand-off names the tested browser version, prerequisites and commands.
## Real consumers {#consumers}

The loan owner is the only product user. Borrowers are labels, not accounts, and receive no messages. Robin or a delegated evaluator observes the two products and records evidence outside them. No other system consumes the loan information.

## Open items {#open-items}

No blocking product decisions remain. Implementation freedom below is bounded by the same observable behavior.

- OI-01: [non-blocking] The technical-spec author chooses internal architecture, visual treatment, navigation and supported launch port within the product requirements and common build environment; disclose those choices in the technical spec.
### Settled {#settled}

- 2026-11-25: Robin selected the personal lending tracker and delegated the remaining questions to the assistant.
- 2026-11-25: Assistant selected all detailed scope, date, validation, sorting, durability and evaluation rules in this spec under that delegation.
- 2026-11-25: Assistant selected a local, single-owner product with external evaluation to avoid building an experiment-management feature into the sample.

## Traceability {#traceability}

| Spec id | Comes from | Approved by (build-side only) |
|---|---|---|
| SCN-001 | record scenarios S-1; record scenarios product decisions | |
| SCN-001/AC-01 | record scenarios S-1; record scenarios product decisions | |
| SCN-001/AC-02 | record scenarios S-1; record scenarios product decisions | |
| SCN-001/AC-03 | record scenarios S-1; record scenarios product decisions | |
| SCN-001/AC-04 | record scenarios S-1; record scenarios product decisions | |
| SCN-001/AC-05 | record scenarios S-1; record scenarios product decisions | |
| SCN-001/AC-06 | record scenarios S-1; record scenarios product decisions | |
| SCN-001/AC-07 | record scenarios S-1; record scenarios product decisions | |
| SCN-002 | record scenarios S-2; record scenarios product decisions | |
| SCN-002/AC-01 | record scenarios S-2; record scenarios product decisions | |
| SCN-002/AC-02 | record scenarios S-2; record scenarios product decisions | |
| SCN-002/AC-03 | record scenarios S-2; record scenarios product decisions | |
| SCN-002/AC-04 | record scenarios S-2; record scenarios product decisions | |
| SCN-002/AC-05 | record scenarios S-2; record scenarios product decisions | |
| SCN-002/AC-06 | record scenarios S-2; record scenarios product decisions | |
| SCN-003 | record scenarios S-3; record scenarios product decisions | |
| SCN-003/AC-01 | record scenarios S-3; record scenarios product decisions | |
| SCN-003/AC-02 | record scenarios S-3; record scenarios product decisions | |
| SCN-003/AC-03 | record scenarios S-3; record scenarios product decisions | |
| SCN-003/AC-04 | record scenarios S-3; record scenarios product decisions | |
| SCN-003/AC-05 | record scenarios S-3; record scenarios product decisions | |
| SCN-004 | record scenarios S-4; record scenarios product decisions | |
| SCN-004/AC-01 | record scenarios S-4; record scenarios product decisions | |
| SCN-004/AC-02 | record scenarios S-4; record scenarios product decisions | |
| SCN-004/AC-03 | record scenarios S-4; record scenarios product decisions | |
| SCN-004/AC-04 | record scenarios S-4; record scenarios product decisions | |
| SCN-004/AC-05 | record scenarios S-4; record scenarios product decisions | |
| SCN-004/AC-06 | record scenarios S-4; record scenarios product decisions | |
| MC-01 | record measurement-rule; verdict-rule V-01 | |
| MC-02 | record measurement-rule; verdict-rule V-02 | |
| MC-03 | record measurement-rule; verdict-rule V-03, V-04 | |
| PRH-01 | build-side: reliability, privacy and observable usability for the sample | Assistant decision under Robin's delegated judgment, 2026-11-25; not individual human confirmation |
| PRH-02 | build-side: reliability, privacy and observable usability for the sample | Assistant decision under Robin's delegated judgment, 2026-11-25; not individual human confirmation |
| PRH-03 | build-side: reliability, privacy and observable usability for the sample | Assistant decision under Robin's delegated judgment, 2026-11-25; not individual human confirmation |
| NFR-01 | build-side: reliability, privacy and observable usability for the sample | Assistant decision under Robin's delegated judgment, 2026-11-25; not individual human confirmation |
| NFR-02 | build-side: reliability, privacy and observable usability for the sample | Assistant decision under Robin's delegated judgment, 2026-11-25; not individual human confirmation |
| NFR-03 | build-side: reliability, privacy and observable usability for the sample | Assistant decision under Robin's delegated judgment, 2026-11-25; not individual human confirmation |
| NFR-04 | build-side: reliability, privacy and observable usability for the sample | Assistant decision under Robin's delegated judgment, 2026-11-25; not individual human confirmation |

## Effective record {#pin}

- **Base:** Unfrozen draft; no Git tag or approval artifact is claimed.
- **Amendments:** None.
- **Record path:** record.md in this folder.
- **Authority:** User-directed autonomous drafting replaces the interactive interview; the vault's prohibition on Git commands remains in effect.

## Hand-off sheet {#handoff}

- **Target repo:** Not provisioned; create separate fresh build workspaces when executing the experiment.
- **Deploy branch:** Not applicable; this task delivers a local-build spec, not a hosted deployment.
- **New or existing:** New.
- **Stack:** Technical-spec author's choice within identical available tooling; no stack is prescribed by the product.
- **Approved:** Content drafted under delegated judgment; no per-field human confirmation or suite approval is asserted.
- **Product facts:** Reversible disposable prototype; one owner; borrower labels and notes may contain personal information, so use fictional test data.
- **Hand-off boundary:** Give each technical-spec author only this same spec and the same derivation prompt from evaluation.md; the technical specs and builds are subsequent work.
