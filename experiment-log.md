# Experiment log — Claude Opus and Gemini Neon

## 2026-11-28 — Technical specification runs begin

The comparison starts one step before implementation. Given the same description of what a product should do, what technical decisions will each model make, and will its specification give an implementer enough detail to proceed?

### Shared input

Claude Opus wrote the [product specification](product-spec/spec.md) specifically for this comparison. The product premise and requirements were extrapolated by AI. The brief describes a personal lending tracker for someone who might lend a drill to a friend and later forget when it was due back. It defines observable behavior precisely enough to compare outputs. For example, a drill due today becomes overdue tomorrow according to the device’s local calendar. The choice of storage and how to present that overdue loan are left to the technical-spec author.

The prompt points both models at the entire [product-spec directory](product-spec/), which also contains the decision record, review, and metadata. One detail for the eventual write-up is that Opus plays two roles here. It authored the shared input and, in a fresh context, is one of the two models interpreting it.

### Run conditions

The experimenter reported starting Claude Opus and Gemini Neon in separate clean terminals, each with a clear context. Both received this exact instruction:

```text
/goal using the flow-suite of skills (specifically flow-init and flow-spec), write a tech spec ready
  for implementation that is derived from ../product-spec/. The spec effort should be lightweight, and
  use a maximum of three subagents at any one time. Extrapolate any necessary information, do not ask a
  human user. Complete the tech spec and go no further.
```

The three-subagent limit applies to simultaneous work. Each model can choose how much to delegate and must resolve gaps without asking the experimenter. The requested stopping point is a completed technical specification.

At this first observation, the workspace contained separate directories for the runs, `opus-eval/` and `neon-eval/`. Neither contained a deliverable yet. The prompt establishes the requested workflow. Actual skill use, delegation, and technical decisions remain open observations for later entries.

## 2026-11-28 — Both technical specifications delivered

The experimenter reported that both runs had finished. Each folder now contains an active technical specification, a project constitution, a specification history, and evaluation materials.

| Observation | [Claude Opus specification](opus-eval/spec/spec.md) | [Gemini Neon specification](neon-eval/spec/spec.md) |
| --- | --- | --- |
| Active version | 0.1.0 | 1.0.0 |
| Main specification length (`wc -w`, including tables and code) | 9,993 words | 8,523 words |
| Frontend stack prescribed | React 19, TypeScript 5, Vite 7 | React 19, TypeScript 5, Vite 6 |
| Where the owner reads a loan’s notes | A loan detail screen | Inline in the loan list |

The notes decision gives the eventual post a concrete example of extrapolation. The [product brief](product-spec/spec.md) says “Notes must be available from the loan.” Both models specify where the owner can read them, and their choices imply different interactions a builder would implement.

The word counts measure the main deliverables. Elapsed time, human interaction during the runs, and peak concurrent subagent use have not been verified. Implementation readiness has not yet been tested.

## 2026-11-28 — Comparative review before implementation

**Gemini Neon ranks first at 18/20. Claude Opus ranks second at 17/20.** Both carry forward all 24 acceptance-criterion IDs from the product brief. The deciding question was what happens when a builder follows the instructions literally. Neon gives more dependable directions on input validation and failed saves. Opus gives a stronger handoff to the person who will verify the build.

I scored the delivered documents using four equally weighted dimensions chosen for this review. Five means a builder or evaluator can use the guidance directly, four means a localized clarification would help, and three means a contradiction could change observable behavior. The scores are editorial judgments from one pair of runs. The brief’s separate build comparison requires observed results for all 24 criteria.

| Dimension | Neon | Opus | Basis |
| --- | ---: | ---: | --- |
| Fidelity to the product brief | 5 | 4 | Both preserve the four scenarios, local-calendar rules, intentional duplicates, and immutable return history. Opus gives a wrong expected result for a valid Unicode label. |
| Consistency of the technical design | 4 | 3 | Neon’s save contract has a clear commit point, though its accessible names collide for identical loans. Opus leaves an unresolved state when a write succeeds and its verification read fails. |
| Implementation handoff | 5 | 5 | Both specify a data model, module boundaries, view ordering, keyboard interactions, launch commands, and a double-submit guard. A builder can start either one. |
| Verification handoff | 4 | 5 | Neon specifies boundary cases, focus transitions, and timed trials. Opus adds a pass condition beside each criterion and a compact set of procedures an evaluator can repeat. |
| **Total** | **18** | **17** | |

**A test that could penalize a correct build.** The brief allows labels up to 80 Unicode code points. Opus’s pass condition for `SCN-001/AC-04` says 41 astral emoji exceed the limit. A label made of 41 wrench characters (`🔧`) contains 41 code points and occupies 82 UTF-16 code units. It should save. Neon specifies code-point iteration and tests the actual 80/81 boundary. This is where checking the content of an acceptance criterion changes the verdict even though both documents preserve its ID. [Product scenario](product-spec/spec.md#SCN-001) · [Opus pass condition](opus-eval/spec/spec.md#scn-001-record-a-loan) · [Neon validation algorithm](neon-eval/spec/spec.md#5-local-calendar-date-and-unicode-code-point-algorithms)

**A failed save that might reappear.** Both designs keep a proposed change separate from the displayed loans until storage reports success. Opus adds a second step after the write to read the value back. If the write succeeds and that read throws, Opus directs the interface to report failure and retain the old state. The new value can still appear on reload. Neon uses one whole-ledger write as the commit point, which avoids this particular disagreement between the screen and storage. Neon has its own smaller inconsistency. Its accessible action names use item, borrower, and due date to distinguish cards, but the brief expressly allows two loans with identical values for all three. [Opus save procedure](opus-eval/spec/spec.md#t6-save-procedure-write-through-verify-before-acknowledge) · [Neon data model and storage](neon-eval/spec/spec.md#4-data-model-and-localstorage-json-envelope) · [Neon card interactions](neon-eval/spec/spec.md#8-ui-navigation-form-and-keyboard-architecture)

**Where Opus earns its lead on verification.** For the failed-save and retry scenario, Opus tells the evaluator how to make browser storage reject a write, restore it in the same tab, and retry with the entered values still present. Reloading between failure and retry would miss the behavior the owner actually needs. Neon also calls for retry and input-retention tests, and is especially clear about where keyboard focus goes when returning a loan removes its card. Opus makes the storage check easier to reproduce by hand. [Opus evaluator procedures](opus-eval/spec/spec.md#appendix-a-evaluator-procedures-evaluation-only-not-product-features) · [Neon verification strategy](neon-eval/spec/spec.md#9-testing-and-verification-strategy)

The one-point margin reflects the priority given to a correct implementation handoff. An evaluator preparing a manual test session has good reason to reach for Opus’s appendix first. Neither document’s length establishes how much effort its author spent, and the ranking supplies no evidence about which resulting app will pass more criteria.
