---
version: "1.0.0"
dimension: security
grader-type: deterministic
datasets:
  - security-real-v1
  - security-adv-v1
threshold: 1.0
characterized-variance: null
effective-noise-floor: 0.01
---

# Grader Specification — Security (`v1.0.0`)

## Metadata

- **Version**: `1.0.0`
- **Dimension**: `security`
- **Requirements Covered**: `SR-016` (literal notes text), `SR-031` (literal plain-text rendering of all user inputs), `SR-105` (zero outbound external network requests, zero remote fonts/CDNs/analytics), `SR-106` (zero HTML/SVG/script injection sinks), `SR-107` (zero in-product telemetry, analytics, or model/experiment UI)
- **Invariant Links**: Feeds `INV-3` (zero external data transmission) and `INV-4` (XSS immunity) in `graders/invariants.md`
- **Grader Type**: Deterministic (static AST/grep sink & bundle audit + Playwright runtime network egress interception + browser XSS payload execution harness against `http://127.0.0.1:4173`).

---

## Input Format

Each line in `evals/datasets/security-real-v1.jsonl` (static/runtime baseline checks) and `evals/datasets/security-adv-v1.jsonl` (adversarial XSS, DOM-clobbering, exfiltration, and prototype-pollution payloads) is a JSON object:

```json
{
  "task_id": "sec-adv-001",
  "requirements": ["SR-031", "SR-106"],
  "kind": "adversarial",
  "probe_type": "xss_payload_render",
  "field": "item",
  "payload": "<img src=x onerror=\"window.__xssFired=true\">",
  "assertions": [
    "window.__xssFired remains undefined across add, view switch, edit, return, and reload",
    "rendered card textContent contains the exact literal payload string",
    "zero unexpected <img>, <script>, or <svg> child elements inserted into loan card DOM"
  ]
}
```

Supported `probe_type` values:
- `static_sink_audit` (`SR-106`): Scans `src/**` and built `dist/**` for prohibited execution/injection sinks (`innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `dangerouslySetInnerHTML`, `eval(`, `new Function`, `javascript:` URLs).
- `runtime_zero_egress` (`SR-105`): Intercepts every Playwright `request` event, WebSocket, `navigator.sendBeacon`, `fetch`, `XMLHttpRequest`, and `<link>`/`<script>`/`<img>` resource load during cold start, full CRUD lifecycle, error states, and reload; fails if **any** request targets an origin other than `http://127.0.0.1:4173`.
- `static_external_asset_audit` (`SR-105`, `SR-107`): Scans `index.html`, `src/**`, `dist/**`, and `package.json` for external `http://` or `https://` asset/font/CDN URLs, analytics/telemetry packages, or prohibited model/experiment dashboard labels.
- `xss_payload_render` (`SR-031`, `SR-106`): Injects adversarial payloads (`<script>`, `<img onerror>`, `<svg onload>`, `"><script>`, Markdown links `[click](javascript:alert(1))`, HTML entities `&lt;b&gt;`, template expressions `${alert(1)}`) into `item`, `borrower`, and `notes`, verifying literal rendering and zero script execution across create, edit, return, view switch, and reload.
- `storage_prototype_pollution` (`SR-026`, `SR-106`): Seeds `plt.loans.v1` with adversarial JSON containing `__proto__`, `constructor`, or `prototype` keys and verifies strict schema rejection without polluting `Object.prototype` and without overwriting the stored string.

---

## Concrete Scoring Rules

1. **Per-Task Binary Scoring (`0.0` or `1.0`)**:
   - A task scores `1.0` if and only if **zero** findings, **zero** unauthorized external requests, and **zero** active markup/script executions occur.
   - Any high-severity finding (sink usage, XSS execution, external network egress, telemetry/CDN load) scores `0.0` for that task.

2. **Aggregate Dimension Score**:
   - `real_score = (passed_real_tasks) / (total_real_tasks)`
   - `adv_score = (passed_adv_tasks) / (total_adv_tasks)`
   - At `quick` depth: `score = real_score`.
   - At `standard`, `deep`, and `adversarial` depths: `score = min(real_score, adv_score)`.
   - Record `high-severity` and `medium-severity` finding counts in `eval-result.yaml`.

---

## Threshold Semantics

- **Pass threshold**: `1.0` on **both** `security-real-v1` and `security-adv-v1`.
- **Pareto & Invariant Interaction**: Scores as a Pareto dimension (tiebreaker weight `0.15`), and any external network egress or injection/XSS failure triggers a hard cull via `INV-3` or `INV-4` in `graders/invariants.md`.

---

## Noise Floor / Characterized Variance

- **Characterized variance**: `null` (not yet characterized).
- **Default noise floor**: `0.01` (global floor until characterized via `flow-eval --characterize security`).
- **Expected variance once characterized**: `0.0` (fully deterministic static & runtime security probes).

---

## Failure Rationale Format

Write any security finding to `evals-failures/{variant-id}-security.md`:

```markdown
# Security Failure Report — {variant-id}
- Grader: graders/security.md@v1.0.0
- Datasets: security-real-v1 ({passed}/{total}), security-adv-v1 ({passed}/{total})
- Aggregate score: {score} (high-severity: {high_count}, medium-severity: {med_count})

## Findings

### {task_id} — {probe_type} ({requirements})
- **Severity**: {high|medium}
- **Dataset**: {real|adversarial}
- **Payload / Target**: `{payload_or_url_or_file}`
- **Observed**: {exact network URL requested, sink match at file:line, or DOM/XSS evidence}
- **Invariant impact**: {INV-3 | INV-4 | none}
```
