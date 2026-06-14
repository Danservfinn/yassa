# Yassa roadmap — the phased rollout

Self-improvement is unlocked one rung at a time. Each phase has machine-checkable exit criteria and is
opened by the operator in the authority manifest only after the previous phase closes green with real
evidence. **You cannot skip rungs**, and later rungs stay locked by default.

The ordering is deliberate: **make measurement trustworthy before you let anything change**, and **change
words before you change machinery.**

## Phase 0 — Containment & substrate

*Build the ground the rest stands on. Land nothing.*

- A versioned **metaharness** substrate (a real git repo) for the Evaluate→Gate→Act half.
- **Real OS-level containment**: sealed surfaces owned by a non-loop principal, with negative/positive
  write probes proving the loop principal is denied. Declared runtime execution model + UID/EUID proof.
- An **out-of-tree, encrypted held-out golden set** (see `ARCHITECTURE.md` for the contract).
- A **fail-closed transport** with per-role routing and call caps.
- An anti-corruption layer around your agent runtime (don't let the loop mutate the runtime out of band).
- A liveness watchdog and an **authority manifest defaulting to "Phase 0 only / nothing else open."**
- **Invariant:** the landed-changes counter stays at zero.

Exit: an independent out-of-tree containment verifier passes; seals proven; golden-set minimums met;
authority manifest sealed; zero landed movement.

## Phase A — Evaluator revival (the keel)

*Make "is this better?" trustworthy. Still land nothing.*

- Permanent, sealed proposer/judge/cojudge **adapters** behind the role-routed transport.
- **Reward composition governance** enforced in code: a deterministic/model-free floor, bounded
  model-judge and pattern-match weights, a judge↔cojudge disagreement auto-reject, no single-draw
  landing (effect-size + CI + repeat-k + FDR), non-floating model pins.
- **Prompt-injection hardening** of judge inputs (trusted rubric vs untrusted candidate + canary).
- A **cross-vendor cojudge** live round-trip (a second, different-vendor judge — never same-vendor fallback).
- A promotion-queue drain (clear stale candidates) and a **baseline scorecard** — the bar all future
  "improvement" must beat — which is then **sealed** (an unsealed baseline can be silently rewritten).
- **Invariant:** still zero landed.

Exit: three live role probes prove real providers + resolved snapshots; reward/governance validated;
injection canary passes; cojudge round-trip passes; baseline scorecard validates and is sealed.

## Phase B — First real landings

Phase B is split into two tracks that must not be collapsed.

### B-prompt — close the loop on *prompt* artifacts

*The first end-to-end Sense → Propose → Evaluate → Gate → Act loop. Land only allowlisted prompt
artifacts — never code, never the runtime, never the keel.*

- This is the **first phase where a verified landing is the goal** — the invariant flips. A landing is
  allowed only if it is rollback-protected, provenance-complete, scorecard-non-regressing, and approved
  by the (sealed) reward/landing gate.
- Closeout is **calendar-bound**: a provisional landing must clear its rollback window (e.g. 7 days) and
  accumulate independent rollups before B-prompt can close. You cannot close it instantly.

### B-code — the code-patch subsystem

*A separate artifact type and machinery for repairing harness **code** — not a wire-up of the prompt path.*

- Build the patch packet format, its evaluator, a smoke gate, an applier, a rollback runner, a ledger,
  and rollback-window logic — **then** prove **one** low-risk code repair. Budget it as a multi-week
  subsystem, not a sprint.

## Phase C+ — Generalization

*Generalize the loop across layers (skills, prompts, routing, retrieval, doctrine) — as a program, not a
sprint.* Keep risky layers (e.g. routing) shadow-only by default; never let the loop activate runtime
changes by itself; require rollback-cleared landings across multiple layers before claiming a new rung.

Later rungs (broader autonomy/scope) stay **frozen** until earlier ones produce honest, rollback-cleared
evidence — including a drafting freeze on far-future phase specs so the program can't get ahead of its evidence.

---

**The through-line:** small and reversible, the keel can't be cheated, the human holds the keys. Every
phase obeys the same three rules; only what's *allowed to change* expands.
