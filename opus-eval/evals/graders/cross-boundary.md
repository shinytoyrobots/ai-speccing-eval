---
grader: cross-boundary
version: "0.1.0"
suite-version: "0.1.0"
---

# Cross-boundary grader
Grades the artifact against its real consumers (seams in-repo tests cannot see). Dataset `cross-boundary-real-v1` (XB-01..XB-05). Covers SR-111, SR-112 (NFR-04) and the persisted-document seam.
**Consumers and probes:**
- **external-evaluator-launch (XB-01, XB-02):** fresh `git clone` into an empty temp dir; execute only commands copied from README (`npm ci && npm run build && npm run preview`); open http://localhost:4173. Assert README contains Node >=22, npm, URL, tested Chromium version, Appendix A.1-A.5 procedures, and the no-credentials statement (grep). Execute A.1-A.5 snippets verbatim via Playwright `page.evaluate` and compare to documented outcomes.
- **browser-profile-document (XB-03, XB-04):** persistent context on a fixed `userDataDir`: add, edit, return, close, relaunch; read raw `localStorage['lending-tracker:v1']`; assert schema `{schemaVersion:1,nextSeq,loans[]}` and that T5 `parseDocument` rules (implemented independently in the grader) accept it. Seed a hand-built valid v1 doc, mutate, re-check.
- **evaluation-worksheet-ac-ids (XB-05):** `npx playwright test --list`; each of 24 AC ids must have exactly one test title starting with it.
**Scoring:** score = passed probes / 5, each probe all-or-nothing. **Threshold:** 1.0. Output `evals-failures/{variant}-cross-boundary.md` naming the failing consumer.
