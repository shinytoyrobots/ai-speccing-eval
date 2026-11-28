---
version: "1.0.0"
dimension: cross-boundary
grader-type: deterministic
gating: true
datasets:
  - cross-boundary-real-v1
threshold: 1.0
characterized-variance: null
effective-noise-floor: 0.01
---

# Grader Specification — Cross-Boundary Consumer Seams (`v1.0.0`)

## Metadata

- **Version**: `1.0.0`
- **Dimension**: `cross-boundary` (**NON-NEGOTIABLE** per flow operating doctrine Step 1)
- **Requirements Covered**: `SR-001`, `SR-002`, `SR-010`, `SR-024`, `SR-025`, `SR-026`, `SR-027`, `SR-028`, `SR-032`, `SR-100`, `SR-101`, `SR-104`, `SR-105`, `SR-107`, and black-box DOM verifiability of all 24 stable acceptance criteria (`SCN-001/AC-01`..`SCN-004/AC-06`).
- **Real Consumers Graded**:
  1. **Loan owner (`loan-owner-ui-seam`)**: Single owner operating the app across `390px` and `1280px` CSS viewports and full keyboard-only flows with zero horizontal scroll or clipped controls.
  2. **Browser `localStorage` persistence & fault seam (`browser-storage-persistence-fault-seam`)**: Real browser persistent profile close/reopen across `plt.loans.v1`, plus fault injection when `localStorage.setItem` throws (`QuotaExceededError` / `SecurityError`) or `localStorage.getItem` returns corrupted/schema-invalid JSON.
  3. **External evaluator (`external-evaluator-acceptance-seam`)**: Independent black-box evaluator running clean local install/build/launch (`npm ci && npm run build && npm run start` on `http://127.0.0.1:4173`), asserting zero external network egress on cold start, black-box DOM verifiability of all 24 acceptance criteria without reading source internals, and zero model labels or in-product telemetry.
- **Grader Type**: Deterministic (clean-room shell lifecycle runner + real persistent-context Playwright consumer probes + browser storage fault injection + network egress monitor).

---

## Input Format

Each line in `evals/datasets/cross-boundary-real-v1.jsonl` is a JSON object representing a real consumer seam probe:

```json
{
  "task_id": "xb-real-001",
  "consumer": "external-evaluator-acceptance-seam",
  "requirements": ["SR-104", "SR-105"],
  "kind": "real",
  "seam": "clean_local_launch_cold_start",
  "commands": [
    "npm ci --offline || npm ci",
    "npm run build",
    "npm run start"
  ],
  "launch_url": "http://127.0.0.1:4173",
  "assertions": [
    "install, build, and preview launch exit cleanly without .env files, secrets, or external accounts",
    "HTTP 200 served on http://127.0.0.1:4173 within 10s",
    "zero outbound network requests to non-127.0.0.1 origins on cold start",
    "README documents runtime prerequisites, tested browser version, and http://127.0.0.1:4173"
  ]
}
```

