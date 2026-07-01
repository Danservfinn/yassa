# Yassa — build log

Dated milestones from the live deployment behind this framework. Public-safe: no private paths, keys,
or held-out data — the operator's private receipts hold the detail; this is the narrative.

## Phase 0 + Phase A — make measurement trustworthy (landing nothing)

- Revived and **sealed the evaluator keel**: OS-level immutability, owned by a non-loop principal, with
  the loop's own principal write-denied — verified by attempting a write *as the loop* and being refused
  ("operation not permitted"), not by convention.
- Stood up role-routed transport, a composed reward, judge governance with a **cross-vendor cojudge**,
  held-out anchors, and a baseline scorecard.
- Closed green with the **never-move invariant held end to end.** The point of the whole phase: make the
  measurement trustworthy *before* anything is allowed to land.

## Phase B-prompt — the first landing phase

- **First live cycle → a botched landing, caught.** The proposer's live path reused a *dry-run* label,
  promoting a **mislabeled artifact** — a provenance defect. The invariant stayed at `0`; it refused to
  move for a defective landing.
- **Rollback, not a cover-up.** An independent verifier caught it and rolled it back — pointer restored,
  incident recorded, history preserved in the append-only, hash-chained ledger.
- **Root-cause fix + keel-integrity drill.** Fixed the labeling defect and repaired four integrity issues
  in one batched, human-authorized reseal — including decoupling a self-check from a drifting external
  repo so it verifies *snapshot integrity*, not fleet version.
- **Clean re-land.** A properly-labeled candidate evaluated **eligible**, beating the prior baseline, with
  the primary judge and the independent cojudge both scoring it high at near-zero disagreement. Applied
  only under the operator's explicit authorization; post-landing checks — pointer flip, ledger hash-chain,
  seal integrity — all green. **And the invariant still `0`**: a provisional landing does not count until
  its rollback window clears.
- **A finding worth its own note — the injection-defense paradox.** The prompt being improved handles
  untrusted incident data, so it *must* discuss defending against prompt injection — which repeatedly
  tripped the pipeline's pattern-based injection detectors, at one point flagging the judges' own positive
  reviews. Pattern-matching can't tell *defend-against-X* from *do-X*, and a target whose job is security
  will trip security filters. It turned out **flaky, not fatal** (a later clean candidate cleared it), so
  the fix is smarter detection and target selection — not weaker safety.

## Now

A clean, verified landing sits in its 7-day rollback window. The **first _counted_** self-modification —
the invariant's first legitimate move — is one human-gated clearance away. Containment is the proven part;
throughput is next.
