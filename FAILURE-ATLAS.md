# Failure Atlas

Use this file to document repeated failure types so teams do not step into the same trap twice.

## Failure Template

```text
## Failure Type
- Symptoms:
- Early Warning Signal:
- Detection Method:
- Root Cause:
- Do Not Do:
- Safer Alternative:
```

## Failures

## Mixed-Intent Page
- Symptoms:
  The page tries to explain the brand, provide examples, act as a tool, and answer FAQs all at once.
- Early Warning Signal:
  New sections keep being added because stakeholders cannot agree on the page's main job.
- Detection Method:
  Ask: "What is the single primary action or understanding this page exists for?"
- Root Cause:
  No single page job was defined.
- Do Not Do:
  Add every stakeholder's content to the same page.
- Safer Alternative:
  Split by page role and keep one dominant intent per page.

## Decorative Structure With No Semantic Value
- Symptoms:
  The page looks good visually but headings do not explain what the page does.
- Early Warning Signal:
  Designers rename headings for tone while losing page-role clarity.
- Detection Method:
  Strip the styling and read only the headings. If the page job disappears, structure failed.
- Root Cause:
  Visual design outranked semantic clarity.
- Do Not Do:
  Use headings only as style devices.
- Safer Alternative:
  Keep one clear H1 and meaningful H2 groups.

## Historical Notes Overriding Current Truth
- Symptoms:
  New contributors reopen old directions or repeat closed experiments.
- Early Warning Signal:
  New work starts from leaves, archives, or old summary docs before canon.
- Detection Method:
  Ask contributors what they read first. If they start from history, the reading path is broken.
- Root Cause:
  Historical leaves remained too close to the active reading path.
- Do Not Do:
  Make old experiments required reading by accident.
- Safer Alternative:
  Promote useful conclusions upward and archive historical leaves.

## Metadata-Promise Mismatch
- Symptoms:
  Search snippets promise features the visible page does not support.
- Early Warning Signal:
  Metadata gets edited separately from visible page content.
- Detection Method:
  Compare title/description to the live page and ask whether the promise is actually fulfilled.
- Root Cause:
  Metadata was written for keywords, not product truth.
- Do Not Do:
  Write aspirational titles and descriptions.
- Safer Alternative:
  Make metadata match page reality exactly.

## Customer Path Hijacked By Internal Presets
- Symptoms:
  uploaded user images silently rely on internal named presets or hidden identity shortcuts, producing a path that does not reflect real customer input
- Early Warning Signal:
  the system behaves differently for internal benchmark pets than for ordinary uploaded pets
- Detection Method:
  compare named internal subjects against an ordinary upload and inspect whether the output depends on hidden preset identity features
- Root Cause:
  internal convenience presets leaked into the normal generation path
- Do Not Do:
  treat internal benchmark names as if they were equivalent to normal uploaded customer images
- Safer Alternative:
  separate internal presets from the customer path and require explicit user-provided or photo-derived identity signals

Real project example:

- `pet-ai-companion`
- the 2026-04-16 `manual identity entry` change explicitly stopped relying on silent named-cat presets in the default path

## Capability Boundary Ambiguity
- Symptoms:
  new collaborators misread what the system or model helper actually supports, then spend repeated effort testing the wrong path or repeating the same invalid assumption
- Early Warning Signal:
  the team cannot answer in one sentence whether the current stack supports `text-to-image`, `image-to-image`, `multi-image`, or only a helper-level capability not yet exposed in the live route
- Detection Method:
  before testing, ask the contributor to state:
  1. what the model is documented to support
  2. what the current helper supports
  3. what the current router actually uses
  4. which file proves each claim
- Root Cause:
  capability information was previously scattered across logs, helper code, model notes, and memory, which made it easy to confuse:
  - model docs
  - helper support
  - router support
  - current public product surface
- Do Not Do:
  do not begin provider or capability testing from memory, rumors, or partial notes
- Safer Alternative:
  maintain one explicit capability snapshot and require contributors to read it before reopening tests or choosing a model path

Real project example:

- `pet-ai-companion`
- the 2026-04-18 capability-reset and capability-snapshot work was added after repeated confusion about which image modes were actually implemented versus merely documented

## Mixed Mature And Experimental Surface
- Symptoms:
  users or contributors cannot tell which parts of a product page are stable public capability and which parts are still experimental helpers or lab-only work
- Early Warning Signal:
  one page contains both launch-safe create flow and wider experimental controls, while product wording still treats them as one surface
- Detection Method:
  ask a new contributor to describe the public promise in one sentence; if they include unstable helpers or lab paths, the surface is mixed
- Root Cause:
  stable and unstable lanes were exposed together before the product boundary was made explicit
- Do Not Do:
  do not let exploratory helpers, wider controls, or experimental scene lanes sit in the same default surface as the main public path
- Safer Alternative:
  split public and experimental surfaces clearly, then keep public copy and controls aligned only to the stable lane

Real project example:

- `pet-ai-companion`
- the 2026-04-12 launch-cut work and the 2026-04-12 Studio public/lab split were necessary because the creation surface was carrying both launch-safe and experimental meanings at once

## Tooling Contract Drift
- Symptoms:
  a script, helper, or automation flow still assumes an older input contract and starts failing or producing misleading results after the main workflow changes
- Early Warning Signal:
  the live app works, but older helper scripts or test runners break on missing fields or outdated payload assumptions
- Detection Method:
  compare the current live route contract against older test scripts and helper tools after any workflow or payload change
- Root Cause:
  the main product path evolved, but dependent tooling was not updated at the same time
- Do Not Do:
  do not trust old helper scripts just because they worked before the latest workflow change
- Safer Alternative:
  treat every workflow-contract change as a trigger to review and realign dependent tooling

Real project example:

- `pet-ai-companion`
- the 2026-04-17 validation sweep exposed that `scripts/run-single-scenario.mjs` had become stale after `/api/pet-assets` changed its identity-input expectations
