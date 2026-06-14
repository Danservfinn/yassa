# Yassa doctrine

The operating discipline for building and running a governed self-improvement loop. This is the part
that doesn't live in any single tool — it's the *judgment* Yassa encodes.

## 1. The three principals

Yassa separates **building**, **verifying**, and **authorizing** into three principals that never collapse
into one. Collapsing them is how self-improving systems go wrong.

| Principal | Who | Privilege | Job |
|---|---|---|---|
| **Implementer** | an agent session (the "loop") | **unprivileged** | Builds drafts, runs local checks, writes receipts, commits to a working substrate. Write-denied on every sealed surface. |
| **Verifier** | a *separate* agent session | unprivileged | Independently **reproduces** each gate's evidence, reviews the unified diff for smuggled logic, re-checks the invariant every turn, clears or blocks gates. Authors no receipt it then verifies. |
| **Operator** | a human | the **only** root | Runs every privileged step: `sudo`, seal/unseal/reseal, supplies credentials, authors ground-truth labels, mints/removes the run-enable token, and makes the final phase declaration. |

Why the human holds root: a self-modifying system that can run privileged commands can grant *itself*
those privileges. The loop and even its verifier must run as a principal that cannot escalate.

Why the verifier is separate: an agent that both builds and signs off on its own work has no independent
check. The verifier **re-derives** the evidence from scratch rather than trusting the builder's report.

## 2. The never-move invariant

Before a phase begins, name the **one measurable thing that must not change** during it, and record its
baseline. Re-check it **every turn**. If it moves when it shouldn't, treat it as an incident — stop and
investigate — not as progress.

- In the containment and evaluator-revival phases, the invariant is typically a **"landed changes"
  counter** held at zero: you are fixing *measurement*, not changing the system. Any movement = something
  landed that shouldn't have.
- The invariant **flips** at the first real-landing phase: there, a verified landing is the *goal*, so the
  counter is *expected* to move — but only through the gate, and the counter stays sealed/append-only so it
  can't be held flat while landing (laundering) or moved without the gate.

The invariant is the single fastest signal that something has gone wrong. Cheap to check, decisive when violated.

## 3. The seal mechanism

Every surface the loop must not tamper with — the transport, the reward/judge config, the containment
policy, the authority manifest, the baseline scorecard — is **sealed**:

- **Owned by a non-loop principal** (e.g. `root:metaharness`) so the loop's UID can't write it.
- **OS-immutable** (e.g. macOS `chflags uchg`, Linux `chattr +i`) so even a same-group write fails.
- Append-only where it must grow (audit logs): `uappnd` / `chattr +a`.

The loop can *read* sealed files (to use them) but never *write* them. Verify the posture with negative
probes: as the loop principal, attempt a write/unlink/unlock and assert it **fails**.

### The reseal window (how a sealed surface changes safely)

1. **Implementer** writes a sibling **draft** (`file.py.<gate>draft`) — it cannot touch the sealed file.
2. **Verifier** reviews the unified diff `diff sealed draft` for smuggled logic and records the draft's sha256 (**R5**).
3. **Operator** unlocks → installs the reviewed draft → re-owns to the non-loop principal → reseals → removes the draft.
4. **Verifier** does **post-window TOCTOU**: installed file's sha256 **==** the reviewed draft's sha256;
   still owned + sealed; loop writes still denied; the import-closure check still clean; invariant unchanged.

The TOCTOU step closes the gap between "what was reviewed" and "what got installed." Never accept a hash
alone — review the **diff**.

## 4. The run-enable token (fail-closed liveness)

Live model calls / daemons are gated by an **operator-owned token** (a file the loop principal cannot
mint, modify, or delete). Absent ⇒ no live runs (fail closed). The operator mints it **only** for a
specific live round-trip, then removes it. **Never** mint it during a reseal/unlock window.

## 5. Authority labels per gate

Tag every gate/step with who may execute it:

- `[verifier-cleared]` — code/build/aggregation the verifier can clear.
- `[operator-sudo]` — privileged execution; human only (the loop running as root would let the improved system escalate too).
- `[operator-labels]` — ground-truth / eval-anchor data; human-authored only, never model-authored (a model writing its own answer key is circular).

## 6. The verification protocol (per gate)

1. **Reproduce, don't trust.** The verifier re-runs the gate's checks itself; the builder's self-report is a hint, not evidence.
2. **Review the diff, not the hash.** Read the unified diff for re-enabled forbidden paths, obfuscated imports, scope creep.
3. **Static + behavioral.** Pair text/AST scans (forbidden patterns in *active code*, import-closure seal) with behavioral probes (does the forbidden call actually fail closed?).
4. **Re-check the invariant every turn.**
5. **Post-window TOCTOU** after any operator reseal.
6. **No bodies in receipts.** Persist hashes + aggregates; never raw candidate/case content.

## 7. Receipts

Every gate emits a receipt: gate id + authority label, the before/after commands and summarized output,
files changed, live-probe results (prompt bodies omitted), provider/model/resolved-snapshot/call-id/token
counts for any model call, a rollback path, a secret-handling statement, and a `passed | blocked |
rolled-back` verdict. Receipts are the audit trail; they must be reproducible and secret-free.

## 8. Fail closed, always

Missing credentials, throttled providers, an absent run-enable token, an unresolvable model pin, a cap
exceeded — every one of these must **block or queue**, never silently fall back to an unreviewed path.
A self-improvement loop that fails *open* will route around its own safety.
