---
version: "1.0.0"
dimension: cost
grader-type: deterministic
datasets: []
threshold: 0.50
characterized-variance: null
effective-noise-floor: 0.01
---

# Grader Specification — Cost (`v1.0.0`)

## Metadata

- **Version**: `1.0.0`
- **Dimension**: `cost`
- **Constitution Alignment**: `spec/constitution.md` §Budgets (`weight-class: light`, `token-budget-per-variant: 150000`, `token-budget-per-generation: 500000`) and `flow-eval-protocol.md` §Dimensions (`cost`).
- **Datasets**: `[]` (harness-tracking only — consumes observed generation and evaluation token telemetry recorded by the orchestrator and evaluator, not an external JSONL task dataset).
- **Grader Type**: Deterministic (token counter & budget ratio formula).

---

## Input Format

Consumes a harness-supplied JSON/YAML accounting payload for the variant being scored:

```yaml
variant: "gen-1/population/var-1"
budget-per-variant: 150000          # from spec/constitution.md
budget-per-generation: 500000       # from spec/constitution.md
tokens-to-generate: 92000           # observed generation tokens for this variant
tokens-to-evaluate: 18000           # observed evaluation tokens for this variant
precision: "transcript-parse"       # variant-count-x-tier-weight | operator-cost | transcript-parse
elapsed-ms: 145000
```

- If `tokens-to-generate` is missing (`null`), the grader falls back to the orchestrator's `variant-count-x-tier-weight` estimate and records `precision: "variant-count-x-tier-weight"` honestly in `eval-result.yaml` without overclaiming.

---

## Concrete Scoring Rules

1. **Total Variant Token Spend**:
   - `total_tokens = tokens_to_generate + tokens_to_evaluate`
   - `budget = constitution.token-budget-per-variant` (`150000` tokens for `personal-lending-tracker` light class).
   - `ratio = total_tokens / budget`.

2. **Piecewise Budget Score (`0.0` to `1.0`)**:
   - `ratio <= 0.50` (`<= 75,000` tokens): `score = 1.0`
   - `0.50 < ratio <= 1.00` (`75,001` to `150,000` tokens): linear decay from `1.0` to `0.50`:
     `score = 1.0 - (ratio - 0.50)`
   - `1.00 < ratio <= 1.50` (`150,001` to `225,000` tokens): steeper decay from `0.50` to `0.0`:
     `score = max(0.0, 0.50 - (ratio - 1.00))`
   - `ratio > 1.50` (`> 225,000` tokens): `score = 0.0`

3. **Generation Budget Advisory Check**:
   - The grader also computes `generation_projected_total` across the current generation against `token-budget-per-generation` (`500000`). Breaching the generation budget does not zero an individual variant's score below its own `ratio` curve, but appends an advisory warning in `eval-result.yaml` for the orchestrator.

---

## Threshold Semantics

- **Pass threshold**: `0.50` (equivalent to `total_tokens <= token-budget-per-variant`, i.e., `<= 150,000` tokens).
- **Pareto role**: Non-gating Pareto dimension (tiebreaker weight `0.10`). Cost never vetoes a variant on its own; instead it exposes token-heavy variants against leaner peers on the Pareto front.

---

## Noise Floor / Characterized Variance

- **Characterized variance**: `null` (not yet characterized).
- **Default noise floor**: `0.01` (global floor until characterized via `flow-eval --characterize cost`).
- **Expected variance once characterized**: `0.0` for deterministic arithmetic over recorded token counts (subject only to the recorded `precision` tag).

---

## Failure Rationale Format

When a variant scores `< 0.50` (exceeds `token-budget-per-variant`), write `evals-failures/{variant-id}-cost.md`:

```markdown
# Cost Budget Report — {variant-id}
- Grader: graders/cost.md@v1.0.0
- Aggregate score: {score} (threshold: 0.50)
- Precision: {precision}
- Budget per variant: {budget} tokens
- Observed spend: {total_tokens} tokens (generate: {tokens_to_generate}, evaluate: {tokens_to_evaluate})
- Budget ratio: {ratio}x

## Rationale
- Variant exceeded the light-class per-variant token budget by {overage_tokens} tokens ({overage_pct}%).
- Breakdown driver: {generation-heavy | evaluation-heavy | both}.
```
