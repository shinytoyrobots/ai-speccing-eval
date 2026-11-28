---
version: "1.0.0"
dimension: correctness
grader-type: deterministic
datasets:
  - correctness-real-v1
  - correctness-adv-v1
threshold: 0.95
characterized-variance: null
effective-noise-floor: 0.01
---

# Grader Specification — Correctness (`v1.0.0`)

## Metadata

- **Version**: `1.0.0`
- **Dimension**: `correctness`
- **Scenarios Covered**: `SCN-001` (tasks 1–7), `SCN-002` (tasks 8–13), `SCN-003` (tasks 14–18), `SCN-004` (tasks 19–24)
- **Requirements Covered**: `SR-001` through `SR-034`
- **Grader Type**: Deterministic (automated Vitest domain/storage/component test runner + Playwright E2E behavioral assertions against `http://127.0.0.1:4173`). No LLM-judge component is required because all 24 acceptance criteria and 31 functional requirements are machine-verifiable against DOM state, `localStorage`, and domain outputs.

---

## Input Format

Each line in `evals/datasets/correctness-real-v1.jsonl` (scenario-derived tasks 1–24 + realistic flows) and `evals/datasets/correctness-adv-v1.jsonl` (adversarial boundary & edge cases) is a JSON object with the schema:

```json
{
  "task_id": "cor-real-001",
  "task_number": 1,
  "scenario": "SCN-001",
  "ac": "SCN-001/AC-01",
  "requirements": ["SR-001", "SR-010"],
  "kind": "real",
  "runner": "playwright",
  "preconditions": {
    "storage_key": "plt.loans.v1",
    "initial_storage": null,
    "local_date": "2026-11-28",
    "timezone": "America/Los_Angeles"
  },
  "steps": [
    "Navigate to http://127.0.0.1:4173 with empty localStorage",
    "Verify Active tab is pressed/selected, loan list is empty, and add-first-loan control is visible"
  ],
  "assertions": [
    "zero pre-populated sample loans rendered",
    "Active view selected by default",
    "accessible control to add first loan is visible and enabled"
  ]
}
```

- `runner`: `"vitest"` (domain/repository unit & integration harness) or `"playwright"` (real browser E2E against built preview server `http://127.0.0.1:4173`).
- `kind`: `"real"` or `"adversarial"`.

---

## Concrete Scoring Rules

1. **Build & Test Execution Gate**:
   - Run `tsc --noEmit` and `npm run build` in the variant's implementation directory. If TypeScript compilation or Vite production bundling fails, every task scores `0.0` (aggregate `0.0`).
   - Execute Vitest (`npx vitest run`) and Playwright (`npx playwright test`) against the built variant served via `vite preview --host 127.0.0.1 --port 4173 --strictPort`.

2. **Per-Task Binary Scoring (`0.0` or `1.0`)**:
   - A task scores `1.0` if and only if **all** assertions in the task pass with zero uncaught console errors or unhandled page exceptions.
   - Any assertion failure, timeout, or runtime exception scores `0.0` for that task.

