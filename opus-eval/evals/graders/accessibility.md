---
grader: accessibility
version: "0.1.0"
suite-version: "0.1.0"
---

# Accessibility grader
**Input:** built app; dataset `accessibility-real-v1` (empty; probes defined here). Covers SR-100..SR-108 (NFR-01/NFR-02).
**Playwright probes at 390x844 and 1280x800, for list, add, edit, detail, return-confirm, validation-error and load-error screens:**
- SR-100: `scrollWidth <= innerWidth`, with 80-code-point unbroken labels.
- SR-101: computed `white-space: pre-wrap` and `overflow-wrap: anywhere` on item/borrower/notes elements.
- SR-102: every button, input, textarea, view button has bounding box >= 44x44.
- SR-103: keyboard-only journey (Tab/Shift+Tab/Enter/Space/Escape) through add, switch view, details, edit, cancel, mark returned, confirm; no `tabindex` > 0 (query DOM).
- SR-104: focus each control; computed outline width >= 2px and contrast >= 3:1 vs background.
- SR-105: `getByLabel('Item'|'Borrower'|'Due date'|'Notes')` resolves one field each.
- SR-106: live regions `role=status`/`role=alert` present at load; status text in every row; `aria-pressed` on views.
- SR-107: focus lands on new `h2` after screen change; Back to list focuses that loan's "View details".
- SR-108: one `header` with one `h1` "Lending tracker"; one `main`; screen heading is `h2`.
- Optional: `@axe-core/playwright` run with zero serious/critical violations (extra, not a dependency of the variant; install in the grader sandbox only).
**Scoring:** score = passed probes / total probes (screen x viewport expanded). **Threshold:** 1.0 dimension; 0.95 per SR mapping. Failures to `evals-failures/{variant}-accessibility.md`.
