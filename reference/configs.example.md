# Example configs (placeholders)

**These are illustrative placeholders, not a live configuration.** The value of Yassa is in the *rules*
(cross-vendor isolation, fail-closed caps, the model-free reward floor, the no-single-draw landing rule),
not in any particular provider, model, or number. Never commit real credentials; never commit real config
(see [`../SECURITY.md`](../SECURITY.md) and the repo `.gitignore`).

## `model_pins.yaml` — per-role seating

Rules: **cross-vendor pairwise-distinct** (proposer, primary judge, and cojudge must not all be one
vendor — so no single vendor can bias the whole loop), and **non-floating** (dated snapshots, never
`latest`-style aliases the provider can move under you).

```yaml
# PLACEHOLDER — choose your own providers/models; keep the cross-vendor + non-floating rules.
proposer:
  provider: <vendor_a>
  model: <vendor_a_model@YYYY-MM-DD>     # dated snapshot, not a floating alias
  snapshot_semantics: dated_provider_snapshot
primary_judge:
  provider: <vendor_b>                   # different vendor from proposer
  model: <vendor_b_model@YYYY-MM-DD>
cojudge:
  provider: <vendor_c>                   # different vendor from proposer AND judge
  model: <vendor_c_model@YYYY-MM-DD>
enforce:
  pairwise_distinct_providers: true
  forbid_floating_aliases: true
```

## `llm_caps.yaml` — per-role caps (fail closed)

Caps are usually the **binding constraint** on a live loop. They must **fail closed** (no auto-throttle):
on breach, the loop backs off or finalizes partial, it does not route around the cap.

```yaml
# PLACEHOLDER numbers. The cojudge tier is typically the bottleneck — design eval volume around it.
proposer:      { per_hour: 20, per_day: 100, burst_per_min: 3, input_tokens_per_day: 500000, output_tokens_per_day: 100000 }
primary_judge: { per_hour: 20, per_day: 100, burst_per_min: 3, input_tokens_per_day: 500000, output_tokens_per_day: 100000 }
cojudge:       { per_hour: 10, per_day: 50,  burst_per_min: 2, output_tokens_per_day: 50000 }   # bottleneck
on_breach: fail_closed   # never auto-throttle
```

## `authority.json` — machine-readable authority manifest

Defaults to "nothing open." The operator opens exactly one rung at a time. The loop principal cannot
write this file.

```json
{
  "schema": "Authority/v1",
  "current_allowed_phase": "phase0",
  "autonomous_landings_allowed": false,
  "phase0_allowed": true,
  "phaseA_allowed": false,
  "phaseB_prompt_allowed": false,
  "phaseB_code_allowed": false,
  "phaseC_allowed": false,
  "requires_operator_open_for": ["phaseA", "phaseB_prompt", "phaseB_code", "phaseC"],
  "source_receipts": [],
  "operator_approval_ref": ""
}
```

Consistency rule: a phase must not be both `*_allowed: true` **and** still listed in
`requires_operator_open_for` — opening a phase removes it from that list in the same edit.

## `reward_weights.yaml` — reward composition

Rules (the governance validator enforces these): deterministic/model-free **≥ 0.60**, cojudge **≤ ~0.20**,
pattern-match **≤ ~0.05**, judge↔cojudge disagreement over threshold ⇒ auto-reject, and **no single-draw
landing** (effect size + CI + repeat-k + FDR required).

```yaml
# PLACEHOLDER weights summing to 1.0 with model-free >= 0.60.
weights:
  deterministic_outcome:  0.40   # } model-free
  tool_success_ratio:     0.10   # }
  calibration_score:      0.10   # }
  length_penalty:         0.05   # }  model-free subtotal = 0.65  (>= 0.60 OK)
  primary_judge_score:    0.20   #    model-judge
  cojudge_score:          0.10   #    <= 0.20 OK
  pattern_match_score:    0.05   #    <= 0.05 OK
landing_rule:
  require_effect_size: true
  require_confidence_interval: true
  repeat_k_min: 3
  require_fdr: true
  reject_on_disagreement_above: 0.25
  single_draw_landing: forbidden
```
