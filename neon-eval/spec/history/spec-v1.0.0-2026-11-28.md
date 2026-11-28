---
version: "1.0.0"
parent: "0.1.0"
changed-at: "2026-11-28"
change-type: major
change-summary: "Major pre-generation refinement pass (0.1.0 → 1.0.0) resolving all 13 blocking (B-01..B-13) and 7 minor (M-01..M-07) ambiguity audit findings, graduating spec status from draft to active, binding conformance sections 1:1 with evals/harness.yaml, and amending constitution Prohibition #5 under autonomous operator delegation."
amended:
  - SCN-001
  - SCN-002
  - SCN-003
  - SCN-004
  - SR-002
  - SR-003
  - SR-004
  - SR-006
  - SR-010
  - SR-014
  - SR-018
  - SR-020
  - SR-026
  - SR-032
  - SR-033
  - SR-034
  - SR-102
  - SR-103
  - SR-104
diff-summary: "Graduated spec v0.1.0 → v1.0.0 (status: active, removed mapping-pending: true); added SR-032 (failed load-error retry), SR-033 (post-add form close & view transition), and SR-034 (single-form exclusivity lock); amended SR-002, SR-003, SR-004, SR-006, SR-010, SR-014, SR-018, SR-020, SR-026, SR-102, SR-103, SR-104; cleaned SCN-001..SCN-004 summary Then headers to pure actor-observable GWT and synced Covered by + Conformance tests 1:1 with evals/harness.yaml; resolved all Architectural Context contradictions (ASCII sort comparator, typed ReturnedLoan comparator, pure Gregorian integer date math, fresh getLocalToday() at mutation time, no maxlength attribute, inline notes when length > 0, pre-wrap on item/borrower labels, complete 7-transition keyboard focus map, filter-button terminology); amended spec/constitution.md Prohibition #5 to explicitly prohibit HTML maxlength/maxLength attributes on item, borrower, and notes inputs."
---

# Spec Version Record — v1.0.0 (2026-11-28)

## Authority & Graduation Note

This major release (`0.1.0 → 1.0.0`) graduates `spec/spec.md` from `status: draft` to `status: active`, removes `mapping-pending: true`, and amends `spec/constitution.md` under autonomous operator delegation (per `product-spec/spec.md` delegated judgment). All changes address concrete findings from the independent pre-generation spec ambiguity audit (blocking `B-01`–`B-13` and minor `M-01`–`M-07`) before any implementation generation begins.

## Blocking Fixes Applied (`B-01`–`B-13`)

