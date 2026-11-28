---
version: "0.1.0"
status: active
last-amended: "2026-11-28"
---

# Constitution — lending-tracker

Read by every agent and builder before touching this effort. Amend only via `/flow-spec --constitution` (always a major version).

## Mode
mode: spec-only   # flow-spec → (flow-panel) → conventional build; tests bound to SRs; no generations
# Rationale: small, well-understood, reversible, single-user local prototype with no security-bearing
# backend. Independent variant populations would not add spec-probe value proportional to cost.

## Weight class
weight-class: light
# Rationale: ~30 in-scope SRs for one walking skeleton, greenfield, disposable prototype, no
# accounts/network/secrets, trivially reversible. Not security-bearing (no remote surface).

## Budgets
token-budget-per-variant: 150000
token-budget-per-generation: 500000
# Required by dispatch Rule 5. Unused in spec-only mode unless a generation is later authorized.

## Prohibitions
- PRH-01 / INV-1: Never show success for an addition, edit or return that was not durably written and verified; never present unreadable stored loans as an empty, successful state.
- PRH-02 / INV-3: Never transmit item labels, borrower labels or notes — or anything else — off the device. No fetch/XHR/WebSocket/beacon, analytics, telemetry, external fonts, CDNs, accounts or paid services.
- PRH-03 / INV-4: Never interpret user-entered text as markup or code. No `dangerouslySetInnerHTML`, `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `eval`, `new Function`.
- INV-2: Never call `setItem`/`removeItem`/`clear` on the stored document during a session whose load failed.
- No in-product debug, fault-injection, experiment or model-labeling features. Fault injection is an evaluator procedure performed from outside the app (spec appendix).
- No features listed as out of scope in `spec/spec.md` (deletion, reopening, editing returned loans, search, import/export, reminders, sync, accounts, sharing).
- No runtime dependencies beyond `react` and `react-dom`. No stack substitution without a constitution amendment.
- Do not read or use any other technical spec or build of this product (comparison-isolation control).

## Preferences (soft)
- Pure domain logic in `src/domain/` with unit tests; UI stays thin.
- Prefer composition over inheritance; prefer plain functions and data over classes.
- Prefer additive spec changes over restructures.
- Prefer native HTML semantics over ARIA re-implementations.

## Escalation triggers (HITL surface)
- Spec change that alters an acceptance criterion ID or its meaning → preference-articulator mode (the external evaluation scores against those IDs).
- A product-spec ambiguity that changes observable behavior → raise a dissent; do not guess.
- Any proposal to add a network call or dependency → preference-articulator mode.

## Dispatch overrides
- Max 3 concurrent subagents for this effort (operator instruction, 2026-11-28).
- Spec-writer runs on opus for this effort: the technical spec is the sole build input and the experiment variable.

## Preserved divergences
None.

## Violation policy
- This constitution may be amended via `flow-spec`. Amendments are versioned.
- Skill invocations that violate this constitution halt and surface a dissent.
