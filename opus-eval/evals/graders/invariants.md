---
grader: invariants
version: "0.1.0"
suite-version: "0.1.0"
---

# Invariants grader (hard cull)
Threshold 1.0, no tolerance. Any failure sets `invariant-failure: true`; output `invariant-result.yaml` with `failure-detail`. Run on the built app via Playwright; each check deterministic.
- **INV-1 durable acknowledgement:** for add/edit/return under (a) `setItem` throws QuotaExceededError, (b) `setItem` no-op (read-back mismatch), (c) verification `getItem` throws (patch `Storage.prototype.getItem` after first call): fail if any `role=status` confirmation appears, or storage/displayed loans differ from last verified doc. Then restore and retry: exactly one change, `nextSeq`+1. Also static: `setItem` called as `storage.setItem(` at call time, not cached/bound (grep `.setItem` assigned/bound).
- **INV-2 unreadable preserved:** seed each: `{not json`, schemaVersion 0/2/"1", missing `loans`, duplicate ids, `dueDate` 2026-02-30, returned with `returnedOn:null`, active with `returnedOn`; plus `getItem` throwing. Pass iff load-error alert shown, no list/empty-state/switcher, Add loan disabled, spy on Storage.prototype shows zero `setItem/removeItem/clear` calls, raw value byte-identical after interaction + reload.
- **INV-3 no egress:** journey with URL-bearing labels; record `page.on('request')` and `requestfailed`; pass iff all origins are `http://localhost:4173`; grep SR-113 tokens in `src/` and `index.html` empty; `dependencies` is `{react, react-dom}`.
- **INV-4 literal text:** adversarial labels (`<script>`, `<img onerror>`, `javascript:alert(1)`, `&amp;`, `{{7*7}}`, bidi/zero-width, astral emoji) in list and detail: `textContent` equals input; no `dialog` event; no `img/script/a/b` in `main`; SR-116 grep empty.
- **INV-5 accessibility floor:** keyboard-only journey of all core tasks succeeds with `:focus-visible` outline visible; every field has `<label for>`; every error `<p id=*-error>` referenced by `aria-describedby`; status and selection present as text; repeat under `forcedColors: 'active'` and grayscale (`filter: grayscale(1)`) emulation.
**Score:** per-invariant pass/fail; no partial credit.
