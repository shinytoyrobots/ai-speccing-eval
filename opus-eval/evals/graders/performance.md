---
grader: performance
version: "0.1.0"
suite-version: "0.1.0"
---

# Performance grader
**Input:** built app, `fixtures/loans-100.json` (70 active/35 overdue/30 returned/100 all), dataset `performance-real-v1` (empty; probes are defined here).
**Procedure (Playwright, fresh context, seed via `addInitScript`, 3 trials each, every trial must pass):**
- SR-109: `t0` before `page.goto`; stop when 70 rows visible in Active. Pass < 2000 ms.
- SR-110: click "Overdue (35)" until 35 rows visible with `aria-pressed="true"`; Save click until "Loan saved." visible; return confirm click until "Marked returned." visible. Each < 1000 ms.
- Run under `vite preview` build only (never `dev`).
**Scoring:** score = passed trials / 12 (1 load + 3 actions, 3 trials each = 12). Report median and max ms per probe.
**Threshold:** 0.80 dimension; SR-109/110 mappings 0.95 (a single failed trial of 12 = 0.917 fails the SR mapping, passes the dimension).
**Output:** timings table in `evals-failures/{variant}-performance.md`. Re-run once on a failure to record variance, but report the first run as the score.
