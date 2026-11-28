---
name: project-lending-tracker
description: lending-tracker effort context — product AC IDs must stay verbatim, evaluation.md absent, lead's technical decisions are binding, no user questions
metadata:
  type: project
---

The opus-eval `lending-tracker` spec (v0.1.0, 2026-11-28) is one arm of a two-build comparison experiment. Both arms derive their technical specs from `product-spec/spec.md`.

**Why:** an external evaluator scores the builds against the product's criterion IDs (`SCN-00N/AC-NN`, 24 in total). The product spec cites an `evaluation.md` that does not exist.

**How to apply:**
- Never renumber or reword the AC IDs. Use them as dataset task ids.
- Don't depend on `evaluation.md`.
- Treat the "lead" rows in the spec's Decision log as binding. Record any new extrapolation as an "agent" decision rather than asking the user, since the owner delegated decisions for this effort.
- Eval mappings were left `mapping-pending` for `flow-eval`.
