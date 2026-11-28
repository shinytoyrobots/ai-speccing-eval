---
grader: cost
version: "0.1.0"
suite-version: "0.1.0"
---

# Cost grader
**Input:** `package.json`, `package-lock.json`, `dist/` after `npm run build`. No dataset. Local single-user app, low weight.
**Measures:**
1. Runtime deps (SR-115): `dependencies` keys exactly `{react, react-dom}`. Fail = 0 for this measure (hard for SR-115, threshold 1.0).
2. Bundle size: gzip total of `dist/assets/*.js` + `*.css`. Score = 1.0 if <= 70 KB, linear to 0 at 200 KB.
3. Dev-dependency count outside the T1 allowed list: score = max(0, 1 - 0.25*n).
4. Eval cost: elapsed-ms and tokens of the eval run (reported, not scored).
**Scoring:** 0.4*deps + 0.4*bundle + 0.2*devdeps. **Threshold:** 0.50 dimension; SR-115 mapping 1.0.
**Commands:** `node -e "console.log(Object.keys(require('./package.json').dependencies))"`; `gzip -c f | wc -c`.
**Stochasticity:** deterministic.
