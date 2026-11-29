# Task Review Rubric

Use this gate to decide whether a coding-agent brief is safe and specific enough to **start implementation**. It scores the brief, not the delivered feature. Artifact and package gates separately review submitted documentation.

## Review scale

- **Pass:** The brief meets the row's Pass anchor.
- **Partial:** Usable evidence exists, but the row's required detail is incomplete.
- **Fail:** Evidence is absent, contradictory, or insufficient as described in the row.
- **Not Applicable (N/A):** Allowed only where specified. Cite positive evidence for the exclusion. An omission is not an exclusion; if applicability is unclear, score Partial and ask.

## Criteria

| ID | Criterion | Pass | Partial | Fail |
|---|---|---|---|---|
| TB-01 | Source of truth | Identifies precise, accessible governing sources that supply a usable basis for review; states which source controls when they differ. | Available authoritative evidence supplies a usable basis, but a required source is inaccessible or a locator, governing detail, or precedence is missing. | No accessible authority supplies a defensible basis, including when the controlling source cannot be opened and no available authority settles the rule. |
| TB-02 | Intended outcome | Names one main observable user or system result. | Points to an observable result but leaves part of it ambiguous. | No identifiable outcome, a conflicting outcome, or only vague improvement language. |
| TB-03 | Task acceptance checks | States specific, observable expected outcomes for the success path and each case named in the brief. | Some named cases have clear outcomes; one or more are missing or vague. | No usable observable success outcome, or expected outcomes contradict each other. |
| TB-04 | Scope and boundaries | Defines in-scope and protected areas and permitted reads, edits, commands, tests, and external actions as applicable. | The change boundary is clear, but some permissions are unspecified; do not assume permission. | The change boundary is unclear, or permissions contradict each other. |
| TB-05 | Relevant cases and invariants | Identifies material roles, dates, data, transitions, side effects, and negative cases as applicable; justifies material exclusions. | Identifies some material cases or invariants but omits others or leaves exclusions unexplained. | No usable assessment of material cases, or a stated assumption contradicts a known invariant. |
| TB-06 | Verification mapping | Maps each stated task acceptance check to a named/discoverable automated check, a test to add, or a specific human review with evidence. | Some stated checks have evidence plans; others have no mapping or only generic evidence. | No usable check-to-evidence mapping, or the proposed evidence cannot verify any stated outcome. |
| TB-07 | Assumptions and decisions | Records known assumptions and decisions; names the escalation owner and pause conditions when applicable. | Identifies an assumption or decision but leaves its status, owner, or response unclear. | Leaves a known consequential decision unacknowledged or tells the agent to invent the answer. |
| TB-08 | Completion and handoff | Defines what to report: affected areas, checks actually run and their results, gaps, and any next owner or risk. | Requests a report but omits material evidence or continuation details. | An artifact or changes need a report, but no reporting or handoff requirements are given. |

### Justified exclusions

- **TB-05:** Read-only verification of a fixed literal string with no data, permission, or behavioral variation to evaluate.
- **TB-07:** A strictly mechanical check with explicit governing rules and a reproducible result, with no assumptions or decisions left to the worker. The general obligation to stop for a newly discovered conflict still applies.
- **TB-08:** An immediate read-only yes/no check with the answer returned in the conversation, no changed state, no durable artifact, and no successor work. This does not waive returning the answer.

### Distinguish cases, outcomes, and evidence

Score the **case's presence** at TB-05, its **observable outcome** at TB-03, and the **planned evidence for a stated outcome** at TB-06. Do not cascade one gap into unrelated rows. If a brief omits an applicable empty-export case entirely, score the omission at TB-05. If it names the case but does not say what the empty CSV should contain, score the outcome gap at TB-03. If it says the CSV should be header-only but gives no check for that output, score the evidence gap at TB-06. Record separate gaps in multiple rows only when independently supported.

## Readiness decision

Apply the brief’s explicit precedence for each discrepancy before testing for conflicts. A discrepancy settled by usable governing evidence is not a conflict for Rule 1. Do not invent precedence or assume an inaccessible controlling rule settles a discrepancy. Apply the first matching rule. Do not average scores.

1. **Not Ready:** TB-01, TB-02, TB-03, TB-04, and TB-06 are critical. If any critical row is Fail, instructions still conflict after applying the stated precedence, or a decision needed for implementation or its acceptance checks is unresolved, stop. N/A is invalid for critical rows; if a brief claims it, assess actual evidence and use Partial or Fail as appropriate. Treat unsupported N/A claims on eligible rows the same way.
2. **Ready:** All critical rows are Pass and TB-05, TB-07, and TB-08 are Pass or justified N/A. Rule 1 does not apply.
3. **Revise:** Every other combination. Return the necessary edits or questions before implementation.

