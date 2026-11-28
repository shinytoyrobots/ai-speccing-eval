# Constitution — personal-lending-tracker
<!-- spec-version: 1.0.0 | major amendment 2026-11-28 (autonomous operator delegation): Prohibition #5 extended to prohibit HTML maxlength/maxLength attributes on item, borrower, and notes inputs -->

## Weight class
weight-class: light
# Rationale: Operator requested a lightweight spec effort; greenfield single-owner local browser prototype with no accounts, no network/backend, and full local reversibility; PRH-02 and PRH-03 are enforced via hard-cull INV-* invariants.

## Budgets
token-budget-per-variant: 150000
token-budget-per-generation: 500000
# Both fields are REQUIRED (dispatch Rule 5). Calibrated to light-class defaults;
# enforced externally at dispatch admission with spend actuals recorded at generation close.

## Prohibitions
- **PRH-01 (No false confirmations or destructive load fallback)**: Never display a success confirmation or mutate committed loan state when an addition, edit, or return fails to persist; never replace unreadable, unparseable, or schema-invalid persisted loan data with an apparently empty successful state or overwrite stored data on load.
- **PRH-02 (Zero external data transmission)**: Never transmit item labels, borrower labels, notes, or usage telemetry to external services; never add external accounts, paid services, third-party analytics, remote web fonts, or external CDN asset loads.
- **PRH-03 (Zero active markup interpretation / XSS immunity)**: Never interpret item labels, borrower labels, or notes as active markup or executable content; never pass user-entered text into `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `dangerouslySetInnerHTML`, `eval`, or `new Function`.
- **No UTC date parsing of local calendar dates**: Never parse or format `YYYY-MM-DD` loan dates via `Date.parse`, `new Date("YYYY-MM-DD")`, or `Date.prototype.toISOString()` (which introduce timezone-offset day shifts).
- **No UTF-16 `.length`, byte-length checks, or HTML `maxlength` for Unicode limits**: Never enforce the 80-character label or 500-character notes limits using UTF-16 `.length`, UTF-8 byte counts, or HTML `maxlength` / `maxLength` attributes on item, borrower, or notes inputs (which count UTF-16 code units and silently truncate excess input, breaking `SCN-001/AC-04`); always count Unicode code points (`Array.from(value).length`) and reject over-limit submissions with field-level validation errors.
- **No silent catch-and-swallow on storage failures**: Never swallow storage read/write exceptions or silently fall back to in-memory-only success.
- **No mutating, reopening, or deleting returned loans**: Never expose or allow edit, mark-returned-again, reopen, or delete operations on returned loans.
- **No sample seed loans on empty state**: Never pre-populate demo or sample loans when storage is empty.
- **No in-product evaluation or model UI**: Never embed model labels, experiment dashboards, or in-product analytics (`MC-01`–`MC-03`).

## Preferences (soft)
- Prefer pure, framework-free domain functions (`src/domain/`) decoupled from React UI and browser storage adapters.
- Prefer composition and explicit discriminated union types over inheritance or loose optional fields.
- Prefer plain semantic HTML (`<header>`, `<nav>`, `<main>`, `<form>`, `<label>`, `<ul>`, `<button>`) and plain CSS custom properties over heavy UI frameworks.
- Prefer additive spec changes over restructures.

## Escalation triggers (HITL surface)
- Any amendment to `spec/constitution.md`, any `INV-*` invariant, or any breaking/major change to `SCN-001`–`SCN-004` → `preference-articulator` mode.
- Any variant failing an invariant grader (`INV-1`–`INV-5`) or raising ≥2 HIGH-severity decision-ledger forks → `comprehension-auditor` mode.
- Two consecutive generations failing to advance the Pareto front → `comprehension-auditor` mode.
- Any dissent reactivated 3+ times across efforts → `preference-articulator` mode.

## Dispatch overrides
- `chavruta-backend: opus`
- **Accessibility coverage (dispatch Rule 3 — light class)**: Because `NFR-02` / `INV-5` makes this an accessibility-bearing UI effort, dispatch guarantees accessibility focus within the existing light-class generator slots (one variant emphasizes WCAG 2.2 AA accessibility and keyboard ergonomics alongside the dedicated `accessibility` eval dimension) rather than raising population width `N` above the light-class default (`N = 3`).

## Violation policy
- This constitution may be amended only via `flow-spec --constitution`; every constitution amendment is a major spec version increment and is versioned in `spec/history/` (most recent major amendment: `v1.0.0`, `2026-11-28`, Prohibition #5).
- Any implementation variant that violates a prohibition or fails an `INV-*` invariant grader is hard-culled from the Pareto front.
- Skill invocations that violate this constitution halt immediately and surface a structured dissent.
