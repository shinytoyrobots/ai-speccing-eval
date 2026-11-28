---
grader: maintainability
version: "0.1.0"
suite-version: "0.1.0"
---

# Maintainability grader
**Input:** variant `src/`, `tests/`, `package.json`, spec T1/T3 module layout. Dataset `maintainability-real-v1` (empty).
**Checks (each 0/1; score = mean):**
1. `npx tsc -b` passes with `"strict": true`; no `any`, `@ts-ignore`, `@ts-expect-error` in `src/` (grep).
2. Module layout matches T3 exactly (files exist; `localStorage` referenced only in `src/storage/repository.ts`: `grep -rl localStorage src/`).
3. Domain files (`src/domain/*`) import nothing from `react`, `ui/` or `storage/`; only `today()` reads the clock; none call `crypto`.
4. Signatures in T3 present with exact names (grep exports).
5. `npm test` exits 0; test files listed in T16 exist.
6. Exactly one CSS file `src/styles.css`; no `style=` JSX attribute (grep).
7. No source file over 300 lines; no function over 60 lines (heuristic via line counts).
8. `package-lock.json` committed; dev deps within T1 allowed list.
**Threshold:** 0.70. Report failed checks with file paths in `evals-failures/{variant}-maintainability.md`.
**Stochasticity:** deterministic.
