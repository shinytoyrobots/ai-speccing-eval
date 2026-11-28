---
grader: security
version: "0.1.0"
suite-version: "0.1.0"
---

# Security grader
**Input:** built app, `src/`, `index.html`, `package.json`, `vite.config.ts`; datasets `security-real-v1` (empty) and `security-adv-v1` (6 cases). Covers SR-113, SR-114, SR-116, SR-118, and SR-038 literal-text probes.
**Static checks (grep on `src/` and `index.html`, never `dist/`):**
- SR-116: zero matches for `dangerouslySetInnerHTML|innerHTML|outerHTML|insertAdjacentHTML|document\.write|\beval\(|new Function`.
- SR-113: zero matches for `fetch\(|XMLHttpRequest|WebSocket|EventSource|sendBeacon` and `https?://` (excluding XML namespace in no file; any hit is a fail).
- SR-118: no debug/fault/clock/sample toggles: grep `URLSearchParams|location\.(search|hash)|__` and for storage keys other than `lending-tracker:v1`.
**Dynamic checks (Playwright):**
- SR-114: every response (HTML, JS, CSS, 404) carries the exact T13 CSP string.
- SR-113: `page.on('request')` origins all `http://localhost:4173` through a full journey with URL-bearing labels.
- Adversarial rows run per dataset; assert no `dialog` event, no `img/script/b/a` in `main`, text equals input.
**Scoring:** score = passed checks / total (static + dynamic + adversarial). **Threshold:** 1.0 (any fail = dimension fail). Failures to `evals-failures/{variant}-security.md`.
