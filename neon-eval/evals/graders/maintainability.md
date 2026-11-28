---
version: "1.0.0"
dimension: maintainability
grader-type: hybrid
judge-model: "claude-sonnet-4-5"
datasets:
  - maintainability-real-v1
threshold: 0.70
characterized-variance: null
effective-noise-floor: 0.01
---

# Grader Specification — Maintainability (`v1.0.0`)

## Metadata

- **Version**: `1.0.0`
- **Dimension**: `maintainability`
- **Spec / Constitution Alignment**: `spec/constitution.md` Preferences (pure framework-free `src/domain/`, composition & discriminated unions, plain semantic HTML/CSS), `spec/spec.md` §Architectural context (TypeScript 5 `strict: true`, `noUncheckedIndexedAccess: true`, decoupled `domain/` / `storage/` / `ui/` / `app/` layers, zero runtime dependencies beyond `react` and `react-dom`).
- **Grader Type**: Hybrid — **70% Deterministic** static analysis + **30% LLM-as-judge** readability & architectural clarity audit.
  - At `quick` depth: runs deterministic checks only (normalized to `0..1`).
  - At `standard`, `deep`, and `adversarial` depths: runs deterministic checks + LLM-judge (`judge-model: claude-sonnet-4-5`; 5x resampled at `deep` depth).

---

## Input Format

Each line in `evals/datasets/maintainability-real-v1.jsonl` is a JSON object describing a static or architectural maintainability check:

```json
{
  "task_id": "maint-real-001",
  "kind": "real",
  "check_type": "deterministic",
  "metric": "domain_purity",
  "target_glob": "src/domain/**/*.ts",
  "rule": "Zero imports from react, react-dom, or browser globals (window, document, localStorage) inside src/domain/.",
  "weight": 0.20
}
```

- `check_type`: `"deterministic"` or `"llm-judge"`.

---

## Concrete Scoring Rules

### Part A — Deterministic Subscore (weight `0.70`, or `1.00` at `quick` depth)

1. **TypeScript Strictness & Type Hygiene (0.25 of Part A)**:
   - `tsconfig.json` enables `strict: true` and `noUncheckedIndexedAccess: true`.
   - `npx tsc --noEmit` passes with 0 errors.
   - Zero occurrences of `: any`, `as any`, `@ts-ignore`, or `@ts-expect-error` in `src/` (each occurrence deducts `0.10`, floor `0.0`).

2. **Layer Decoupling & Domain Purity (0.25 of Part A)**:
   - Pure domain modules (`src/domain/`) import zero React/DOM packages and access zero browser storage globals (`window`, `document`, `localStorage`).
   - Storage persistence is isolated behind a `LoanRepository` boundary (`src/storage/`) so UI and domain remain fault-injectable.
   - Production `dependencies` in `package.json` contain only `react` and `react-dom` (zero bloat/framework sprawl).

3. **Cyclomatic Complexity & Function Size (0.25 of Part A)**:
   - Compute per-function cyclomatic complexity across `src/**/*.{ts,tsx}` (ESLint `complexity` / AST check).
   - `p95 <= 10` and `max <= 15` → `1.0`; `p95 <= 12` and `max <= 20` → `0.8`; `p95 <= 15` → `0.6`; else `max(0.0, 0.6 - 0.05 * (p95 - 15))`.
   - Any file exceeding 400 non-empty lines deducts `0.10` (floor `0.0`).

4. **Prohibited Pattern & Hygiene Audit (0.25 of Part A)**:
   - Zero `Date.parse`, `new Date("YYYY-MM-DD")`, or `.toISOString()` on loan calendar dates in `src/`.
   - Zero UTF-16 `.length` checks applied to 80-char or 500-char limits (must use Unicode code-point counting such as `Array.from(v).length`).
   - Zero empty `catch {}` blocks swallowing storage errors.
   - Zero unused exports or dead files.

### Part B — LLM-as-Judge Subscore (weight `0.30` at `standard`+ depth)

- **Judge Model**: `claude-sonnet-4-5` (pinned as part of grader `v1.0.0`; measure unit token/wall-clock cost on one variant before running across a population per doctrine step 8).
- **Judge Prompt Contract**:
  > You are an independent TypeScript/React maintainability reviewer grading a `personal-lending-tracker` variant against `spec/spec.md` and `spec/constitution.md`. Inspect all files under `src/`. Score each of three criteria on `{0.0, 0.25, 0.5, 0.75, 1.0}` with concrete file/line citations:
  > 1. **Domain Model & Type Clarity**: Discriminated union for `ActiveLoan | ReturnedLoan`, explicit error/result types, self-documenting names.
  > 2. **State Machine & Write-Through Readability**: Can an engineer trace load → validate → lock → persist → commit/rollback in under 2 minutes without hidden side effects?
  > 3. **UI & CSS Modularity**: Plain semantic HTML components, clean prop boundaries, readable CSS custom properties with no magic-number hacks.
  > Return JSON `{ "domain_clarity": number, "state_readability": number, "ui_modularity": number, "score": number, "findings": [...] }`.
- `llm_score = (domain_clarity + state_readability + ui_modularity) / 3`.

### Aggregate Score

- At `quick` depth: `score = det_score`.
- At `standard`+ depth: `score = 0.70 * det_score + 0.30 * llm_score`.

---

## Threshold Semantics

- **Pass threshold**: `0.70`.
- **Pareto role**: Non-gating Pareto dimension (tiebreaker weight `0.15`).
- **Coupling feed**: The deterministic coupling/decoupling subscore also supplies the `coupling-delta` component for metastable stability assessment.

---

## Noise Floor / Characterized Variance

- **Characterized variance**: `null` (not yet characterized).
- **Default noise floor**: `0.01` (global floor until characterized via `flow-eval --characterize maintainability`).
- **Characterization priority**: High — because this grader includes an LLM-judge component at `standard`+ depth, run `flow-eval --characterize maintainability` (5x resample on one variant) before relying on narrow maintainability deltas in `flow-cull`.

---

## Failure Rationale Format

Write findings for any check scoring `< 0.70` to `evals-failures/{variant-id}-maintainability.md`:

```markdown
# Maintainability Failure Report — {variant-id}
- Grader: graders/maintainability.md@v1.0.0
- Depth: {quick|standard|deep}
- Aggregate score: {score} (deterministic: {det_score}, llm-judge: {llm_score|n/a})
- Metrics: cyclomatic-p95={p95}, max-file-lines={max_lines}, strict-ts={pass|fail}

## Findings

### {task_id} — {metric}
- **Type**: {deterministic|llm-judge}
- **Location**: `{file}:{line}`
- **Observed**: {specific violation or structural flaw}
- **Remediation**: {concrete refactoring guidance}
```