- **B-01 (Load-error UI & mutation lock — `INV-2` / `PRH-01`)**: Strengthened `SR-026` and Arch §8 so `load_error` disables or hides the header "Add loan" button, view filter controls, view counts (never displaying `(0)` counts or an empty view), and `LoanForm`, and hard-rejects all mutation handlers so unreadable `localStorage` can never be overwritten. Scoped `SR-014` explicitly to the non-error loaded state.
- **B-02 (Post-save view transitions & form close)**: Added `SR-033` (close form after add and switch to `Active` if the current view would exclude the new loan) and updated `SR-018` + Arch §8 (close form after edit while preserving the current view).
- **B-03 (Due-date whitespace trimming alignment)**: Aligned `SR-003`, `SR-004`, `SR-020`, Arch §4, and Arch §5 to trim leading/trailing whitespace on `dueDate` before `YYYY-MM-DD` validation and persist the canonical trimmed `YYYY-MM-DD` string.
- **B-04 (Sort comparator contradiction)**: Replaced `localeCompare` in Arch §6 with the canonical ASCII comparison `(a, b) => (a.dueDate < b.dueDate ? -1 : a.dueDate > b.dueDate ? 1 : a.createdSeq - b.createdSeq)` and typed the `returned` comparator over `ReturnedLoan` with zero `!` non-null assertions.
- **B-05 (Prohibit HTML `maxlength` attributes)**: Explicitly prohibited HTML `maxlength` / `maxLength` attributes on item, borrower, and notes inputs in Arch §8 and amended `spec/constitution.md` Prohibition #5.
- **B-06 (Single-form exclusivity state machine)**: Added `SR-034` disabling header "Add loan" and all card-level `Edit` and `Mark returned` controls while `LoanForm` is open; documented in Arch §8 that switching view filter buttons closes `LoanForm` cleanly and discards unsaved edits.
- **B-07 (Complete keyboard focus management)**: Documented all 7 deterministic focus transitions in Arch §8 (open form, validation error, cancel/Escape, successful add, successful edit, mark returned, successful load-error retry).
- **B-08 (Notes inline rendering & whitespace-only notes)**: Specified in Arch §8 that notes render inline directly on `LoanCard` whenever `loan.notes.length > 0` (never `.trim().length > 0`) and omit the notes element only when `loan.notes === ""`.
- **B-09 (Preserve internal consecutive whitespace in labels)**: Applied `white-space: pre-wrap; overflow-wrap: anywhere;` to rendered `item` and `borrower` elements in addition to `notes` in Arch §8.
- **B-10 (Fresh `getLocalToday()` at mutation time)**: Specified in Arch §5 and §8 that `handleMarkReturned` stamps `returnedDate` using a fresh `getLocalToday()` call at mutation time and all save handlers refresh `localToday` state from a fresh `getLocalToday()` call before/upon committing.
- **B-11 (`SR-103` EARS template & `NFR-03` per-trial wording)**: Updated `SR-102` to end with `in each of three consecutive trials.` and rewrote `SR-103` in strict State-driven EARS form (`While 100 loans are stored in the evaluation browser, the system shall ... in each of three consecutive trials.`).
- **B-12 (Broaden `SR-006` trigger)**: Broadened `SR-006` to apply when the owner saves any new or edited loan (`# ← SCN-001 (AC-05); SCN-003 (AC-01)`).
- **B-13 (Sync `Covered by` & `Conformance tests` 1:1 with `evals/harness.yaml`)**: Synchronized `Covered by:` on `SCN-001`–`SCN-004` (tasks `1–7`, `8–13`, `14–18`, `19–24` and exact dataset lists) and `## Conformance tests` with all 7 dimensions, dedicated `invariants` grader (`INV-1`–`INV-5`), 8 grader specs, and 10 initialized `.jsonl` datasets in `evals/harness.yaml`.

## Minor Fixes Applied (`M-01`–`M-07`)

- **M-01**: Removed the optional native `<input type="date">` helper from Arch §3 and §8; standardized on the single canonical `<input id="loan-due-date" type="text" inputMode="numeric" placeholder="YYYY-MM-DD" />` with `<label htmlFor="loan-due-date">Due date (YYYY-MM-DD)</label>`.
- **M-02**: Clarified persisted status `active` vs. displayed status (`Overdue` if `dueDate < localToday`, otherwise `Active`) in `SR-002`.
- **M-03**: Replaced `new Date(0)` in Arch §5 `isValidCalendarDate` with pure Gregorian integer leap-year and `daysInMonth(year, month)` arithmetic (zero `Date` or host timezone dependency).
- **M-04**: Added `SR-032` covering repeated load-error retry when storage remains unreadable.
- **M-05**: Restored full bidirectional traceability symmetry for `SR-006`, `SR-010`, `SR-032`, `SR-033`, and `SR-034` across scenario derived lists, `# ←` tags, and the Traceability table.
- **M-06**: Rephrased summary `Then` headers on `SCN-001`–`SCN-004` into pure actor-observable GWT outcomes without internal implementation terminology.
- **M-07**: Refined `SR-003` required-vs-optional phrasing; quantified `SR-104` launch success (`exit code 0`, `HTTP 200` at `http://127.0.0.1:4173`, zero uncaught runtime console errors); specified `typeof id === 'string' && id.trim().length > 0` in Arch §4; specified client-side validation before `submittingRef.current = true` (and `try/finally` release) in Arch §7; included due date in card action `aria-label` in Arch §8; standardized on "filter view" / "filter button" (`ViewFilters.tsx`) throughout Glossary and Arch §3/§8.
