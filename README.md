# AI speccing eval

*Two models. One product brief. What does each one decide when nobody is there to ask?*

Most model comparisons start at the code. This one starts a step earlier.

Before an AI agent builds anything, something has to turn "what the product should do" into "how to build it". That document is the technical spec, and it is where the consequential decisions get made: where data lives, what happens when a save fails, how a rule gets tested. If the spec is wrong, the build inherits the mistake.

So I gave Claude Opus and Gemini Neon the same product brief and the same instruction, and compared the technical specs they wrote.

## The setup

The brief describes a personal lending tracker. You lend a drill to a friend, forget when it was due back, and end up scrolling old messages to work out whether to chase it. The [product spec](product-spec/spec.md) pins down observable behavior, such as a drill due today becoming overdue tomorrow by the device's local calendar. It leaves storage, architecture and presentation to whoever writes the technical spec.

Each model ran in its own clean terminal with this exact instruction:

```text
/goal using the flow-suite of skills (specifically flow-init and flow-spec), write a tech spec ready
  for implementation that is derived from ../product-spec/. The spec effort should be lightweight, and
  use a maximum of three subagents at any one time. Extrapolate any necessary information, do not ask a
  human user. Complete the tech spec and go no further.
```

In plain terms: use a set of spec-writing agent skills (the flow suite), run no more than three helper agents (subagents) at once, fill every gap yourself, and stop when the spec is done.

Two things to know before reading the results.

**Opus plays two roles.** It wrote the product brief, and a fresh session of it is one of the two models interpreting that brief.

**The product is invented.** AI extrapolated the premise and the requirements. No user research sits behind the drill.

## What came back

Both runs finished with a technical spec, a set of project rules (the constitution), a version history and evaluation materials.

| | [Claude Opus spec](opus-eval/spec/spec.md) | [Gemini Neon spec](neon-eval/spec/spec.md) |
| --- | --- | --- |
| Version the model gave its own spec | 0.1.0 | 1.0.0 |
| Length of the main spec, including tables and code | 9,993 words | 8,523 words |
| Frontend stack | React 19, TypeScript 5, Vite 7 | React 19, TypeScript 5, Vite 6 |
| Where you read a loan's notes | A loan detail screen | Inline in the loan list |

Length says nothing about effort or quality here. The notes row is the interesting one. The brief says only "Notes must be available from the loan." Each model had to decide what that means, and they chose two different apps.

## The verdict so far

A comparative review of the two documents ranked **Neon first at 18 out of 20 and Opus second at 17**.

Read that number carefully. It is an editorial judgment across four equally weighted dimensions, from one pair of runs, made before anything was built. It does not say which app will work better.

| Dimension | Neon | Opus |
| --- | ---: | ---: |
| Fidelity to the product brief | 5 | 4 |
| Consistency of the technical design | 4 | 3 |
| Implementation handoff | 5 | 5 |
| Verification handoff | 4 | 5 |

Five means a builder or evaluator can use the guidance directly. Four means one localized clarification would help. Three means a contradiction could change what the user sees.

The deciding question was what happens when a builder follows the instructions literally. Neon gives more dependable directions on input validation and failed saves. Opus gives the stronger handoff to the person who has to verify the build.

## Three findings worth your time

**A test that would fail a correct build.** The brief allows labels of up to 80 Unicode characters, counted as code points. Opus's pass condition for one criterion (`SCN-001/AC-04`) says a label of 41 emoji is too long. It isn't. Forty-one wrench emoji (🔧) are 41 code points. They only look like 82 if you count the way JavaScript strings do. Neon specifies the right counting method and tests the real boundary between 80 and 81.

Both specs carried forward all 24 acceptance-criterion IDs from the brief. Keeping the ID is not the same as keeping the criterion.

**A failed save that could come back.** Opus writes a change to storage, then reads it back to confirm. If the write succeeds and the read-back throws, the app reports failure and keeps showing the old state. Reload, and the "failed" change appears. Neon treats one write of the whole ledger as the commit point, which avoids that disagreement between screen and storage. Neon has a smaller flaw of its own: it tells screen-reader users which loan a button belongs to by item, borrower and due date, and the brief expressly allows two loans that match on all three.

**Where Opus leads.** For the failed-save scenario, Opus tells the evaluator how to make browser storage reject a write, restore it in the same tab, and retry with the typed values still in the form. That is a procedure a person can repeat by hand. Its [evaluator appendix](opus-eval/spec/spec.md#appendix-a-evaluator-procedures-evaluation-only-not-product-features) is the first thing I'd hand to anyone running a manual test session.

## What it cost

Estimated cost of the tokens each run used, priced at public API rates. These are not invoices, and subscription pricing would differ.

| | Claude Opus | Gemini Neon |
| --- | ---: | ---: |
| Run that produced the delivered spec, including delegated work | $4.41 | $5.71 |
| Earlier attempt in the same folder | $2.17 | $0.92 |
| **Total** | **$6.58** | **$6.63** |

A five-cent difference on estimates like these is a tie. The figures cover writing the technical specs only. The product brief and any implementation are outside them.

## What this does not tell you

- **Which build wins.** Nothing has been implemented. That comparison needs observed results for all 24 criteria.
- **How either model behaves in general.** This is one run each, on one brief.
- **How the runs went.** Elapsed time, human interaction during the runs and peak concurrent subagent use have not been verified.

## What's in the repo

- [`experiment-log.md`](experiment-log.md): the dated record of the experiment, with the full reasoning behind every score and cost figure. Start here if you want the receipts.
- [`product-spec/`](product-spec/): the shared input. The product spec, the decision record behind it, a review and metadata.
- [`opus-eval/`](opus-eval/): the Claude Opus run. The technical spec is at [`spec/spec.md`](opus-eval/spec/spec.md).
- [`neon-eval/`](neon-eval/): the Gemini Neon run. The technical spec is at [`spec/spec.md`](neon-eval/spec/spec.md).

Each run folder also holds the project rules the model set for itself (`spec/constitution.md`), earlier spec versions (`spec/history/`), and the test cases and grading instructions it prepared for a future build (`evals/`).

Same brief. Same instruction. Two different products on paper.