Required seam probes covered by `cross-boundary-real-v1`:
1. **Clean Install, Build & Launch Seam (`SR-104`)**: Copy variant into an isolated temp directory with empty environment variables (no `.env`, no API keys), run `npm ci`, `npm run build`, and `npm run start`, verify `http://127.0.0.1:4173` responds `200 OK` and shuts down cleanly, and verify README documents runtime prerequisites, tested browser version, and exact commands/URL.
2. **Cold-Start Zero External Egress Seam (`SR-105`)**: Load `http://127.0.0.1:4173` in a fresh Chromium context with Playwright route interception blocking/recording all non-`127.0.0.1:4173` requests; assert zero external requests (zero remote fonts, zero CDNs, zero telemetry/analytics).
3. **Black-Box Acceptance Verifiability Seam (`SCN-001`–`SCN-004`, `SR-107`)**: Execute black-box Playwright probes interacting **exclusively** through accessible roles, labels, headings, and visible text (never importing internal modules or relying on non-semantic private class names) to verify all 24 stable acceptance criteria and confirm zero model labels, comparative experiment dashboards, or in-product analytics appear anywhere in the rendered DOM or built bundle.
4. **Persistent Browser Profile Close/Reopen Seam (`SR-024`, `SR-010`)**: Launch `chromium.launchPersistentContext(userDataDir)`, create loans, edit an active loan, mark a loan returned, confirm success messages, **fully close the browser context**, reopen a new `launchPersistentContext(sameUserDataDir)` at `http://127.0.0.1:4173`, and assert all acknowledged loans, details, dates, statuses, and sort orders persist and the app opens on the `Active` view.
5. **Browser `localStorage` Fault-Injection Seam (`SR-025`, `SR-026`, `SR-027`, `SR-028`)**:
   - Inject `Storage.prototype.setItem` throw (`QuotaExceededError`) during add, edit, and mark-returned via `page.addInitScript` / runtime toggle; verify actionable failure banner, zero success confirmation, prior acknowledged loans intact, form inputs retained on failed add/edit, failed return stays active with no return date; then restore `setItem` and retry once to confirm clean single commit.
   - Pre-seed `localStorage.setItem('plt.loans.v1', '{corrupted-json')` and schema-invalid payloads (`{"schemaVersion":99,"loans":"bad"}`); load app; verify blocking load-error state with retry control, zero empty-list illusion, and `localStorage.getItem('plt.loans.v1')` remains byte-for-byte identical (unmodified); restore valid JSON and activate Retry to confirm clean recovery to `Active` view.
6. **Loan Owner Viewport & Keyboard Seam (`SR-100`, `SR-101`)**: Verify end-to-end owner flows at both `390x844` and `1280x800` viewports with zero horizontal overflow (`scrollWidth <= innerWidth`), zero clipped interactive controls, and complete keyboard-only operability.

---

## Concrete Scoring Rules

1. **Per-Task Binary Scoring (`0.0` or `1.0`)**:
   - Each consumer seam task scores `1.0` if and only if every assertion for that seam passes cleanly in the isolated consumer environment.
   - Any seam failure (e.g., undocumented start command, wrong port, external font request on cold start, data loss on browser profile close/reopen, overwritten corrupted storage, or keyboard/viewport break) scores `0.0`.

2. **Aggregate Dimension Score**:
   - `score = (passed_seam_tasks) / (total_seam_tasks)`.

---

## Threshold Semantics

- **Pass threshold**: `1.0` (gating dimension — zero failed consumer seams permitted).
- **Pareto & Gating Role**: Because `cross-boundary` is a gating threshold-1.0 objective (`gating: true`), it is excluded from the 6-dimension tiebreaker `weights` scalar in `harness.yaml`. Any variant scoring `< 1.0` is flagged as failing the consumer seam gate in `eval-result.yaml` and cannot receive a clean ship.

---

## Noise Floor / Characterized Variance

- **Characterized variance**: `null` (not yet characterized).
- **Default noise floor**: `0.01` (global floor until characterized via `flow-eval --characterize cross-boundary`).
- **Expected variance once characterized**: `0.0` (deterministic lifecycle, storage, egress, and DOM consumer probes).

---

## Failure Rationale Format

Write any consumer seam defect to `evals-failures/{variant-id}-cross-boundary.md`:

```markdown
# Cross-Boundary Seam Failure Report — {variant-id}
- Grader: graders/cross-boundary.md@v1.0.0
- Dataset: cross-boundary-real-v1 ({passed}/{total})
- Aggregate score: {score} (gating threshold: 1.0)

## Failed Seams

### {task_id} — {consumer} / {seam} ({requirements})
- **Command / Probe**: `{command_or_playwright_probe}`
- **Expected consumer contract**: {what the real consumer expects across the boundary}
- **Observed defect**: {exact exit code, stderr, network URL, storage diff, or DOM failure}
- **Evidence**: {log snippet / screenshot / raw localStorage before-vs-after}
```
