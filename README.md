# Yassa

**A safety framework for governed recursive self-improvement (RSI) of LLM agents.**

Yassa lets an agent fleet propose, evaluate, and eventually land improvements to *itself* —
without being able to cheat its own measurement or escalate its own privileges. It is named for
the *Yassa*, the immutable legal code that bound even the Khan: the design thesis in one word is a
**sealed evaluator keel + machine-readable authority manifest + a never-move invariant** that the
self-improving loop **must obey and cannot override**. Only a human operator holds the keys.

> Yassa is a **methodology + reference framework**, not a turnkey product. It encodes the *judgment*
> and *process* for building a trustworthy self-improvement loop on top of your own agent runtime
> (it was developed against a [Hermes](https://github.com)-style agent fleet, but the doctrine is
> runtime-agnostic). You supply the world; Yassa supplies the guardrails.

## Why this exists

Most "self-improving agent" demos skip the hard part: **if an agent is going to change itself, you
need a fair, cheat-proof way to tell whether each change actually made it better.** Otherwise the
agent "improves" itself into something worse and nobody notices — or it quietly edits its own
scoreboard. Yassa makes the measurement trustworthy *first*, and only then lets improvement happen,
in small reversible steps, behind gates a human opens one at a time.

The core realization: a self-improvement engine usually already exists in two halves that were never
safely connected —

- a **Sense → Propose** half (observe behaviour, propose changes), and
- an **Evaluate → Gate → Act** half (score candidates, decide, apply).

Wiring them together naively is how you get an agent that grades its own homework. Yassa connects
them *only behind a keel the loop cannot tamper with.*

## Workflow diagrams

The diagrams below show the system at three levels: the runtime loop, the phase ladder, and the
human-gated operating workflow. For a single high-resolution overview, use the full one-page flowchart.

### Full one-page flowchart

![Yassa full flowchart](docs/assets/yassa-flowchart-highres.png)

### 1. Governed RSI loop

![Yassa governed RSI workflow](docs/assets/yassa-workflow-overview.svg)

The unprivileged agent runtime may observe and propose, but every candidate crosses the sealed evaluator
keel before it can become an allowed action. The keel owns the model routing, caps, reward composition,
judge envelope, authority manifest, and receipt discipline.

### 2. Phase ladder

![Yassa phase ladder](docs/assets/yassa-phase-ladder.svg)

Yassa opens capability one rung at a time. Phase 0 and Phase A make measurement trustworthy while landing
nothing. Phase B-prompt is the first narrow landing phase; B-code and C+ remain locked until earlier gates
close green.

### 3. Gated two-session execution

![Yassa gated two-session workflow](docs/assets/yassa-gated-execution.svg)

A builder drafts, an independent verifier reproduces the evidence and reviews the diff, and the human
operator performs privileged reseal/credential/label actions. The verifier then performs post-window
TOCTOU checks before the next gate can proceed.

## The four load-bearing ideas

1. **A sealed evaluator keel.** The thing that measures "is this better?" is made trustworthy and
   then **locked** (OS-level immutability, owned by a principal the loop is not). The agent can read
   it but never rewrite it. See [`ARCHITECTURE.md`](ARCHITECTURE.md).
2. **A never-move invariant.** Name the one measurable thing that must not change during a phase
   (e.g. a "landed changes" counter) and its baseline. Re-check it every step. If it moves when it
   shouldn't, that's an *incident*, not progress. See [`DOCTRINE.md`](DOCTRINE.md).
3. **Gated, two-session execution.** One session/agent *builds*; a **separate** verifier
   independently *reproduces the evidence* and reviews the diff for smuggled logic; a **human
   operator** runs every privileged step. Nobody is author + checker of the same gate. See
   [`skill/gated-implementation-verifier/SKILL.md`](skill/gated-implementation-verifier/SKILL.md).
4. **A machine-readable authority manifest.** Which phase is open, what's forbidden, and whether
   autonomous landings are allowed live in a signed/sealed manifest the operator opens one rung at a
   time. See [`reference/`](reference/).

## What's in this repo

| Path | What it is |
|---|---|
| [`DOCTRINE.md`](DOCTRINE.md) | The gated two-session model, the invariant, the seal mechanism, the verification protocol. The heart. |
| [`ROADMAP.md`](ROADMAP.md) | The phased rollout (Phase 0 → A → B → C) and the philosophy of why it's phased. |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | The two-halves architecture, the eval keel, containment, fail-closed transport, the held-out golden set contract. |
| [`gates/`](gates/) | Sanitized gate specifications — each gate's purpose, exit criteria, authority labels. |
| [`skill/gated-implementation-verifier/`](skill/gated-implementation-verifier/) | The reusable verifier skill (drop into a Claude Code / agent skill dir). |
| [`reference/`](reference/) | Recommended directory layout + **placeholder** config examples (seating, caps, authority, reward weights). |
| [`examples/`](examples/) | A sanitized gate receipt (hashes/aggregates only) showing the evidence contract. |
| [`SECURITY.md`](SECURITY.md) | The threat model and the **never-publish / never-commit** list. Read before adopting. |

## Quickstart (adopting Yassa)

1. Read [`DOCTRINE.md`](DOCTRINE.md) and [`SECURITY.md`](SECURITY.md) end to end.
2. Stand up the substrate (**Phase 0**): a versioned metaharness directory, OS-level seals owned by a
   non-loop principal, a fail-closed transport, an **out-of-tree** held-out golden set, and an
   authority manifest defaulting to "nothing open." See [`gates/phase-0.md`](gates/phase-0.md).
3. Revive/validate the evaluator (**Phase A**) — role-routed transport, reward/judge governance, a
   cross-vendor cojudge, a baseline scorecard — **landing nothing**. See [`gates/phase-a.md`](gates/phase-a.md).
4. Only then open **Phase B** (first real landing, prompt artifacts only) under the gated model.
5. Run every gate as: *builder drafts → independent verifier reproduces + reviews the diff → operator
   runs privileged steps → verifier post-checks the invariant and the seals.*

## What Yassa deliberately does **not** do

- It does not ship your evaluator's **held-out test set** — that's yours, kept secret, never committed
  (publishing it destroys its value). This repo ships only the *contract* for one.
- It does not unlock autonomy. Every phase is operator-gated; later rungs stay locked until earlier
  ones close green with real evidence.
- It does not assume a self-improving agent can be trusted with `sudo`, its own scoreboard, or its own
  authority manifest. Those are the operator's, always.

## Status

Reference framework, v0.1 — distilled from a **live deployment now in Phase B-prompt** (the first
landing phase). Proof-of-life, straight:

- **Phase 0 + Phase A closed green:** the evaluator keel revived, sealed, and live-verified, with the
  never-move invariant held end to end — measurement made trustworthy *before* any landing.
- **Phase B-prompt is live, and it earned the doctrine its keep.** On the first live cycle the loop
  produced a landing candidate — but the system detected the promoted artifact was **mislabeled** (a
  provenance defect) and, instead of counting it, **rolled it back and refused to move the invariant.**
  It then fixed the root cause, ran a keel-integrity drill (four repairs), and **re-landed cleanly**: a
  properly-labeled candidate judged *eligible* and beating the prior baseline, with an independent
  cross-vendor judge and cojudge in agreement, applied only under the operator's explicit authorization.
  That clean landing now sits in its 7-day rollback window.
- **The invariant is still `0`** — a provisional landing does not count until its window clears. The
  first *counted* self-modification is one human-gated clearance away.

The headline isn't the landing; it's that the system **destroyed a fake win first, on its own honesty
rules, before booking a real one.** Later phases (B-code, C+) are specified but gated, exactly as the
doctrine requires. See [`BUILDLOG.md`](BUILDLOG.md) for the dated arc.

## License

MIT — see [`LICENSE`](LICENSE).
