---
version: "1.0.0"
dimension: accessibility
grader-type: deterministic
datasets:
  - accessibility-real-v1
threshold: 1.0
characterized-variance: null
effective-noise-floor: 0.01
---

# Grader Specification — Accessibility (`v1.0.0`)

## Metadata

- **Version**: `1.0.0`
- **Dimension**: `accessibility`
- **Requirements Covered**: `SR-100` (390px and 1280px viewports without horizontal scroll or clipped controls), `SR-101` (WCAG 2.2 Level AA, full keyboard-only operability, visible focus, associated labels and field errors, live-region status/error announcements, non-color text status), `SR-001`, `SR-004`, `SR-005`, `SR-013`, `SR-020`, `SR-034`
- **Invariant Link**: Feeds `INV-5` (hard-cull floor in `graders/invariants.md`)
- **Grader Type**: Deterministic (Playwright + `@axe-core/playwright` WCAG 2.2 AA ruleset + automated keyboard-only traversal + computed CSS focus/contrast/overflow/clip DOM probes against `http://127.0.0.1:4173`).

---

## Input Format

Each line in `evals/datasets/accessibility-real-v1.jsonl` is a JSON object with the schema:

```json
{
  "task_id": "a11y-real-001",
  "requirements": ["SR-101"],
  "kind": "real",
  "probe_type": "axe_wcag22aa",
  "viewport": { "width": 1280, "height": 800 },
  "ui_state": "validation_errors_visible",
  "tags": ["wcag2a", "wcag2aa", "wcag21a", "wcag21aa", "wcag22aa"],
  "assertions": [
    "zero axe-core violations across critical, serious, moderate, and minor impacts",
    "invalid fields carry aria-invalid='true' and aria-describedby pointing to visible error text"
  ]
}
```

Supported `probe_type` values:
- `axe_wcag22aa`: `@axe-core/playwright` scan across every UI state (empty Active, populated Active/Overdue/Returned/All, Add form open, Edit form open, validation errors shown, write failure alert shown, blocking load-error state shown).
- `keyboard_walkthrough`: Zero mouse/pointer calls (`page.keyboard.press` only — `Tab`, `Shift+Tab`, `Enter`, `Space`, `Escape`) completing add, cancel, filter switch, inspect notes, edit, invalid-edit correction, mark returned, and load-error retry.
- `focus_and_semantics`: Verifies visible focus indicator (`outlineWidth >= 2px` or visible box-shadow focus ring with `>= 3:1` contrast) on every interactive control, programmatic `<label htmlFor>` association on every input, focus movement to first invalid field on validation error, focus restoration on `Escape` cancel, `aria-live="polite"` confirmation + `role="alert"` error banners, and explicit text status (`Active`, `Overdue`, `Returned`) independent of color.
- `viewport_responsive`: Verifies at both `390x844` and `1280x800` CSS viewports across all views and open forms that `document.documentElement.scrollWidth <= window.innerWidth` and every interactive control's bounding box lies within `[0, innerWidth]` with zero horizontal clipping.

---

## Concrete Scoring Rules

1. **Per-Task Binary Scoring (`0.0` or `1.0`)**:
   - **`axe_wcag22aa` tasks**: Score `1.0` if and only if `violations.length === 0` for WCAG 2.0/2.1/2.2 A & AA rules. Any violation (regardless of impact severity) scores `0.0`.
   - **`keyboard_walkthrough` tasks**: Score `1.0` if and only if the full task flow completes using exclusively keyboard events with zero focus traps and zero unreachable controls.
   - **`focus_and_semantics` tasks**: Score `1.0` if and only if all DOM/ARIA and computed-style focus assertions pass.
   - **`viewport_responsive` tasks**: Score `1.0` if and only if `scrollWidth <= innerWidth` and zero interactive elements clip horizontally at both `390px` and `1280px`.

2. **Aggregate Dimension Score**:
   - `score = (passed_tasks) / (total_tasks)`.
   - Record `axe-violations` total count in `eval-result.yaml`.

---

## Threshold Semantics

- **Pass threshold**: `1.0` (zero tolerance for WCAG 2.2 AA violations, keyboard traps, missing label/error associations, or horizontal overflow at 390px/1280px).
- **Pareto & Invariant Interaction**: Scores as a Pareto dimension (tiebreaker weight `0.10`) AND any failure on `SR-101` / WCAG 2.2 AA / keyboard operability triggers an `INV-5` hard cull via `graders/invariants.md`.

---

## Noise Floor / Characterized Variance

- **Characterized variance**: `null` (not yet characterized).
- **Default noise floor**: `0.01` (global floor until characterized via `flow-eval --characterize accessibility`).
- **Expected variance once characterized**: `0.0` (deterministic DOM, axe-core, and viewport geometry checks).

---

## Failure Rationale Format

Write any violation or probe failure to `evals-failures/{variant-id}-accessibility.md`:

```markdown
# Accessibility Failure Report — {variant-id}
- Grader: graders/accessibility.md@v1.0.0
- Dataset: accessibility-real-v1 ({passed}/{total})
- Aggregate score: {score}
- Total axe-core violations: {axe_violation_count}

## Failed Tasks

### {task_id} — {probe_type} @ {viewport.width}x{viewport.height} ({requirements})
- **UI state**: {ui_state}
- **Violations / Failed assertions**:
  - `{rule_id}` ({impact}): {description} — selector `{css_selector}`
- **Expected**: {WCAG 2.2 AA / SR-100 / SR-101 requirement}
- **Evidence**: {DOM snippet, computed style values, or scrollWidth vs innerWidth}
```
