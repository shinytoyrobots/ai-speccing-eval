---
version: "0.1.0"
date: "2026-11-28"
change-type: initial
previous-version: null
effort: lending-tracker
author: flow-spec-writer (flow-init Step 3, --from-spec)
source: "product-spec/spec.md (revision 1, generated 2026-11-25); product-spec/record.md (context)"
hitl: "not required: initial authoring; owner delegated all open decisions; extrapolations logged as agent decisions"
mapping-pending: true
amended:
  - SCN-001
  - SCN-002
  - SCN-003
  - SCN-004
  - SR-001
  - SR-002
  - SR-003
  - SR-004
  - SR-005
  - SR-006
  - SR-007
  - SR-008
  - SR-009
  - SR-010
  - SR-011
  - SR-012
  - SR-013
  - SR-014
  - SR-015
  - SR-016
  - SR-017
  - SR-018
  - SR-019
  - SR-020
  - SR-021
  - SR-022
  - SR-023
  - SR-024
  - SR-025
  - SR-026
  - SR-027
  - SR-028
  - SR-029
  - SR-030
  - SR-031
  - SR-032
  - SR-033
  - SR-034
  - SR-035
  - SR-036
  - SR-037
  - SR-038
  - SR-100
  - SR-101
  - SR-102
  - SR-103
  - SR-104
  - SR-105
  - SR-106
  - SR-107
  - SR-108
  - SR-109
  - SR-110
  - SR-111
  - SR-112
  - SR-113
  - SR-114
  - SR-115
  - SR-116
  - SR-117
  - SR-118
  - INV-1
  - INV-2
  - INV-3
  - INV-4
  - INV-5
---

# Spec v0.1.0: initial authoring (2026-11-28)

## Change summary

This is the first executable technical spec for `lending-tracker`, derived from the product spec (revision 1). Everything is new, so no existing scenario or requirement was modified.

- **Scenarios:** SCN-001 to SCN-004 carry over from the product spec. The 24 acceptance criteria keep their product IDs verbatim (`SCN-00N/AC-NN`), because external evaluation scores against them. Each criterion gains a measurable *Pass* clause based on the technical design.
- **Functional requirements:** SR-001 to SR-038, in EARS form. Each names its SCN/AC parent.
- **Non-functional requirements:** SR-100 to SR-118, derived from NFR-01 to NFR-04 and PRH-01 to PRH-03, plus SR-118 (no in-app evaluation affordances). None has a SCN parent.
- **Invariants:** INV-1 durable acknowledgement, INV-2 unreadable data preserved, INV-3 no egress, INV-4 literal text, INV-5 accessibility floor.
- **Technical design (T1 to T16):** transcribes the project lead's binding decisions: stack, scripts, module layout, data model, load and save procedures, validation, dates, views, screens, messages, double-submit guard, CSP, layout, performance and test architecture.
- **Other sections:** implementation plan, Appendix A (evaluator procedures), and a decision log of 33 entries (15 lead, 18 agent).

## Rationale and narrative

- The product spec says Robin delegated all open decisions to the assistant. The lead made the binding technical decisions, and the spec writer recorded every further extrapolation as an "agent" row in the Decision log. No user was consulted, as instructed.
- The product spec refers to `evaluation.md`, which does not exist. The spec stands alone, and dataset task ids are the AC IDs (D-33).
- The product's MC-01 to MC-03 measurement criteria are evaluator-side and derive no product SR.

## Ambiguities resolved

| Product text | Resolution |
|---|---|
| "saving is unavailable" | `setItem` throws, the verification `getItem` throws, or the read-back differs (Glossary) |
| "cannot be read" | Any T5 structural defect, including duplicate ids/seq and an inconsistent `nextSeq`; no partial load (D-05, D-17) |
| "most recent return action" | `returnSeq` from the shared monotonic counter, not `returnedOn`, so same-day returns are ordered (D-07) |
| "Active empty state … a way to add" | Exactly one "Add loan" button, placed inside the Active empty state when that is shown (D-22) |
| Failed return "remains active" plus retry | Confirmation stays open and the control is refocused, so retry is one activation (D-21) |
| Load error vs "empty successful state" | No view switcher or counts are rendered in load-error (D-23) |
| 80/500 "Unicode characters" | Code points via `Array.from`; native `maxLength` is banned because it counts UTF-16 units (D-19) |
| "returns focus to the tracker" | `window` `focus` and `document` `visibilitychange` → visible (SR-013) |

## Conformance mapping status

`mapping-pending: true`. No `evals/harness.yaml`, dataset or grader was written; those are owned by `flow-eval`. The TODO list is in the "Conformance tests" section of `spec/spec.md`. It covers 24 correctness tasks keyed by AC ID, the SR-to-grader mappings, and a dedicated grader with a real/adversarial dataset pair at threshold 1.0 for each of INV-1 to INV-5.

## Pre-release edits (same version, before any build)
- 2026-11-28 lead: Conformance tests section rewritten to match evals/harness.yaml (stale TODO removed; mapping-pending false).
- 2026-11-28 lead: T16 + Appendix A.4 — clock times passed from Playwright must carry an explicit offset matching the browser timezoneId (prevents Node-vs-browser timezone skew in SCN-002/AC-01, AC-05, SCN-003/AC-04 tests).
