# Phase A — Evaluator revival (the keel)

**Purpose:** make "is this better?" trustworthy — revive and seal the evaluator keel so later phases can
trust it for accept/reject decisions. **Land nothing.**

**Invariant:** the landed-changes counter stays at its baseline (`0`) — every gate re-checks it.

**Precondition:** Phase 0 closed green; the operator has opened Phase A in the authority manifest.

## Gates (sanitized)

### A0 — Start gate + baseline freeze `[verifier-cleared]`
Prove Phase 0 is complete (closeout receipt hash) and freeze the Phase A starting point (substrate HEAD,
golden-set hash, authority state, invariant baseline).

### A1 — Permanent sealed adapters + pins + caps `[operator-sudo]` (reseal) + `[verifier-cleared]`
Build the proposer / primary-judge / cojudge adapters behind the role-routed transport, with sealed model
pins and caps.
- **First** re-validate the Phase-0 transport guard (a temporary bridge must not collapse the three roles
  into one model). Then install the permanent adapters via the **reseal window**.
- **Exit:** three **live** role probes return their real provider + resolved (dated, non-floating) snapshot;
  pins are cross-vendor pairwise-distinct; judge/cojudge cannot use a same-vendor fallback.

### A-EVAL — Keel power posture `[operator-labels]`
Validate the held-out set's statistical power and have the operator choose a posture (accept the current
size's minimum-detectable-effect, or expand with more operator labels). Bound later claims to detectable effects.

### A2 — Reward / governance / judge hardening `[operator-sudo]` (reseal) + `[verifier-cleared]`
Re-seal the reward composition + landing governance (model-free floor, bounded model-judge/pattern weights,
disagreement auto-reject, no single-draw landing), and harden judge inputs (trusted-rubric vs
untrusted-candidate envelope + injection canary).
- **Exit:** the governance validator enforces the bounds; the injection canary is caught + quarantined
  (0 bypass); the transport rejects a candidate-as-system-instruction smuggling attempt.

### A3 — Cross-vendor cojudge round-trip `[operator-sudo]` (run-enable) + `[verifier-cleared]`
Prove one **live** round-trip through a second, different-vendor judge. The operator mints the run-enable
token only for this round-trip, then removes it.
- **Exit:** a real cojudge call returns from the expected vendor/model; the candidate body is stored as a
  hash only; the invariant held across the live window; the token is removed afterward.

### A4 — Promotion-queue drain `[verifier-cleared]`
Adjudicate any stale candidates to a disposition (retired / deferred / operator-review) — **promote
nothing**. Queue ends clean.

### A5 — Baseline scorecard `[verifier-cleared]` + `[operator-sudo]` (seal)
Aggregate the established results into a baseline scorecard — the bar future improvement must beat — then
the operator **seals** it (an unsealed baseline can be silently rewritten).
- **Exit:** the scorecard validates; required axes are PASS or honestly blocked-with-reason (never
  "unknown"); no case bodies in it; then sealed.

### Closeout `[verifier-cleared]` + `[operator]`
Receipt table for A0–A5; perimeter re-verified (seals intact, import-closure clean, run-enable absent,
invariant `0`); operator declares the phase complete in the authority manifest (B/C+ stay closed).

## Exit criteria (phase)

- A0–A5 receipts exist and passed.
- Three role probes prove real providers + resolved snapshots; cross-vendor isolation holds.
- Reward governance enforces the model-free floor + the no-single-draw landing rule; injection canary passes.
- Cross-vendor cojudge live round-trip passes.
- Promotion queue clean; nothing promoted.
- Baseline scorecard validates and is sealed.
- **No landed-changes counter movement** — the whole phase fixed *measurement*, not the system.
