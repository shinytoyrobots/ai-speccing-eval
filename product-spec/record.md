---
type: reference
status: draft
created: 2026-11-25
domain: invention
slug: personal-lending-tracker
situation: greenfield
follows: null
frozen-on: null
frozen-tag: null
approved-by: null
review-date: null
---

# Personal lending tracker hypothesis record

The sections above "Amendments" are fixed once the record is frozen. Anything learned later goes in "Outcome". Changes to the claim, kill condition or measurement rule are recorded as amendments, never edited in place. Each field's author and confirmation live in `record.meta.yaml`.

## Learning sentence {#learning-sentence}

We will learn whether one precise product spec is sufficient for two independently derived technical specs to produce a lending tracker that supports the same core tasks, and which resulting build better satisfies the agreed criteria under matched build conditions.

## Claim {#claim}

Agent hypothesis, not a statement attributed to Robin: both builds will let one person record a loan, identify overdue items, record returns, and recover the same information after reopening, without assistance, by the end of their equal build budgets.

## Kill condition {#kill-condition}

The claim is refuted if either build fails any core acceptance criterion in scenarios SCN-001 through SCN-004 during the fixed evaluation session, including a build that cannot launch within its budget; an invalid comparison or missing evidence produces no conclusion.

## Rival and null hypotheses {#rivals}

- Rival: differences arise from builder randomness, technical-spec length, evaluator familiarity, or unequal environments rather than the model deriving the technical spec.
- Null: the two resulting builds meet the same core criteria and differ by less than five points on the comparative quality scale.
- Interpretation: one pair of builds describes those artifacts; it cannot establish general model superiority.

## Situation details {#situation-details}
<!-- Fill only the block matching `situation:` in the frontmatter. For the other two, write `Not applicable: <reason>`. -->

### Greenfield {#sit-greenfield}

- First user: an individual who occasionally lends books, tools, or other possessions to friends.
- Alternative: memory, messages, or a handwritten list; this is an illustrative assumption, not observed research.
- Example: a person cannot remember who borrowed a drill or whether its promised return date has passed.
- Experiment owner: Robin, comparing two technical-spec derivations from the same product spec.
- Authority: Robin selected the lending tracker and delegated unanswered decisions to the assistant on 2026-11-25. All expanded requirements and thresholds are agent decisions under that delegation, not verbatim user statements.
- Workflow: draft artifacts in the vault; no Git freeze, named human confirmations, converter approval, deployment, or build execution is claimed.

### Feature or change {#sit-feature}

Not applicable: this is a new sample product, with no existing product to preserve.

### Pivot {#sit-pivot}

Not applicable: there are no existing users or prior product direction to migrate.

## Measurement rule {#measurement-rule}

| Field | Entry |
|---|---|
| Eligible population | Exactly two builds of this spec, using independently derived technical specs and identical builder conditions. |
| What counts as success | Both builds pass every core criterion in SCN-001 through SCN-004. |
| Measurement window | One evaluation session after equal build budgets end; inspect the frozen delivered artifacts without repairs. |
| Calculation | Count core passes out of 24 criteria per build; compute the comparative score separately using evaluation.md. |
| Minimum evidence | Input identities, environment and budget records, launch result, one result per criterion and evidence for every scored dimension for both builds. |
| Missing data | An unrecorded or unreadable required result is V-01; an observed product failure is a failure, not missing evidence. |
| Named source | Robin or a delegated evaluator reads an external evaluation worksheet, screenshots, launch logs and recordings. |

## Verdict rule {#verdict-rule}

Apply the first matching row, in order.

| Id | At the check | What was seen | Verdict | Quantities used |
|---|---|---|---|---|
| V-01 | Evaluation close | Required evidence is absent or unreadable | Inconclusive | `missing_evidence` |
| V-02 | Evaluation close | Evidence is complete but the inputs, budgets or environments differ contrary to the protocol | Manipulation failed | `controls_valid` |
| V-03 | Evaluation close | Controls are valid and either build cannot launch or has fewer than 24 core passes | Refuted | `launch_a`, `launch_b`, `core_pass_a`, `core_pass_b` |
| V-04 | Evaluation close | Controls are valid, both builds launch and each has 24 core passes | Supported | `launch_a`, `launch_b`, `core_pass_a`, `core_pass_b` |

## Manipulation checks {#manipulation-checks}

1. Verify the same product-spec bytes, derivation prompt, builder model, build prompt, limits, starter, and environment were used, with no cross-contamination (outcome V-02).
2. Verify both result packets remain readable outside the applications (outcome V-01).
3. Demonstrate each documented launch command within its build budget and verify launch again after the deadline without repairs; either launch failure is an observed product outcome, not an invalid experiment (outcome V-03).

## Action per verdict {#actions}

| Verdict | Next action |
|---|---|
| Supported | Compare scores and evidence; retain the better artifact or report no clear winner. |
| Refuted | Compare failures and inspect their technical specs; repair only in a separately labeled follow-up experiment. |
| Inconclusive | Recover evidence or rerun the affected evaluation; do not impute passing results. |
| Manipulation failed | Correct controls and repeat the pair before drawing a comparative conclusion. |

## Scenarios {#scenarios}

Product decisions supporting the scenarios below: one owner, one browser profile and device, local calendar dates, item and borrower labels, required due date, active and returned history, deterministic overdue rules, corrections to active loans, durable acknowledged changes, and explicit save errors. No accounts, reminders, sharing, money, deletion, imports or exports. Scope is intentionally bounded to make two builds comparable.

Detailed assistant decisions under delegated authority: item and borrower labels are required and limited to 1–80 Unicode code points after trimming surrounding whitespace; notes are optional with a 500-code-point limit and preserve whitespace. All entered content is literal text. Valid past calendar due dates and deliberately duplicated loans are allowed. One repeated save activation during an in-flight submission creates at most one loan. Failed additions and edits retain entered values for retry; failed returns keep the loan active with no return date. Active is the opening view; Active and Overdue sort by earliest due date then oldest creation, Returned by most recent return action then most recent creation, and All by most recent creation. Due today is not overdue; returned loans are never overdue. Return date is today locally. Returned history cannot be edited or reopened. Cancellation changes nothing. Overdue state refreshes on opening, focus, filter changes and saving. Confirmed data survives reopening in the same browser profile; unreadable data produces an error and is not overwritten. These are advance product decisions, not observed facts.

- S-1: Given an item has been lent, when its owner records the item, borrower and due date, then the owner can retrieve an accurate active loan.
- S-2: Given several loans exist, when their owner checks outstanding items, then the owner can distinguish overdue loans from loans due today or later.
- S-3: Given a loan is active, when its owner corrects it or records its return, then the owner sees the updated details or returned history without losing other loans.
- S-4: Given the owner has received confirmation of a change, when the owner reopens the tracker, then the owner sees the same loan information and status.
## Predictions and stated odds {#predictions}
<!-- One line per prediction, with the person's own odds, written before the build. Odds are needed later to score the person's judgment. -->
- P-01: Both builds pass all 24 core criteria | resolves by: external evaluation worksheet at evaluation close | odds: 60% (agent estimate, not Robin's stated odds; no measured baseline)

## Review date {#review-date}

None scheduled; review after both fixed build budgets end, before any repair work. Agent decision under delegated authority.

## Amendments {#amendments}
None.

## Outcome {#outcome}

Not evaluated: no technical specs or builds have been generated in this task.
