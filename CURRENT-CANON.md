# Current Canon

This file defines the live rules of the system.

Only put content here if it is currently in force.
Do not use this file for:

- old experiments
- open questions
- meeting notes
- long rationale histories

## Status Vocabulary

Use these labels consistently:

- `canonical`
  Current truth. New work must follow it.
- `active`
  Current working material under the canonical system.
- `frozen`
  Stable enough to stop casual changes. Reopen only with a reason.
- `paused`
  Still meaningful, but not part of the current active path.
- `historical`
  Kept for traceability. Does not define current truth.
- `superseded`
  Replaced by a newer file or rule.
- `archived`
  Removed from the normal reading path.

## Page System Rules

1. One page, one clear job.
2. One page, one clear H1.
3. Metadata must match visible page truth.
4. Internal pages must not silently become public pages.
5. Public claims must only reflect stable product reality.

## Human-Friendly Rules

1. Explain what the page is.
2. Explain who it is for.
3. Explain what the user can do next.
4. Use direct language before clever language.
5. Keep the main action visible without scrolling through internal abstractions.

## AI-Friendly Rules

1. Use explicit semantic structure.
2. Keep terminology stable over time.
3. Use direct FAQ language where possible.
4. Make page purpose inferable from H1, section titles, and metadata.
5. Keep public routes, trust pages, and public examples easy to discover.

## Documentation Rules

1. Current truth lives at root.
2. Stable topic lanes live in branches.
3. Specific records live in leaves.
4. Useful leaf conclusions must be promoted upward.
5. Historical leaves must never silently outrank canonical files.

## Update Rules

1. If current truth changes, update the canonical layer first.
2. If a change has a non-trivial reason, log it in `ITERATION-LEDGER.md`.
3. If a repeated problem appears, add it to `FAILURE-ATLAS.md`.
4. If a reusable solution appears, add it to `PATTERN-LIBRARY.md` or `SUCCESS-CASEBOOK.md`.
5. If a canonical change is meaningful, it should also satisfy the governance rules in `CHANGE-GOVERNANCE.md`.

## Current System Direction

This system is meant to help teams recover direction quickly when they become uncertain.

Current direction rules:

1. current canon should stay short enough to read quickly
2. history should remain traceable but should not lead the reading path
3. patterns should be extracted from repeated reality, not from isolated preference
4. every useful change should strengthen future decision quality

## Canon Upgrade Conditions

A new rule may enter canon only if at least one of these is true:

1. it has been reused successfully across more than one real case
2. it solves a repeated failure type that keeps returning
3. it changes the current product or documentation boundary in a durable way
4. it is general enough to survive outside one specific project

## Do Not Expand Unless

Do not add new files, new status labels, or new structural layers unless:

1. a real gap has appeared
2. the gap cannot be handled by an existing file
3. the new file has a clear long-term role
4. the role can be explained in one sentence

## Direction Recovery Rule

When the team feels lost, return to this order:

1. current canon
2. current failure patterns
3. current success patterns
4. current reusable templates

Do not start recovery from historical leaves or from isolated opinions.

## Supporting Control Files

Use these with canon:

- `CHANGE-GOVERNANCE.md`
  to decide whether a rule should change
- `STATE-TRANSITION.md`
  to decide how material should move between states
