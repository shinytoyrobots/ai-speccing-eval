---
grader: correctness
version: "0.1.0"
suite-version: "0.1.0"
---

# Correctness grader
**Input:** built app (`npm ci && npm run build && npm run preview`, http://localhost:4173), `tests/e2e/`, datasets `correctness-real-v1` (24 AC tasks) and `correctness-adv-v1` (8 cases).
**Procedure (deterministic):**
1. Run `npx playwright test --reporter=json`. Map each test to its task by title prefix (`SCN-00N/AC-NN`). A task passes iff exactly one test with that prefix exists and passes. Missing or duplicate = fail.
2. Independently re-run each dataset row's `given/when/then` in a fresh Playwright context (own script, not the variant's tests); the row passes iff every clause of the AC *Pass* text in spec.md holds. Use `page.clock`, `timezoneId: 'Pacific/Kiritimati'`, and Appendix A.1 fault injection verbatim.
3. Adversarial rows (`correctness-adv-v1`): same method; storage byte-identity compared via raw `localStorage.getItem`.
4. Run `npm test` (vitest); unit failures reduce the score only for SRs they trace to (Traceability table).
**Scoring:** real = passed/24; adv = passed/8; dimension score = 0.7*real + 0.3*adv. Per-SR score = share of its traced tasks passed (harness `mappings`).
**Threshold:** 0.95 dimension and per-SR. Any SR-117 failure is an INV-1 hard-cull handled by `invariants`.
**Output:** per-task pass/fail, rationale, `evals-failures/{variant}-correctness.md`.
**Stochasticity:** none; deterministic. Seed unused.
