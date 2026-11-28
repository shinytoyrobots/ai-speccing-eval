---
version: "1.0.0"
dimension: performance
grader-type: deterministic
datasets:
  - performance-real-v1
threshold: 0.80
characterized-variance: null
effective-noise-floor: 0.01
---

# Grader Specification — Performance (`v1.0.0`)

## Metadata

- **Version**: `1.0.0`
- **Dimension**: `performance`
- **Requirements Covered**: `SR-102` (100-loan initial display `<= 2000 ms`), `SR-103` (100-loan save/return/filter UI feedback `<= 1000 ms`)
- **Grader Type**: Deterministic (Playwright browser timing benchmark against the production Vite preview build served at `http://127.0.0.1:4173`, executing 3 consecutive trials per task per `NFR-03`).

---

## Input Format

Each line in `evals/datasets/performance-real-v1.jsonl` is a JSON object with the schema:

```json
{
  "task_id": "perf-real-001",
  "requirements": ["SR-102"],
  "kind": "real",
  "seed_loan_count": 100,
  "operation": "initial_display",
  "trials": 3,
  "budget_ms": 2000,
  "stretch_ms": 500,
  "description": "Seed 100 valid PersistedLedgerV1 loans (mix of active, overdue, returned, with notes) into plt.loans.v1 and measure navigation-to-rendered-loan-list latency across 3 consecutive trials."
}
```

Supported `operation` values:
- `initial_display` (`SR-102`, budget `2000 ms`): navigation start (`performance.timing` / Playwright `page.goto`) until all matching Active loans from the 100-loan ledger are rendered in the DOM.
- `save_add` (`SR-103`, budget `1000 ms`): form submit activation until visible confirmation banner and new loan card appear in DOM.
- `save_edit` (`SR-103`, budget `1000 ms`): edit submit activation until visible confirmation banner and updated loan card appear in DOM.
- `mark_returned` (`SR-103`, budget `1000 ms`): "Mark returned" button activation until visible confirmation banner appears and loan leaves Active/Overdue.
- `view_filter_switch` (`SR-103`, budget `1000 ms`): filter view button activation (`Active` → `Overdue` → `Returned` → `All`) until the filtered/sorted list renders visibly.

---

## Concrete Scoring Rules

1. **Benchmark Harness Setup**:
   - Build production bundle (`npm run build`) and launch `npm run start` (`http://127.0.0.1:4173`).
   - Run Playwright Chromium with a clean browser context per trial, pre-seeding `localStorage['plt.loans.v1']` with 100 schema-valid loans (60 active including 20 overdue, 40 returned; realistic labels up to 80 code points and notes up to 500 code points).
   - Execute `trials` (minimum `3`) consecutive measured runs per task after verifying the preview server is warm and reachable. Record `[t_1, t_2, t_3]` and `max_ms = max(t_1, t_2, t_3)`, `p95_ms`, and `median_ms`.

2. **Per-Task Continuous Scoring (`0.0` to `1.0`)**:
   - Spec compliance requires **all 3 consecutive trials** to finish within `budget_ms` (`max_ms <= budget_ms`).
   - Scoring curve per task:
     - If `max_ms > budget_ms`: task **fails** spec SLA and scores `max(0.0, 0.5 * (budget_ms / max_ms))` (strictly `< 0.50`, flagging SLA breach).
     - If `max_ms <= stretch_ms` (e.g., `<= 500 ms` for `initial_display`, `<= 250 ms` for interactive actions): task passes with `1.0`.
     - If `stretch_ms < max_ms <= budget_ms`: linear interpolation between `0.80` (at `budget_ms`) and `1.0` (at `stretch_ms`):
       `score = 0.80 + 0.20 * ((budget_ms - max_ms) / (budget_ms - stretch_ms))`.

3. **Aggregate Dimension Score**:
   - `score = mean(task_scores)` across all tasks in `performance-real-v1`.
   - Record per-operation `max_ms`, `median_ms`, and `p95_ms` in `eval-result.yaml`.

---

## Threshold Semantics

- **Pass threshold**: `0.80` (every operation meeting `max_ms <= budget_ms` across all 3 consecutive trials yields at least `0.80`).
- **SLA breach rule**: Even if average score exceeds `0.80`, any single operation breaching `SR-102` (`> 2000 ms`) or `SR-103` (`> 1000 ms`) on any of the 3 trials is recorded as a task failure in `failures`.
- **Pareto role**: Non-gating Pareto dimension (tiebreaker weight `0.15`).

---

## Noise Floor / Characterized Variance

- **Characterized variance**: `null` (not yet characterized).
- **Default noise floor**: `0.01` (global floor until characterized via `flow-eval --characterize performance`).
- **Expected variance notes**: Browser timing benchmarks exhibit modest OS scheduling jitter on a local machine; characterizing variance (5 repeated benchmark suites against the same build) will prevent `flow-cull` from ranking variants on sub-10ms timing noise.

---

## Failure Rationale Format

Write any SLA breach or benchmark error to `evals-failures/{variant-id}-performance.md`:

```markdown
# Performance Failure Report — {variant-id}
- Grader: graders/performance.md@v1.0.0
- Dataset: performance-real-v1 ({passed}/{total})
- Aggregate score: {score}

## Failed Tasks

### {task_id} — {operation} ({requirements})
- **Budget**: <= {budget_ms} ms across {trials} consecutive trials
- **Measured trials (ms)**: [{t1}, {t2}, {t3}] (max: {max_ms} ms, median: {median_ms} ms)
- **Task score**: {task_score}
- **Root-cause hint**: {e.g., synchronous re-sorting on every keystroke, unmemoized 100-card render, or redundant JSON serialization}
```
