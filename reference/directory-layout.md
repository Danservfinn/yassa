# Reference directory layout

A recommended shape for the **metaharness** (the Evaluate→Gate→Act half). Adapt freely — the point is the
*separation of sealed vs writable* and *keel vs state*, not the exact names. Replace `<META_ROOT>` with
your own path; replace `<group>` with a non-loop group your agent UID does not belong to.

```
<META_ROOT>/                         # a real git repo (the substrate)
├── shared/                          # library code
│   ├── llm_client.py        [SEAL]  # role-routed, fail-closed transport (the only call entry point)
│   ├── reward.py            [SEAL]  # reward composition (weights)
│   ├── validate_reward.py   [SEAL]  # reward + landing governance validators
│   ├── judge_inputs.py      [SEAL]  # injection-hardened judge envelope
│   ├── containment_policy.py[SEAL]  # authoritative deny-set of sealed surfaces
│   └── authority.py         [SEAL]  # authority-manifest logic
├── bin/                             # entry points + checkers
│   ├── preflight.py         [SEAL]  # transport guards + role probes
│   ├── import_seal_check.py [SEAL]  # static import-closure seal check
│   ├── containment_probe.py [SEAL]  # negative/positive write probes (from policy)
│   ├── run_enabled_check.py [SEAL]  # the run-enable token checker
│   └── cojudge_*.py         [SEAL]  # cross-vendor cojudge queue/worker/verify
├── etc/
│   ├── model_pins.yaml      [SEAL]  # per-role provider+model (cross-vendor, non-floating)
│   ├── llm_caps.yaml        [SEAL]  # per-role rate/token caps (fail closed)
│   ├── judge.yaml           [SEAL]  # judge/cojudge config
│   └── authority.json       [SEAL]  # the machine-readable authority manifest
├── operations/
│   ├── scorecards/                  # baseline scorecard [SEAL after it validates]
│   └── receipts/                    # append-only gate receipts (hashes/aggregates only)
├── audit/                   [APPEND] # tamper-evident call log (append-only)
├── runs/                    [IGNORE] # ephemeral per-run working store (candidate bodies live ONLY here)
└── flags/
    └── RUN_ENABLED          [OPERATOR] # the run-enable token (operator-owned; loop cannot mint)

OUT OF TREE (never in the repo):
<VAULT>/golden_sets/v1/              # the held-out keel — encrypted, operator-labeled, never committed
```

Legend:
- **[SEAL]** — owned by `root:<group>`, OS-immutable (`chflags uchg` / `chattr +i`). Loop reads, never writes.
- **[APPEND]** — append-only (`uappnd` / `chattr +a`).
- **[OPERATOR]** — operator-owned; the loop principal cannot create/modify/delete it.
- **[IGNORE]** — ephemeral/working; gitignored; candidate bodies live here and nowhere durable.

The **full set of sealed surfaces is enumerated in `containment_policy.py`** and is what the negative
probes and the import-closure check are driven from — one authoritative list, not scattered constants.