| Calibration case | Verdict |
|---|---|
| All rows Pass except TB-08 is Fail | Revise (Rule 3) |
| TB-02 is Fail and TB-05 is Partial | Not Ready (Rule 1) |
| All rows Pass but the brief has an unresolved decision that changes expected behavior | Not Ready (Rule 1) |
| An accessible approved policy explicitly supersedes the old calendar display; the brief gives the expected missing-date outcome but lacks its check (TB-06 Partial) | Revise (Rule 3); the settled discrepancy does not trigger Rule 1 |
| Critical rows Pass and all other rows Pass or have justified N/A | Ready (Rule 2) |

## Evaluator prompt

Copy the rubric's accessible link from GitHub (use a commit permalink when the review must be reproducible), or provide a versioned copy as an input. Do not assume the application repository contains the framework. Cite existing intended design and current behavior separately. If they disagree, identify the discrepancy and the source precedence rather than assuming current behavior is authorized.

```text
Review this task brief before implementation:
- Task brief: [path or accessible link]
- Task Review Rubric: [accessible full URL or versioned copy]
- Project: [repository name or path]

Read the task and its linked sources. If a required source cannot be opened,
say which one and where you looked. Score TB-01 from the usable evidence:
a precise citation alone is not Pass. Use Partial if available authorities
still supply a usable basis with a gap, or Fail if they leave no defensible
basis. Apply explicit precedence to discrepancies before checking Rule 1;
name the controlling evidence and report any conflict it does not settle.
Do not guess, implement, edit files, or run commands that change project state.

For TB-01 through TB-08, report the score and exact supporting passage or
the missing evidence and where you looked. For Partial or Fail, give the
smallest question or edit. Explain every Not Applicable result.

Return:
1. One verdict, citing the numbered controlling rule and triggering row IDs.
2. Blocking questions that need a human decision.
3. A table: task acceptance check ID/outcome | check the brief actually
   names (or "not stated") | verification gap, if any.
4. Suggested edits, clearly separate from evidence, including any proposed
   checks. Do not silently rewrite uncertain rules.
```

## Copyable task brief outline

- **Authority and precedence:** Exact sections, links or paths; intended versus current behavior.
- **Outcome:** One observable change.
- **Task acceptance checks:** Stable IDs; use Given/When/Then where helpful. Name material invariants, excluded cases, and why exclusions are safe.
- **Scope and permissions:** Allowed reads, edits and commands; tests and documentation to update in this change; protected areas and forbidden external actions.
- **Verification map:** For each ID, the planned check and evidence. When relevant, say which new test should reproduce the gap before implementation, and which existing behavior must stay green. Explain when this does not apply rather than requiring it for every task.
- **Assumptions and decisions:** Rulings, owner, escalation and stop conditions.
- **Report and handoff:** Changed areas, commands and exact results, unverified areas, risks and next owner if any.

## Fictional worked example: Lantern Library CSV export

This example's governing rule is the paragraph below; it does not depend on another repository.

**Authority:** Rule L1 in this brief controls the new filter: include only Active library entries when selected; no matches returns the same CSV headers with no rows; when unselected, preserve the existing export. Rule L1 takes precedence over the old unfiltered behavior only when the option is selected.

**Outcome:** A librarian can export only active entries without changing their usual unfiltered export.

| ID | Given / when / then | Planned verification |
|---|---|---|
| C1 | Given active and archived fixtures, when exporting with Active only selected, then only active rows appear. | Add `active_only_mixed_rows`; reproduce the gap before implementation, then rerun it. |
| C2 | Given no active fixtures, when exporting with Active only selected, then the file contains the existing headers and no rows. | Add and run `active_only_empty_result`. |
| C3 | Given mixed fixtures, when exporting with the option unselected, then output matches the existing unfiltered fixture. | Rerun `unfiltered_export_matches_fixture` unchanged. |

**Scope:** Inspect and edit the CSV export handler, its tests, and the user-facing export help for the new option; run local focused tests with fixtures. Do not change authorization, schema, live data, other exports, or deploy. Roles, timezone, and ordering are unchanged; the current authorization and error handling are reused without changes.

**Decisions:** No open decisions. If current behavior conflicts with L1 outside the filtered path, stop and ask the product owner before changing it.

**Handoff:** Report files changed, checks actually run with exact results, and any unverified behavior or risk requiring the product owner.

**Scoring:** All eight rows Pass under this brief, so Rule 2 yields Ready. An incomplete version that omits only the handoff scores TB-08 Fail and yields Revise (Rule 3); the reviewer must report only the verification already listed, not invent a handoff. If C2 retains its expected header-only result but loses its named test, TB-06 becomes Partial and the verdict is Revise (Rule 3).
