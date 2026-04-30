# State Transition

Use this file to define how files, rules, and patterns move between states over time.

## Why This File Exists

State labels are only useful if teams know:

- what each state means
- how something enters that state
- how something leaves that state

Without this, labels drift and lose value.

## State Definitions

### draft

Early material not yet stable enough for normal team reliance.

### active

Currently in use and still changing.

### frozen

Stable enough to stop casual edits.
Can be reopened, but only with reason.

### paused

Still meaningful, but not part of the current active path.

### historical

Kept for traceability.
No longer defines current truth.

### superseded

Directly replaced by a newer rule or file.

### archived

Removed from the normal reading path.
Still available for traceability.

## Transition Graph

`draft -> active -> frozen`

`active -> paused`

`active -> superseded`

`frozen -> active`

`paused -> active`

`superseded -> archived`

`historical -> archived`

## Transition Rules

### draft -> active

Allowed when:

- the material has a clear role
- the team is actively using it
- it is no longer just a speculative note

### active -> frozen

Allowed when:

- the material is stable enough to stop casual change
- current work depends on it staying fixed
- changes now require explicit reason

### frozen -> active

Allowed when:

- new evidence conflicts with the frozen rule
- a repeated failure forces reopening
- an external condition changed significantly

### active -> paused

Allowed when:

- the material still matters
- but it is not part of the current path

### active -> superseded

Allowed when:

- a newer rule or file replaces it directly
- the replacement is clearer and already accepted

### superseded -> archived

Allowed when:

- the replacement is stable
- the old file remains only for traceability

### historical -> archived

Allowed when:

- it is no longer useful in the normal reading path
- it still has historical value

## Reopen Rule

Do not reopen `frozen`, `paused`, or `historical` material casually.

Reopen only when:

- there is a new repeated need
- the current canon is insufficient
- the historical material contains still-relevant evidence

## Archive Rule

Move something to archive when:

- it no longer drives current decisions
- its key lessons are preserved elsewhere
- keeping it in the main path increases noise

## State Hygiene Rule

Every file should make its state easy to infer.

If state is unclear:

- contributors will misuse the file
- AI systems will over-read it
- old content will silently compete with current truth

## Conflict Handling

If a file appears to carry more than one state, use this resolution order:

`superseded > active > frozen > paused > historical > archived`

Examples:

- if something is both `active` and `superseded`, treat it as `superseded`
- if something is both `historical` and `archived`, treat it as `archived`

Reason:

the more restrictive state wins when conflict appears, because it is safer than letting outdated material behave like current truth

## Transition Examples

### Example 1

`active -> frozen`

Situation:
- the guidance became stable enough that casual editing would create more confusion than value

### Example 2

`frozen -> active`

Situation:
- new evidence or repeated failure forced the team to reopen the rule

### Example 3

`active -> superseded -> archived`

Situation:
- a clearer replacement was accepted, then the old file no longer needed to remain in the main reading path
