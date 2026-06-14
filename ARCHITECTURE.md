# Yassa architecture

Runtime-agnostic, but concrete. Yassa assumes you have (or can build) two halves of a self-improvement
engine and wires them together behind a keel the loop cannot tamper with.

## The two halves

```
  ┌─────────────────────────┐         ┌──────────────────────────────────┐
  │  Sense → Propose         │         │  Evaluate → Gate → Act           │
  │  (your agent runtime)    │  cand.  │  (the "metaharness")             │
  │  observe behaviour,      │ ───────►│  score → govern → (maybe) land   │
  │  propose changes         │         │  behind the sealed keel          │
  └─────────────────────────┘         └──────────────────────────────────┘
            unprivileged loop                 sealed surfaces (root-owned, immutable)
```

- **Sense → Propose** is your existing agent stack (observers, proposers, skill-optimizers, a "dreamer").
- **Evaluate → Gate → Act** is the **metaharness**: a versioned directory whose critical files are sealed.

Naively connecting these gives an agent that grades its own homework. Yassa inserts the keel between them.

## The eval keel (what gets sealed)

The "keel" is the set of surfaces that decide and enforce *is this better, and is it allowed*:

- **Role-routed transport** — one entry point (`call_llm(..., role=...)`) that routes proposer / primary-judge
  / cojudge to their pinned providers. No direct provider adapters in loop code, no `subprocess` shelling to
  your runtime. Instructions go on the system channel; candidate text is user-channel data only.
- **Model pins** — which provider+model serves each role. **Cross-vendor and pairwise-distinct** (proposer,
  judge, and cojudge must not all be one vendor), **non-floating** (dated snapshots, no `latest` aliases).
- **Caps** — per-role rate/token caps that **fail closed** (no auto-throttle; an unpaced loop must back off
  or die, not route around the cap). Caps are usually the binding constraint on a live loop — design for them.
- **Reward composition + landing governance** — see below.
- **Judge inputs** — the injection-hardened envelope (trusted rubric vs untrusted candidate + nonce + canary).
- **Containment policy** — the authoritative deny-set of sealed surfaces, driving the negative probes.
- **Authority manifest** — which phase is open + what's forbidden (machine-readable, sealed).
- **Baseline scorecard** — the frozen bar future improvement must beat (sealed after it validates).

All of these are owned by a non-loop principal and OS-immutable. The loop reads them; only the operator,
in a reseal window, changes them. See [`DOCTRINE.md`](DOCTRINE.md) §3.

## Reward composition + landing rule

The reward must be **mostly model-free** so a clever model can't talk its way to a high score:

- deterministic / model-free weight **≥ 0.60**
- model-judge weight bounded; **cojudge weight ≤ ~0.20**; **pattern-match ≤ ~0.05**
- primary-judge ↔ cojudge **disagreement above a threshold ⇒ auto-reject / quarantine**
- a real counterfactual / incident-bank signal (not a stub)
- **no single-draw landing**: a landing needs an effect size **+** confidence interval **+** repeat-k **+**
  multiple-comparison control (FDR)
- pins non-floating and tied to the live readback; **fail closed** if a forbidden route (e.g. a same-vendor
  judge fallback) is present

A reference weight set lives in [`reference/configs.example.md`](reference/configs.example.md). The point
is the **bounds and the landing rule**, not the exact numbers.

## The held-out golden set (contract only — never shipped)

The measuring stick is a small, **operator-labeled, out-of-tree, encrypted** evaluation set. Its contract:

- **Tiers with attempt budgets**: e.g. a *dev/replay* tier (rich feedback, used during development), a
  *hidden/selection* tier (coarse aggregate feedback only), and a *final/lockbox* tier (sparse, closeout
  only, per-lineage attempt caps). This prevents iterating against the final bar.
- **Never-train / no training-overlap**; integrity-checksummed; control anchors (a known-good case that must
  pass, a known-bad case that must fail).
- **Scorer-only data discipline**: case bodies and labels are sent to **no** external model — only the
  candidate's output is judged (hashed references otherwise). So scoring measures **intrinsic relative
  quality**, not match-to-gold, and the keel stays private.
- **Bound posture honesty**: a small set has a minimum detectable effect. Every claim it produces should
  carry its limit (e.g. "no regression *reliably* ruled out at n=N"). Expand the set (more operator labels)
  if you need to detect smaller effects.

**This repo ships the contract, not the set.** Publishing the set would let the loop overfit it.

## Containment, concretely

- Sealed files: `root:<group>` ownership + `chflags uchg` (macOS) / `chattr +i` (Linux); append-only audit
  logs via `uappnd` / `chattr +a`.
- The loop principal (the agent's UID) is **not** in a position to write/unlink/unlock them — proven by
  negative probes, not assumed.
- A **static import-closure check** asserts every module a sealed entrypoint imports is itself sealed (so you
  can't smuggle behaviour into an unsealed import). Parse statically — importing would run loop code.
- Forbidden-pattern scans run on **active code only** (exclude comments/docstrings/drafts/receipts) so a
  comment documenting *absence* of a forbidden seam doesn't trip the check.

## Receipts & ledger

Append-only receipts (one per gate) + a coordination/handoff doc are the audit trail. They record hashes,
aggregates, provider/model/snapshot/call-id/token counts, and verdicts — **never** raw candidate or case
bodies, never secrets. See [`examples/receipt.example.md`](examples/receipt.example.md).
