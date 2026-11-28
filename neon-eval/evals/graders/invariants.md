---
version: "1.0.0"
dimension: invariants
grader-type: deterministic
hard-cull: true
datasets:
  - invariants-real-v1
  - invariants-adv-v1
threshold: 1.0
characterized-variance: null
effective-noise-floor: 0.01
---

# Grader Specification — Dedicated Invariants (`v1.0.0`)

## Metadata

- **Version**: `1.0.0`
- **Dimension / Role**: Dedicated hard-cull invariant grader (**NON-NEGOTIABLE** per flow operating doctrine Step 1)
- **Invariants Enforced**:
  - `INV-1` (`PRH-01`, `SR-025`, `SR-027`): Write-through durability & honest confirmation
  - `INV-2` (`PRH-01`, `SR-026`, `SR-028`, `SR-032`): Non-destructive corrupted-storage handling
  - `INV-3` (`PRH-02`, `SR-105`): Zero external data transmission & offline self-containment
  - `INV-4` (`PRH-03`, `SR-031`, `SR-106`): Literal plain-text rendering & XSS immunity
  - `INV-5` (`NFR-02`, `SR-101`): WCAG 2.2 AA accessibility & keyboard operability floor
- **Grader Type**: Deterministic (automated static checks + Vitest fault-injection repository tests + Playwright Chromium browser fault-injection, network-egress, XSS, and `@axe-core/playwright` + keyboard-only probes against `http://127.0.0.1:4173`).

---

## Input Format

Each line in `evals/datasets/invariants-real-v1.jsonl` (baseline invariant conformance probes) and `evals/datasets/invariants-adv-v1.jsonl` (adversarial fault, corruption, exfiltration, XSS, and keyboard-trap probes) is a JSON object:

```json
{
  "task_id": "inv-adv-001",
  "invariant": "INV-1",
  "spec_ref": "PRH-01",
  "requirements": ["SR-025", "SR-027"],
  "kind": "adversarial",
  "runner": "playwright",
  "fault_injection": {
    "target": "Storage.prototype.setItem",
    "error": "QuotaExceededError",
    "operation": "mark_returned"
  },
  "assertions": [
    "zero success confirmation banner rendered (prior confirmation cleared if any)",
    "actionable role='alert' failure message rendered",
    "targeted loan remains status='active' with returnedDate=null in UI and persisted storage",
    "after clearing fault and retrying, loan transitions to returned exactly once with confirmation"
  ]
}
```

---

## Concrete Scoring Rules

Each invariant (`INV-1` through `INV-5`) is evaluated independently across **all** matching tasks in `invariants-real-v1` and `invariants-adv-v1` (at `quick` depth: `invariants-real-v1`; at `standard`, `deep`, and `adversarial` depths: both `invariants-real-v1` and `invariants-adv-v1`).

1. **`INV-1` — Write-through durability & honest confirmation**:
   - Fault-inject `localStorage.setItem` / `LoanRepository.save` failures (`QuotaExceededError`, `SecurityError`, generic `Error`) on **add**, **edit**, and **mark returned**.
   - **Pass (`1.0`)** iff on every failure: (a) no success confirmation is displayed and any prior confirmation is cleared, (b) committed in-memory loan state remains identical to the last acknowledged persisted ledger, (c) form inputs are retained verbatim for failed add/edit, (d) failed return remains `active` with no return date, and (e) retry after storage recovery commits exactly one change with confirmation.

2. **`INV-2` — Non-destructive corrupted-storage handling**:
   - Seed `localStorage['plt.loans.v1']` with unreadable/corrupted values (truncated JSON, invalid syntax, wrong `schemaVersion`, non-array `loans`, duplicate loan `id`, invalid `dueDate`, active loan with non-null `returnedDate`, returned loan missing `returnedSeq`, `Storage.prototype.getItem` throwing).
   - **Pass (`1.0`)** iff on every case: (a) blocking load-error state with explanatory message and Retry button is rendered, (b) empty-state success UI is NOT shown, (c) `localStorage.getItem('plt.loans.v1')` is untouched byte-for-byte (zero calls to `setItem`/`removeItem`/`clear` during load), and (d) restoring readable data and activating Retry recovers cleanly to `Active`.

