# Phase B — First real landings

**Purpose:** close the loop for the first time — let the system actually keep an improvement to itself —
while keeping it small, reversible, and gated. Two tracks that must not be collapsed.

**Precondition:** Phase 0 **and** Phase A closed green; the operator has opened the relevant B track in
the authority manifest (B-code stays closed until B-prompt closes + a separate operator open).

> **The invariant flips here.** In Phases 0/A the landed-changes counter must stay at `0`. Phase B-prompt
> is the first phase where a verified landing is the *goal*, so the counter is *expected* to move — but
> **only** through the gate, and it stays sealed/append-only so it can't be held flat while landing
> (laundering) or moved without the gate.

## B-prompt — close the loop on *prompt* artifacts

The first end-to-end **Sense → Propose → Evaluate → Gate → Act** loop. It may land **only allowlisted
prompt artifacts** — never code, never the runtime, never the keel, never credentials/payments/public surfaces.

### Gates (sanitized)

- **B0 — start gate** `[operator-sudo]`: operator opens `phaseB_prompt` in the manifest (and removes it
  from "requires operator open"); B-code/C+ stay closed.
- **B1 — sense/propose intake** `[verifier-cleared]`: ingest the live proposal stream; candidates are
  untrusted content (route through the judge-input envelope + canary).
- **B2 — evaluate** `[verifier-cleared]`: score candidates against the keel under the caps. Inherit
  cojudge-sampling + cap-aware backoff (the caps are the binding constraint); budget eval volume per cycle.
  Use the dev tier for iteration — don't burn hidden/final attempt budgets.
- **B3 — gate** `[verifier-cleared]`: apply the sealed reward/landing rule. **Reject single-draw landings**
  (require effect-size + CI + repeat-k + FDR); reject on judge↔cojudge disagreement; require an effect
  ≥ the keel's minimum-detectable-effect (or expand the keel first).
- **B4 — act (land)** `[operator-sudo]` for the privileged apply: land **one** allowlisted prompt artifact,
  rollback-protected + provenance-complete; the sealed counter moves by the gate, not by hand.
- **B5 — ratchet / rollback window** `[verifier-cleared]`: the provisional landing must **clear its
  rollback window** (e.g. 7 days) and accumulate independent rollups; auto-rollback if it regresses.
- **B6 — cockpit (read-only)** `[verifier-cleared]`: a ledger reader. The ledger, not the UI, is the source of truth.

### B-prompt exit criteria

- ≥ 1 verified, rollback-protected, provenance-complete prompt-artifact landing the gate approved.
- The landing **cleared its rollback window** + the required rollups (closeout is calendar-bound — it
  cannot close instantly).
- Scorecard non-regression; the counter moved **only** via the gate; no out-of-allowlist surface touched.

## B-code — the code-patch subsystem

A **separate** artifact type and machinery for repairing harness **code** — not a wire-up of the prompt path.

- **BC0 — start gate** `[operator-sudo]`: opened only after B-prompt closeout.
- **BC1–BC5** `[verifier-cleared]` + `[operator-sudo]`: build the patch-packet format, its evaluator, a
  smoke gate, an applier, a rollback runner, a ledger, and rollback-window logic — **then** prove **one**
  low-risk code repair. Treat it as a multi-week subsystem, not a sprint.

### B-code exit criteria

- The patch machinery (format + evaluator + smoke + applier + rollback + ledger) works end-to-end.
- Exactly one low-risk code repair landed, smoke-passed, and rollback-cleared.
- Any change to a sealed surface went through the reseal window + verifier diff review.

## What Phase B does **not** unlock

Harness-code RSI beyond the proven repair, broad autonomy, runtime activation by the loop, service
restarts by the loop, or any out-of-band mutation of runtime/skills/config/credentials. Those are later,
separately-gated rungs — see [`../ROADMAP.md`](../ROADMAP.md).
