# Document Tree System

This file defines how documentation should be organized so people and AI systems can find the right truth quickly.

## Tree Model

### Root

Root files define current truth and the first reading path.

Examples:

- project truth
- product boundary
- implementation state
- validation state
- runbook
- update policy

Root file rules:

- keep them few
- keep them current
- keep them stable
- do not turn them into diaries

### Branch

Branch files define one stable topic lane.

Examples:

- SEO / AI-friendly structure
- prompt system
- validation method
- trust layer
- research intake
- documentation governance

Branch file rules:

- each branch governs one domain
- branches do not redefine root truth
- branches collect stable guidance, not narrow one-off records

### Leaf

Leaf files preserve specific records.

Examples:

- single experiment
- single review
- single route implementation note
- single proposal
- single failure review

Leaf file rules:

- narrow scope
- explicit date or context
- no global truth claims by default
- promote useful conclusions upward

## Reading Protocol

Start in this order:

1. Root
2. One branch
3. One leaf only if needed

Do not start from leaves unless:

- the question is explicit
- the needed leaf is known
- the current root and branch have already been read

## Promotion Rules

Promote leaf content upward when:

- a conclusion is now stable
- multiple leaves point to the same lesson
- future work would otherwise repeat the same analysis

Promote branch content to root when:

- it changes current behavior
- it changes product or operational boundary
- it must be obeyed across multiple branches

## Retirement Rules

Mark a file `superseded` or move it to archive when:

- a newer file replaces it
- its conclusions are already preserved elsewhere
- it no longer changes live decisions

## Archive Rules

Archive material should:

- remain linkable
- remain searchable
- stop appearing in the normal first-read path

Archive material should not:

- define live rules
- be required reading for new contributors

## Example Ownership Map

- root:
  current truth
- branch:
  topic lane
- leaf:
  record or evidence

This is the main anti-chaos rule:

`current truth at root, stable guidance in branches, evidence in leaves`
