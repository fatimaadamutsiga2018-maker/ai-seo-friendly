# Change Governance

Use this file to define how the system changes, who can change it, and what evidence is required before a change becomes canonical.

## Why This File Exists

Without governance, a documentation system becomes:

- opinion-driven
- inconsistent
- hard to trust
- easy to over-expand

This file converts experience into controlled change.

## Change Triggers

A change should be proposed only when at least one of these is true:

- a repeated failure appears across projects
- a stable reusable success appears across projects
- live metrics contradict the current rule
- external conditions changed in a durable way
- the current file structure can no longer hold the decision logic cleanly

Do not propose change just because:

- a new idea sounds interesting
- one person prefers a different structure
- one isolated success looked impressive

## Change Types

### Patch

Use for:

- wording clarifications
- tighter boundaries
- missing links
- status corrections

Risk:
- low

### Rule Update

Use for:

- changing a current rule
- changing what contributors should do now
- changing how pages or docs should be structured

Risk:
- medium

### Structural Change

Use for:

- adding or removing a major file
- changing root / branch / leaf boundaries
- changing archive or promotion logic

Risk:
- high

## Authority

### Who can propose change

- any contributor with direct evidence
- any maintainer responsible for the current lane

### Who can approve change

- the project owner
- a designated maintainer for the affected canonical area
- a group decision when the change crosses multiple areas

### Canonical protection rule

No one should change canon casually.

Canonical change requires:

1. explicit reason
2. explicit evidence or repeated case pattern
3. logged impact in `ITERATION-LEDGER.md`

## Validation Standard

Before promoting a meaningful change into canon, ask:

1. did this solve a repeated problem
2. can this be reused outside one isolated case
3. does it reduce ambiguity rather than add more
4. does it make future decisions easier

If the answer is mostly no, keep it out of canon.

## Promotion Rule

A rule may enter `CURRENT-CANON.md` only if:

- it has been reused successfully
- or it resolves a repeated failure type
- or it changes the live system boundary in a durable way

If it is still experimental:

- keep it in a branch
- or record it in `PATTERN-LIBRARY.md`
- or record its result in `SUCCESS-CASEBOOK.md` / `FAILURE-ATLAS.md`

## Rollback Rule

Revert or downgrade a new canonical rule when:

- it creates more confusion than clarity
- it fails under multiple real cases
- it breaks an existing working path
- its assumptions no longer match reality

Rollback steps:

1. mark the rule as superseded or reverted
2. log why in `ITERATION-LEDGER.md`
3. move surviving lessons into failure or success records

## Conflict Resolution

When system layers appear to disagree, use this priority order:

`CURRENT-CANON > CHANGE-GOVERNANCE > DOC-TREE-SYSTEM > PATTERN-LIBRARY > PAGE-TEMPLATES > CHECKLISTS`

Meaning:

- canon defines live truth
- governance defines how change is allowed
- the tree system defines where truth should live
- patterns suggest reusable paths but do not override canon
- templates and checklists support execution but do not define live truth

If two files disagree:

1. obey the higher-priority file
2. log the conflict in `ITERATION-LEDGER.md` if the disagreement matters
3. decide whether the lower-priority file should be updated, paused, superseded, or archived

## Real Trigger Examples

### Example 1

- Situation:
  New contributors repeatedly started from historical leaves and reopened closed directions.
- Trigger Type:
  repeated failure
- Action Taken:
  Introduced a root-first reading path and stricter root / branch / leaf separation.
- Result:
  Current truth became easier to locate and historical notes stopped dominating the first-read path.

### Example 2

- Situation:
  Public pages mixed multiple page jobs and became hard for both users and AI systems to interpret.
- Trigger Type:
  repeated structural ambiguity
- Action Taken:
  Strengthened the one-page-one-job rule and separated create, browse, example, and trust roles.
- Result:
  Page intent, metadata, and next action became easier to align.

## Decision Priority

When deciding whether to change the system, prioritize:

1. clarity
2. reuse
3. evidence
4. stability
5. elegance

Do not reverse this order.
