---
name: gated-implementation-verifier
description: Execute a safety-critical / irreversible implementation plan across two sessions with an independent verifier and a human operator. Use when work touches shared state, containment, an eval/governance keel, or anything with sudo, seals, deletions, or self-modification. The implementer builds; this skill is the verifier that independently reproduces each gate's evidence, reviews diffs for smuggled logic, guards a never-move invariant, and routes privileged steps to the operator.
---

# Gated implementation verifier

Run a plan as **gated, two-session work**: a separate **implementer** session builds each gate; **this**
session is the **verifier** that independently re-derives the evidence and clears or blocks the gate; a
**human operator** runs every privileged step. This is the execution side of the Yassa doctrine — use it
for the safety-critical class of work, not routine single-session tasks.

## When to use

Use when the plan touches shared state, is hard to reverse, or is safety-critical: containment,
permissions, migrations, anything with `sudo`, deletions, or an eval/governance keel — especially a
**self-modifying** system. Routine work does not need this.

## The three principals (never collapse them)

- **Implementer** (a separate session, unprivileged): builds drafts, runs local checks, writes receipts, commits.
- **Verifier** (this session, unprivileged): independently **reproduces** each gate's evidence, reviews the
  unified diff for smuggled logic, re-checks the invariant every turn, clears/blocks. Authors no receipt it then verifies.
- **Operator** (human, the only root): runs `sudo`, seals/reseals, supplies credentials, authors
  ground-truth labels, mints/removes the run-enable token, makes phase declarations.

## Required plan inputs

The plan must provide (see Yassa's gate specs for the shape):

1. **Discrete gates** with explicit, machine-checkable exit criteria.
2. **A never-move invariant** — the one measurable thing that must not change, plus its baseline value.
3. **Per-gate authority labels** — `[verifier-cleared]`, `[operator-sudo]`, `[operator-labels]`.
4. **Staged, reversible privileged steps** — build-and-test (reversible) → prove the mechanism on one
   target → full apply + immediate probes, with a checksummed rollback.

## Coordination

Keep a single **HANDOFF** doc both sessions append to: gate signals (`[GATE REQ]` from the implementer,
`[GATE CLR]` / `[GATE BLOCKED]` from the verifier), a gate ledger, and a verifier log (one entry per gate).

## The verifier loop (per gate)

1. **Re-check the invariant** first. If it moved unexpectedly → incident; stop.
2. **Reproduce the evidence** yourself — re-run the gate's checks; the implementer's self-report is a hint, not proof.
3. **Review the diff, not the hash** — read the unified diff for re-enabled forbidden paths, obfuscated
   imports, scope creep. Pair with static scans (forbidden patterns in *active code* only; import-closure
   seal check) and behavioral probes (does the forbidden call fail closed?).
4. **Route privileged steps to the operator.** Never run `sudo` yourself; hand the operator a reviewed,
   copy-pasteable block (sha-gated before any install). Granting the loop/verifier root would let the
   implemented system escalate too.
5. **Post-window TOCTOU** after any reseal: installed file's sha256 **==** the reviewed draft's sha256;
   still owned + sealed; loop writes denied; import-closure clean; invariant unchanged. **Verify on disk —
   never trust a pasted readback.**
6. **Clear or block** with a HANDOFF entry; emit/append the receipt (hashes + aggregates only, no bodies, no secrets).

## Hard stops (escalate to the operator, do not proceed)

- A `sudo` / seal / credential / ground-truth-label step (operator-only).
- The invariant moved when it shouldn't have.
- A diff contains logic you did not expect (smuggled behaviour).
- A run-enable token would be present during an unlock/reseal window (forbidden).
- Any sign of measurement laundering (counter held flat while landing, or moved without the gate).

## Anti-patterns

- Trusting a SHA or a pasted readback instead of re-deriving on disk.
- Letting one principal both build and sign off a gate.
- Minting the run-enable token "just to test" during an unlock window.
- Scanning comments/docstrings as if they were active code (false positives) — or skipping the scan entirely.
- Weakening a detector / threshold to make a gate pass. Fix the cause, or block.
