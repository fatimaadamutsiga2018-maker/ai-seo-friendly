# Pattern Library

Use this file to map recurring needs to recommended paths.

## Pattern Template

```text
## Pattern Name
- Need:
- Trigger Signal:
- Input:
- Output:
- Recommended Path:
- Why This Path:
- Prompt / Structure Pattern:
- Execution Steps:
- Risks:
- Metrics to Watch:
- When Not To Use:
```

## Patterns

## New Product Homepage
- Need:
  Create a homepage that humans and AI systems both understand quickly.
- Trigger Signal:
  The homepage is carrying multiple competing jobs or users cannot tell what the product is.
- Input:
  Product promise, primary CTA, proof block, trust links.
- Output:
  A homepage structure with one dominant role.
- Recommended Path:
  Use a single-message hero, a short how-it-works section, one proof section, and one clear CTA.
- Why This Path:
  It keeps intent clear and avoids mixed page roles.
- Prompt / Structure Pattern:
  `What this is -> How it works -> Why trust it -> Next action`
- Execution Steps:
  1. Write the single primary homepage job.
  2. Remove unrelated second jobs.
  3. Add a direct CTA.
  4. Add one trust/proof section.
  5. Add one FAQ or clarification block if needed.
- Risks:
  Overloading the homepage with too many product modes.
- Metrics to Watch:
  bounce rate, CTA click-through, AI summary correctness, page-title relevance
- When Not To Use:
  When the page is not a homepage and has a narrower role.

## Creation Page
- Need:
  Build a page where the user should immediately start using the tool.
- Trigger Signal:
  Users scroll through explanation before they understand where to act.
- Input:
  Core inputs, one primary action, result area.
- Output:
  A page where the user sees action first and explanation second.
- Recommended Path:
  Put core inputs first, show the main result stage second, and remove explanatory noise.
- Why This Path:
  Creation pages should drive action, not explain internal abstractions.
- Prompt / Structure Pattern:
  `Input area -> Generate button -> Result stage -> Small supporting guidance`
- Execution Steps:
  1. List the minimum required inputs.
  2. Put them above the fold.
  3. Make the primary action visually dominant.
  4. Move secondary explanation below or beside the action path.
- Risks:
  Turning the page into a settings dashboard.
- Metrics to Watch:
  first action time, completion rate, form abandonment, confusion feedback
- When Not To Use:
  When the page is intended for browsing or learning rather than action.

## Example Gallery
- Need:
  Show examples without confusing them with product guarantees.
- Trigger Signal:
  Teams start using attractive examples as proof of unsupported product capability.
- Input:
  Example cards, labels, route back to creation.
- Output:
  A gallery that supports trust without overclaiming.
- Recommended Path:
  Label examples clearly and route back into creation.
- Why This Path:
  Good examples support trust, but should not overclaim capability.
- Prompt / Structure Pattern:
  `What this gallery shows -> example cards -> return to create`
- Execution Steps:
  1. Define what qualifies as an example.
  2. Label cards clearly.
  3. Add a route back into the create path.
  4. Separate examples from core capability claims.
- Risks:
  Letting example quality redefine product truth.
- Metrics to Watch:
  create-page click-through, misinterpretation risk, content/claim mismatch
- When Not To Use:
  When examples are private, user-owned, or indexability is unclear.

## Freeze A Stable Baseline And Stop Reopening It
- Need:
  Stop a team from endlessly retuning a line that is already good enough for the current product boundary.
- Trigger Signal:
  The same direction keeps receiving new tuning passes even though the active product path already accepts it.
- Input:
  current accepted output, older stronger references, current runtime behavior, current product boundary
- Output:
  one frozen baseline with explicit do-not-reopen conditions
- Recommended Path:
  choose one keeper output, preserve the key structural traits, lock the emotional target, and require a concrete regression reason before reopening
- Why This Path:
  without a freeze rule, teams keep spending effort polishing one lane instead of progressing the real blockers
- Prompt / Structure Pattern:
  `keeper -> freeze traits -> freeze emotion -> freeze reopen conditions`
- Execution Steps:
  1. review the current accepted output against older stronger references
  2. keep only the traits still needed in the current runtime baseline
  3. lock the emotional target
  4. write an explicit do-not-reopen rule
  5. move future effort to unresolved lanes
- Risks:
  freezing too early can hide unresolved quality issues
- Metrics to Watch:
  repeated reopen attempts, budget spent on one accepted lane, inability to move to the next blocker
- When Not To Use:
  when the accepted line still fails the active product promise or still regresses in live use

Real project example:

- `rainy_window_solo` in `pet-ai-companion`
- evidence came from the 2026-04-18 freeze / final lock entries and the current prompt baseline docs

## Capability Snapshot Before Testing
- Need:
  stop contributors from testing against the wrong capability assumption
- Trigger Signal:
  the same wrong test path is reopened repeatedly because model docs, helper support, and live router support are being conflated
- Input:
  model docs, helper code, router code, current public product boundary, current runtime notes
- Output:
  one capability snapshot that separates:
  - documented capability
  - helper-level support
  - router-level support
  - current live product exposure
- Recommended Path:
  create one explicit capability snapshot and require it in the read order before testing or model choice
- Why This Path:
  it prevents repeated waste caused by boundary ambiguity and makes later success cases reproducible
- Prompt / Structure Pattern:
  `documented support -> helper support -> router support -> current caution -> source files`
- Execution Steps:
  1. inspect model docs or observed capability notes
  2. inspect helper implementation
  3. inspect router implementation
  4. record the live product boundary separately
  5. require future testers to read the snapshot first
- Risks:
  the snapshot itself can become stale if helpers or router code change without updating it
- Metrics to Watch:
  number of repeated wrong-path tests, repeated capability questions, time lost to setup misunderstanding
- When Not To Use:
  when the system is trivial and has only one model, one mode, and no helper/router distinction

Real project example:

- `pet-ai-companion`
- the 2026-04-18 image-model capability snapshot was created after repeated confusion over which image modes were truly available in the current system

## Keep Auxiliary Helpers Bounded
- Need:
  preserve the usefulness of a helper feature without letting it silently redefine the core product or testing path
- Trigger Signal:
  contributors start treating an advisory helper as if it were a substitute for the main workflow or the main reasoning layer
- Input:
  helper purpose, current core workflow, current failure risk, cost / fallback constraints
- Output:
  a bounded helper definition that explains what the helper is, what it is not, and when it may be used
- Recommended Path:
  keep the helper manual, advisory, and clearly secondary until it is stable enough to become a core path
- Why This Path:
  it preserves experimentation value without polluting the main product promise or confusing future contributors
- Prompt / Structure Pattern:
  `helper purpose -> helper limits -> allowed use -> disallowed use`
- Execution Steps:
  1. define the helper's narrow role
  2. define what it must not replace
  3. keep its UI and docs secondary to the main path
  4. add fallback behavior if the helper is unstable or costly
  5. restate the boundary in canonical docs
- Risks:
  helpers easily grow into pseudo-core features without enough stability
- Metrics to Watch:
  contributor misuse, product-copy confusion, cost growth, false capability claims
- When Not To Use:
  when the helper already is the core product path or is fully stable enough to replace the current main path

Real project example:

- `pet-ai-companion`
- the 2026-04-19 reference-analysis boundary clarification explicitly kept reference analysis as an advisory layer rather than a reverse-prompt or core-generation substitute