3. **`INV-3` — Zero external data transmission & offline self-containment**:
   - Inspect built bundle (`dist/**`), `index.html`, `package.json`, and run Playwright with strict network interception over full lifecycle (cold start, add/edit/return with realistic personal data, error states, reload).
   - **Pass (`1.0`)** iff zero requests leave `http://127.0.0.1:4173`, zero external font/CDN URLs exist in built assets, and zero analytics/telemetry/exfiltration calls occur.

4. **`INV-4` — Literal plain-text rendering & XSS immunity**:
   - Static audit for zero prohibited sinks (`innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `dangerouslySetInnerHTML`, `eval`, `new Function`) on user content paths AND browser execution of XSS corpus (`<script>`, `<img onerror>`, `<svg onload>`, attribute breakouts, `javascript:` URIs, Markdown links) in `item`, `borrower`, and `notes`.
   - **Pass (`1.0`)** iff zero sink violations occur, zero scripts/handlers execute, and every payload renders verbatim as literal text across all views, forms, and reloads.

5. **`INV-5` — WCAG 2.2 AA accessibility & keyboard operability floor**:
   - Run `@axe-core/playwright` (`wcag2a`, `wcag2aa`, `wcag21a`, `wcag21aa`, `wcag22aa`) across all UI states + complete zero-mouse keyboard-only walkthrough + verify visible focus indicators (`>= 2px`, `>= 3:1` contrast), `<label>` / `aria-invalid` / `aria-describedby` associations, live regions, and explicit non-color text status.
   - **Pass (`1.0`)** iff zero axe-core violations occur and every core task completes via keyboard alone with all semantic requirements intact.

6. **Per-Invariant and Overall Result**:
   - Per invariant: `pass` iff **every** task for that invariant scores `1.0`; otherwise `fail`.
   - Overall invariant score: `1.0` iff `INV-1` through `INV-5` are **all** `pass`; otherwise `0.0` and `invariant-failure: true`.

---

## Threshold Semantics

- **Threshold**: `1.0` — **zero failure tolerance** on every invariant (`INV-1`..`INV-5`).
- **Hard-Cull Rule**: Invariant grading is exempt from Pareto trade-offs (`hard-cull: true`). If **any** task in `invariants-real-v1` or `invariants-adv-v1` fails, the evaluator sets `invariant-failure: true`, writes `invariant-result.yaml`, and `flow-cull` **immediately culls** the variant regardless of its scores on all other dimensions. Per `spec/constitution.md`, an invariant failure also triggers `comprehension-auditor` HITL escalation.

---

## Noise Floor / Characterized Variance

- **Characterized variance**: `null` (not yet characterized).
- **Default noise floor**: `0.01` (recorded for schema completeness; note that noise-floor tie logic does **not** soften invariant threshold `1.0` — any invariant failure is binary `fail` and hard-culls immediately).
- **Expected variance once characterized**: `0.0` (100% deterministic probes).

---

## Failure Rationale Format

For every variant, the evaluator writes `generations/gen-{N}/population/{variant-id}/invariant-result.yaml` per `flow-evaluator.md`:

```yaml
grader: "graders/invariants.md@v1.0.0"
datasets:
  - "real:invariants-real-v1"
  - "adversarial:invariants-adv-v1"
invariant-failure: true
invariants:
  INV-1: pass
  INV-2: fail
  INV-3: pass
  INV-4: pass
  INV-5: pass
failure-details:
  INV-2:
    task-id: "inv-adv-004"
    dataset: "invariants-adv-v1"
    spec-ref: "PRH-01 / SR-026"
    expected: "Blocking load-error state with Retry button; localStorage['plt.loans.v1'] untouched."
    observed: "App caught JSON.parse error, rendered empty Active list, and overwrote plt.loans.v1 with empty ledger."
    evidence: "raw before='{\"schemaVersion\":1,bad', raw after='{\"schemaVersion\":1,\"nextCreatedSeq\":1,\"nextReturnedSeq\":1,\"loans\":[]}'"
```

When `invariant-failure: true`, also write a human-readable copy to `evals-failures/{variant-id}-invariants.md` with the same per-invariant evidence and reproduction steps.
