# Research Intake

Use this file to handle external inputs before they are promoted into reusable system assets.

This file is not a dump of links.
It exists to convert outside material into usable internal knowledge.

## Why This File Exists

Teams often collect:

- GitHub repos
- skills
- marketplaces
- product pages
- prompt examples
- blog posts
- screenshots
- workflow notes

These can become valuable inputs.
But without structure, they become:

- noise
- duplicated reading
- repeated misinterpretation
- context overload for new collaborators

This file solves that by turning external input into a controlled intake layer.

## Role In The System

This file sits before:

- `PATTERN-LIBRARY.md`
- `FAILURE-ATLAS.md`
- `SUCCESS-CASEBOOK.md`
- `CURRENT-CANON.md`

Flow:

`external input -> screening -> extraction -> validation -> promotion`

## Source Types

Common input types:

- GitHub repository
- OpenClaw skill
- ClawHub package
- product page
- technical documentation
- prompt example
- benchmark workflow
- blog post or tutorial
- recorded internal note from another project

## Intake Template

```text
## Intake Item
- Source:
- Type:
- Problem This May Solve:
- What Looks Useful:
- What To Ignore:
- Current Status:
- Promotion Target:
- Notes:
```

## Status Vocabulary

- `unreviewed`
  not yet screened
- `screened`
  reviewed for relevance and noise
- `extracted`
  useful lessons have been identified
- `promoted`
  useful lessons have already moved into another system file
- `rejected`
  not worth carrying forward

## Evaluation Rules

Every input should answer these first:

1. what problem might this solve
2. what exact part is useful
3. what should be ignored
4. where should the useful lesson go next

If those four answers are missing, the item should not stay in active intake.

## Promotion Targets

Promote an intake item into:

- `PATTERN-LIBRARY.md`
  if it reveals a reusable method
- `FAILURE-ATLAS.md`
  if it reveals a repeated failure or risk
- `SUCCESS-CASEBOOK.md`
  if it reveals a reusable win with clear conditions
- `CURRENT-CANON.md`
  only if the lesson is now stable enough to become a live rule

## Rejection Rules

Reject an input when:

- it only shows results but not method
- it depends on hidden private resources
- it cannot be reproduced
- it is mostly aesthetic inspiration with no operational value
- it duplicates a stronger source already kept
- it creates more reading burden than decision value

## Anti-Noise Rules

Do not keep an intake item just because:

- it looks impressive
- it uses advanced terminology
- it is popular on social platforms
- it came from a respected source

Keep it only if it has a real future role.

## Example Intake Entries

## Example 1
- Source:
  external product page
- Type:
  product page
- Problem This May Solve:
  creation-page interaction order
- What Looks Useful:
  keeps main action and result stage visible early
- What To Ignore:
  brand copy, paid-plan framing, proprietary assets
- Current Status:
  extracted
- Promotion Target:
  `PAGE-TEMPLATES.md`
- Notes:
  useful for create-page layout, not for product claims

## Example 2
- Source:
  external prompt tutorial
- Type:
  prompt example
- Problem This May Solve:
  richer prompt structure for a specific style lane
- What Looks Useful:
  lighting language and composition layering
- What To Ignore:
  model-specific suffixes that do not apply to the current stack
- Current Status:
  screened
- Promotion Target:
  `PATTERN-LIBRARY.md` or `SUCCESS-CASEBOOK.md` only after validation
- Notes:
  do not move directly into canon

## Working Rule

External research is not yet a system asset.
It becomes a system asset only after:

1. screening
2. extraction
3. validation
4. promotion