3. **Required Behavioral Verification Domains**:
   - **Recording & Validation (`SR-001`–`SR-008`)**: empty Active initial state with zero sample loans; trimmed item/borrower labels (`1..80` Unicode code points via `Array.from(v).length`, never UTF-16 `.length`); untrimmed notes (`0..500` Unicode code points, whitespace/newlines preserved); valid Gregorian `YYYY-MM-DD` due date (leap-year `2024-02-29` valid, `2026-02-29` / `2026-04-31` invalid, past dates allowed); field-specific error messages + retained entered inputs on validation failure; deliberate duplicate loans stored with distinct immutable IDs; cancel discards inputs.
   - **Views, Overdue & Sorting (`SR-009`–`SR-017`)**: `Active` default on every open/reload; `isOverdue = status === 'active' && dueDate < localToday` strictly by timezone-free local calendar date (verified across `TZ=America/Los_Angeles`, `TZ=UTC`, `TZ=Pacific/Kiritimati`); exact membership across `Active`, `Overdue`, `Returned`, `All`; deterministic sort comparators (`Active`/`Overdue`: due date asc then `createdSeq` asc; `Returned`: `returnedSeq` desc then `createdSeq` desc; `All`: `createdSeq` desc); explicit text status and `YYYY-MM-DD` due/return dates; view-specific empty states naming the active view; overdue recomputation on open, view switch, `focus`, `visibilitychange` (`visible`), and save without mutating `dueDate`; literal full-notes inspection.
   - **Editing & Returning (`SR-018`–`SR-023`)**: active loan edit targets only the matching immutable `id` (even when identical-label duplicates exist) and preserves `createdSeq`; cancel edit leaves original intact; invalid edit enforces identical validation rules and retains inputs; mark returned sets `status: 'returned'`, local `returnedDate`, monotonic `returnedSeq`, moves out of `Active`/`Overdue` into `Returned`/`All`; returned loans are inspectable only and reject any edit, return-again, reopen, or delete mutation.
   - **Durability, Failure Handling, Form Exclusivity & Concurrency (`SR-024`–`SR-034`)**: reload/reopen persistence returning to `Active`; write-through commit before confirmation; storage write failure rollback with actionable error, no success banner, retained form inputs or still-active loan; non-destructive load error on corrupted/invalid `plt.loans.v1` JSON locking header/view/mutation controls with working retry (and remaining blocked on failed retry, `SR-032`); transient failure retry commits once; synchronous double-submit lock (`submittingRef` + disabled controls) preventing duplicate creation on rapid double-activation; literal plain-text rendering of markup-like strings; post-add view switch to `Active` when current view excludes the new loan (`SR-033`); single-form exclusivity disabling header Add and card Edit/Mark returned controls while the form is open (`SR-034`).

4. **Aggregate Dimension Score**:
   - Compute subscores separately:
     - `real_score = (passed_real_tasks) / (total_real_tasks)`
     - `adv_score = (passed_adv_tasks) / (total_adv_tasks)`
   - At `quick` depth (real dataset only): `score = real_score`.
   - At `standard`, `deep`, and `adversarial` depths: `score = min(real_score, adv_score)` so high real-dataset performance cannot mask adversarial boundary failures (Goodhart mitigation).

---

## Threshold Semantics

- **Pass threshold**: `0.95` on **both** `correctness-real-v1` and `correctness-adv-v1` (at `standard`+ depth).
- **Scenario binding**: Every scenario (`SCN-001`–`SCN-004`) carries a `1.0` conformance mapping target; failing any of the 24 acceptance criteria is recorded in `failures` and surfaced in `eval-result.yaml` and `evals-failures/{variant-id}-correctness.md`.
- **Pareto role**: Non-gating primary Pareto dimension (tiebreaker weight `0.35`). Note that failures on tasks overlapping `INV-1`–`INV-5` are separately hard-culled by `graders/invariants.md`.

---

## Noise Floor / Characterized Variance

- **Characterized variance**: `null` (not yet characterized).
- **Default noise floor**: `0.01` (global protocol default; `flow-cull` treats per-dimension deltas `<= 0.01` as ties until `flow-eval --characterize correctness` is run).
- **Expected variance once characterized**: `0.0` (fully deterministic runner). Any non-zero variance across repeated runs indicates test flakiness (e.g., race conditions in Playwright waits or clock mocks) and must be fixed rather than absorbed into the noise floor.

---

## Failure Rationale Format

When any task fails, write a structured report to `evals-failures/{variant-id}-correctness.md`:

```markdown
# Correctness Failure Report — {variant-id}
- Grader: graders/correctness.md@v1.0.0
- Datasets: correctness-real-v1 ({passed}/{total}), correctness-adv-v1 ({passed}/{total})
- Aggregate score: {score} (real: {real_score}, adversarial: {adv_score})

## Failed Tasks

### {task_id} — {ac} ({requirements})
- **Dataset**: {real|adversarial}
- **Runner**: {vitest|playwright}
- **Expected**: {concise assertion expectation}
- **Observed**: {actual DOM/storage/return value or stack trace excerpt}
- **Evidence**: {test file/line, screenshot path or stdout snippet}
- **Root-cause hint**: {1-sentence diagnostic pointing to domain/storage/UI boundary}
```
