# Success Casebook

Use this file to preserve reusable wins, not just isolated successes.

## Case Template

```text
## Success Case
- Use Case:
- Replication Steps:
- Minimum Conditions:
- Winning Pattern:
- Why It Worked:
- Failure Variant:
- Boundaries:
- Can It Generalize:
```

## Cases

## Root-First Documentation Start
- Use Case:
  Reduce onboarding time and wrong-phase reading.
- Replication Steps:
  1. define a small canonical root set
  2. force contributors to read it first
  3. move narrow evidence out of the first-read path
- Minimum Conditions:
  Root files must be short, current, and visible.
- Winning Pattern:
  Force new contributors to read a small canonical root set first.
- Why It Worked:
  It removed ambiguity about current truth.
- Failure Variant:
  If root files become bloated, contributors start skipping them and confusion returns.
- Boundaries:
  Root files must stay short and maintained.
- Can It Generalize:
  Yes, to almost any product documentation system.

## Page Role Separation
- Use Case:
  Improve human clarity and AI parseability.
- Replication Steps:
  1. name each public page's single job
  2. remove mixed secondary jobs
  3. align copy, metadata, and CTA to that job
- Minimum Conditions:
  Teams must agree that not every page can carry every message.
- Winning Pattern:
  Separate create, browse, example, and trust roles instead of merging them.
- Why It Worked:
  Search intent, visible copy, and user behavior all aligned better.
- Failure Variant:
  If examples or trust copy keep bleeding back into the create page, the page loses action clarity again.
- Boundaries:
  Requires discipline in page planning.
- Can It Generalize:
  Yes, especially for product sites and AI tools.

## Explicit Next Action Blocks
- Use Case:
  Help users and agents understand what to do after understanding the page.
- Replication Steps:
  1. identify the most natural next action
  2. expose it clearly at the end of the section or page
  3. keep the CTA language literal
- Minimum Conditions:
  The target route and action must already be real and usable.
- Winning Pattern:
  End sections with explicit next-step links or CTAs.
- Why It Worked:
  It reduced ambiguity and improved route-to-route coherence.
- Failure Variant:
  If the CTA points to a weak or misleading page, the clarity win disappears.
- Boundaries:
  The CTA must match the actual product path.
- Can It Generalize:
  Yes, broadly.

## Real Upload -> Prepare -> Generate -> Persist Loop
- Use Case:
  Move a project from scaffold status into a real provider-backed generation system with persistent records.
- Replication Steps:
  1. wire upload storage
  2. create a persistent asset record
  3. send one prompt through the model router
  4. persist generation output and metadata
  5. reopen output through a stable task or record view
- Minimum Conditions:
  working storage, a persistent database layer, and one functioning provider path
- Winning Pattern:
  establish one complete end-to-end loop before expanding themes, variants, or advanced modes
- Why It Worked:
  once the core loop was real, future work stopped re-solving scaffolding and could focus on quality or product boundary
- Failure Variant:
  if teams expand capability lanes before the base loop is stable, they confuse infrastructure instability with product instability
- Boundaries:
  this proves the core loop exists, not that every theme or style is stable
- Can It Generalize:
  yes, especially for AI products that risk building too many half-finished capability branches

Real project example:

- `pet-ai-companion`
- the 2026-04-09 `anthropomorphic identity calibration` entry established a real upload -> anchor -> generate -> persist loop with MiniMax and gave later work a stable baseline

## Consolidate A Live Theme Into One Runbook
- Use Case:
  stop active work from depending on scattered memory, logs, image folders, and half-remembered conclusions
- Replication Steps:
  1. identify one active theme that people keep reopening
  2. gather prompt logic, routing notes, keeper assets, known failures, and next allowed variable
  3. merge them into one runbook
  4. point the root entry path at that runbook
- Minimum Conditions:
  the theme must still be active enough to justify a dedicated operating note
- Winning Pattern:
  create a single operational runbook for the active theme instead of forcing later contributors to reconstruct it from logs and memory
- Why It Worked:
  it reduced restart cost and made later sessions begin from the same current frame instead of a private reconstruction
- Failure Variant:
  if the runbook is not kept current, contributors may trust it too long and ignore newer canonical changes
- Boundaries:
  this works best for active themes or frozen baselines that are reopened often
- Can It Generalize:
  yes, especially for any product area where one live theme or workstream is repeatedly resumed by different contributors

Real project example:

- `pet-ai-companion`
- the 2026-04-19 `godfather_cat` runbook consolidation turned one active theme into a single current operational reference instead of a scattered memory problem

## Promote A Capability Snapshot Into The First-Read Path
- Use Case:
  stop future contributors from choosing providers or test paths from memory
- Replication Steps:
  1. build one explicit capability snapshot
  2. separate documented support, helper support, router support, and live exposure
  3. add the snapshot to the first-read entry path
  4. require future tests to reference it before provider choice
- Minimum Conditions:
  the project has enough provider/model complexity that memory-based testing keeps failing
- Winning Pattern:
  elevate the capability snapshot into the canonical read order instead of leaving it as an optional side note
- Why It Worked:
  once the capability snapshot became mandatory reading, provider and model choices stopped depending entirely on remembered assumptions
- Failure Variant:
  if the snapshot is not kept current when helper or router behavior changes, it will become a new source of wrong certainty
- Boundaries:
  this is most valuable in multi-provider systems with helper/router gaps; trivial single-path products may not need it
- Can It Generalize:
  yes, especially for AI systems where documented capability, helper capability, and live exposure differ

Real project example:

- `pet-ai-companion`
- the 2026-04-18 capability snapshot was promoted into `START-HERE`, `ENGINEERING-RUNBOOK`, and `VALIDATION-STATE` so future sessions had to read it before testing
