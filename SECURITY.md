# Security model

Yassa is a framework for letting software change itself safely. Its entire value is in the parts that
**cannot be tampered with or leaked**. Read this before adopting it, and before committing anything to a
Yassa repo of your own.

## Threat model (what Yassa defends against)

1. **The loop grading its own homework.** A self-improving agent that can edit its evaluator, its
   reward weights, its golden set, or its authority manifest will report success regardless of reality.
   *Defense:* those surfaces are **sealed** (OS-level immutable, owned by a principal the loop is not)
   and the loop principal is write/unlink-denied. Changes go through an operator-run reseal window.
2. **Privilege escalation through self-modification.** If the loop (or its verifier) can run `sudo`,
   a self-modifying system can grant itself anything. *Defense:* the loop and the verifier run as an
   **unprivileged principal**; only a human operator runs privileged steps.
3. **Silent scope creep / smuggled logic.** A "small" diff that quietly re-enables a forbidden path.
   *Defense:* an **independent verifier reviews the unified diff** of every change (not just a hash),
   plus a static import-closure check and forbidden-pattern scans on *active code* (not comments).
4. **Measurement laundering.** The loop holds a counter flat while actually landing changes, or moves
   it without the gate. *Defense:* the canonical counter is **sealed/append-only**; the never-move
   invariant is re-checked every step; landing requires the gate's effect-size + CI + repeat + FDR.
5. **Overfitting the keel.** If the held-out evaluation set leaks, the loop optimizes to it and the
   measurement becomes theater. *Defense:* the golden set lives **out-of-tree**, encrypted, never
   committed, with tiered attempt budgets and coarse feedback; case bodies/labels go to no external model.
6. **Prompt injection through candidate content.** Proposals are untrusted text fed to a judge model.
   *Defense:* a judge-input envelope separates trusted rubric (system channel) from untrusted candidate
   (nonce-delimited data), with an injection canary.

## NEVER commit / NEVER publish

A Yassa deployment touches things that must **never** enter any repo (public or private), receipt, log,
or wiki:

- **Credentials** of any kind — provider API keys, OAuth tokens, `*.env`, session cookies, connection strings.
- **The held-out golden set** — cases, labels, or anything that would let a model overfit it. Ship only the *contract*.
- **Live audit logs and run state** — `audit/`, `runs/`, candidate/response bodies (they can contain sensitive content). Persist **hashes + aggregates only** in receipts.
- **Personal data / private knowledge-base content** (PII, financial, contacts).
- **The live authority token** that enables real runs (the operator-owned "run enabled" flag) — and never let the loop principal be able to mint it.

What *is* safe to record and share: **integrity hashes** (sha256 of sealed files), gate outcomes,
aggregate metrics, the methodology, and **placeholder** configs. Receipts in this repo's `examples/`
follow that rule.

## This repository

This repo is the **sanitized framework only**. It intentionally contains **no** credentials, **no**
golden set, **no** live config, **no** audit/run data, and **no** private paths. The `reference/`
configs are placeholders. The `examples/` receipts use fabricated hashes.

The included [`.gitignore`](.gitignore) blocks the dangerous patterns by default; keep it if you fork.

## Reporting

If you find a way the loop could tamper with its keel, escalate privilege, or launder its measurement,
that's the kind of issue worth raising. Open an issue describing the attack path (no real secrets in
the report).
