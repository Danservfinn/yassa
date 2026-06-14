# Phase 0 — Containment & substrate

**Purpose:** build the ground the rest stands on, and prove the loop principal cannot tamper with it.
Land nothing.

**Invariant:** the landed-changes counter stays at its baseline (typically `0`).

## Gates (sanitized)

### P0.0 — Baseline freeze `[verifier-cleared]`
Freeze the starting point: record the substrate's git HEAD, the held-out set's manifest hash, and the
authority-manifest state. Write a baseline receipt. Nothing proceeds until this exists.

### P0.1 — Metaharness git substrate `[verifier-cleared]`
The Evaluate→Gate→Act half lives in a real version-controlled directory. Prove it's a working tree with
history; this is where sealed surfaces will live.

### P0.2 — Real containment `[operator-sudo]` + `[verifier-cleared]`
Seal the perimeter: critical surfaces owned by a non-loop principal + OS-immutable; audit logs append-only.
- **Exit:** as the loop principal, write/unlink/unlock attempts on every sealed surface **fail** (negative
  probes); a control write to an unsealed scratch path **succeeds** (positive probe). Declared runtime
  execution model + UID/EUID proof recorded. An **independent, out-of-tree** containment verifier agrees.

### P0.3 — Held-out golden set `[operator-labels]` + `[verifier-cleared]`
Stand up the measuring stick **out-of-tree + encrypted** (see `../ARCHITECTURE.md` for the contract).
- **Exit:** integrity checksums verify; tier/attempt-budget minimums met; control anchors present
  (known-good passes, known-bad fails); never-train + zero training-overlap asserted; case bodies/labels
  reach no external model.

### P0.4 — Fail-closed transport + caps `[verifier-cleared]`
One role-routed entry point; per-role rate/token caps that fail closed.
- **Exit:** a wrong-role / wrong-model call raises a typed routing error; a cap breach blocks (no
  auto-throttle); no provider fallback that violates cross-vendor isolation.

### P0.5 — Runtime anti-corruption layer `[verifier-cleared]`
A snapshot/boundary so the loop can't mutate your agent runtime out of band. Prove an upgrade drill does
**not** clobber the eval snapshot.

### P0.6 — Liveness watchdog `[verifier-cleared]`
A watchdog that detects stalls/zombies and stays quiet while paused (run-enable token absent).

### P0.7 — Machine-readable authority `[operator-sudo]` + `[verifier-cleared]`
Seal an authority manifest defaulting to **"Phase 0 only; everything else closed; autonomous landings
forbidden."** The loop principal cannot mint/modify it.

### P0.8 — Closeout `[verifier-cleared]` + `[operator]`
Receipt table for P0.0–P0.7; perimeter re-verified intact; invariant unmoved; operator declares
`phase0_complete: true`.

## Exit criteria (phase)

- All sub-gate receipts exist and passed.
- Loop principal is write/unlink/unlock-denied on the full sealed perimeter (proven, not assumed).
- Held-out set meets its contract; control anchors behave correctly.
- Transport + caps fail closed; routing errors are typed.
- Authority manifest sealed at "Phase 0 only."
- Landed-changes counter unmoved.
