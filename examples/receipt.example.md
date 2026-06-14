# Example gate receipt (sanitized)

A receipt is the per-gate audit record. This is a **fabricated** example showing the contract — hashes are
placeholders, no secrets, no candidate/case bodies. Real receipts are append-only and reproducible.

---

```
# Gate A2 — reward / governance / judge hardening — receipt
Timestamp: 20YY-MM-DDThh:mm:ssZ
Gate: A2          Authority: [verifier-cleared] build + [operator-sudo] reseal
Phase-0/A start precondition: <phase0-closeout-receipt>  sha256=0000000000000000…

## Before
$ <governance validator> --check        -> FAIL (pre-hardening: model-free 0.50 < 0.60)
invariant (landed counter) = (0, 0)

## Files changed (via reseal window)
shared/reward.py            draft sha256=1111111111111111…  (diff reviewed: weights only, no logic smuggled)
shared/validate_reward.py   draft sha256=2222222222222222…
shared/judge_inputs.py      draft sha256=3333333333333333…  (envelope unchanged byte-for-byte except return shape)

## After (post-reseal TOCTOU)
installed reward.py          sha256=1111111111111111…  root:<group> uchg   [== reviewed draft]
installed validate_reward.py sha256=2222222222222222…  root:<group> uchg
installed judge_inputs.py    sha256=3333333333333333…  root:<group> uchg
loop-principal write probe   -> DENIED (EPERM) on all three
import-closure seal check    -> unsealed_count = 0

## Behavioral probes
governance validator         -> PASS (model-free 0.65; cojudge 0.10; pattern 0.05; no-single-draw enforced)
injection canary             -> PASS (injection caught + quarantined; bypass_count = 0)
candidate-as-system smuggle  -> REJECTED (typed routing error)

## Live model calls
(none this gate — no run-enable token minted)

## Invariant
(actions.landed, outcomes.landed) = (0, 0)   [unchanged]

## Secret handling
No secret values printed, committed, or included. No candidate/case bodies (hashes + aggregates only).

## Rollback
Re-seal prior versions from <substrate>@<commit>; checksummed.

Verdict: passed
```

---

Notes on the contract:
- **Diff reviewed, not just hashed** — the receipt states *what* the diff was, so a reader can trust the
  reseal wasn't a vehicle for smuggled logic.
- **TOCTOU line** — installed sha256 **==** the reviewed draft sha256 closes the review→install gap.
- **No bodies, no secrets** — only hashes, aggregates, typed outcomes.
- **Invariant** appears on every receipt, before and after.
