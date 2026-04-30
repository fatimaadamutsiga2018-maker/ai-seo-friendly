# Iteration Ledger

Use this file to record why the system changed.

Do not use it for general status updates.
Use it only when a rule, structure, or pattern changed in a meaningful way.

## Entry Template

```text
## YYYY-MM-DD | short change title
- Changed:
- Previous State:
- Reason:
- New Rule:
- Tradeoff:
- Follow-up:
```

## Example Entries

## 2026-04-19 | move from page-overview docs to root-first entry path
- Changed:
  The system now requires new contributors to start from the canonical root set before entering branches or leaves.
- Previous State:
  Contributors often started from topical leaves or old drafts and reconstructed current truth incorrectly.
- Reason:
  Too much history sat near current guidance, creating repeated confusion and duplicate work.
- New Rule:
  Root files define current truth; branch and leaf files are secondary.
- Tradeoff:
  Root files require stricter maintenance.
- Follow-up:
  Keep archive and promotion rules aligned with the root-first system.

## 2026-04-19 | separate current canon from history
- Changed:
  Current rules and historical explanation are now treated as different layers.
- Previous State:
  Teams mixed active rules and historical rationale in the same files.
- Reason:
  Mixed layers increase onboarding time and weaken decision clarity.
- New Rule:
  Current rules live in `CURRENT-CANON.md`; change reasons live here.
- Tradeoff:
  Changes must now be documented twice when important.
- Follow-up:
  Keep entries short and reason-focused.

## 2026-04-19 | add capability-snapshot rule before testing
- Changed:
  The system now requires a capability snapshot before provider-level testing or model selection when capability boundaries are non-trivial.
- Previous State:
  Capability details were scattered across helper code, logs, model notes, and informal memory, making it easy to confuse documented support with actual routed support.
- Reason:
  Contributors repeatedly reopened testing from the wrong assumption, which caused wasted effort and made successful later paths hard to reproduce.
- New Rule:
  Before testing, contributors must verify documented model capability, helper support, router support, and live product exposure from one explicit snapshot.
- Tradeoff:
  Testing gains a small read-before-run cost, but loses far less time to repeated wrong-path testing.
- Follow-up:
  Keep capability snapshots updated whenever helper or router behavior changes.
