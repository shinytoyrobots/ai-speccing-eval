---
version: "0.1.0"
parent: null
changed-at: "2026-11-28"
change-type: minor
change-summary: "Initial executable technical specification for personal-lending-tracker derived from product-spec/spec.md (revision 1) and product-spec/record.md."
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
  - SR-100
  - SR-101
  - SR-102
  - SR-103
  - SR-104
  - SR-105
  - SR-106
  - SR-107
  - INV-1
  - INV-2
  - INV-3
  - INV-4
  - INV-5
diff-summary: "Added 4 behavioral scenarios (SCN-001..SCN-004) preserving all 24 upstream acceptance criteria, 31 derived functional EARS requirements (SR-001..SR-031), 8 standalone non-functional EARS requirements (SR-100..SR-107), 5 hard invariants (INV-1..INV-5), complete upstream traceability matrix, glossary, and full OI-01 architectural context."
---

# Spec Version Record — v0.1.0 (2026-11-28)

## Origin

Bootstrapped via `flow-init` (Steps 3–4) for effort `personal-lending-tracker` from:

- Upstream product specification: `../product-spec/spec.md` (slug `personal-lending-tracker`, revision `1`, dated `2026-11-25`)
- Upstream hypothesis record: `../product-spec/record.md` (dated `2026-11-25`)

## Summary of Changes

- **Behavioral Scenarios (`SCN-001`–`SCN-004`)**: Captured all four user-facing journeys in Given/When/Then format with all 24 measurable acceptance criteria (`SCN-001/AC-01`..`AC-07`, `SCN-002/AC-01`..`AC-06`, `SCN-003/AC-01`..`AC-05`, `SCN-004/AC-01`..`AC-06`).
- **Functional Requirements (`SR-001`–`SR-031`)**: Decomposed every acceptance criterion and paired failure path into canonical single-sentence EARS statements with RFC 2119 keywords (`shall` / `shall not`) and explicit parent scenario/AC tags.
- **Non-Functional Requirements (`SR-100`–`SR-107`)**: Formalized responsive viewport constraints (`NFR-01`), WCAG 2.2 AA keyboard and screen-reader accessibility (`NFR-02`), 100-loan load and interaction latency ceilings (`NFR-03`), clean local launch requirements (`NFR-04`), offline zero-egress privacy (`PRH-02`), XSS immunity (`PRH-03`), and external evaluation boundary (`MC-01`..`MC-03`).
- **Invariants (`INV-1`–`INV-5`)**: Established five hard-cull invariants spanning write-through durability, non-destructive corrupted-storage handling, zero external network egress, literal plain-text rendering, and WCAG 2.2 AA accessibility.
- **Architectural Context (`OI-01`)**: Disclosed concrete implementation choices (TypeScript 5, React 19, Vite 6, plain semantic CSS, Node 24 LTS, launch on `http://127.0.0.1:4173`, `localStorage` `plt.loans.v1` JSON envelope behind an async `LoanRepository`, timezone-free Gregorian calendar date handling, Unicode code-point counting, deterministic sort comparators, synchronous double-submit lock, `noValidate` text due-date input with optional picker helper, and Vitest + Playwright + axe-core verification).

## Conformance Mapping Status

- `mapping-pending: true` — `evals/harness.yaml`, datasets, and graders are to be populated in `flow-init` Step 5 / `flow-eval`.
