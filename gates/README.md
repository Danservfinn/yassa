# Gates

A **gate** is a discrete unit of work with machine-checkable exit criteria, an authority label, and a
receipt. Yassa executes a phase as a sequence of gates under the two-session model: the implementer
builds, the verifier independently reproduces the evidence and reviews the diff, the operator runs
privileged steps, the verifier post-checks.

These specs are **sanitized** — they describe the *shape* of each gate (purpose, authority, exit
criteria), not a particular deployment's paths, hashes, or providers.

## Authority labels

Every gate/step carries one:

- **`[verifier-cleared]`** — code/build/aggregation the verifier can clear by reproducing the evidence.
- **`[operator-sudo]`** — privileged execution; the human only (seals, credentials, run-enable token, declarations).
- **`[operator-labels]`** — ground-truth / eval-anchor data; human-authored only (never model-authored).

## How to read a gate spec

Each gate spec gives:

1. **Purpose** — what it proves.
2. **Authority** — the labels above, per step.
3. **Preconditions** — what must already be true (usually: prior gate closed green).
4. **Exit criteria** — verifiable assertions (use "returns / equals / denies / fails-closed", not "looks good").
5. **Invariant** — what must not move during the gate.

## The gates in this framework

| Gate | Phase | Purpose |
|---|---|---|
| [`phase-0.md`](phase-0.md) | 0 | Containment & substrate — seal the perimeter, stand up the keel's home, land nothing. |
| [`phase-a.md`](phase-a.md) | A | Evaluator revival — make measurement trustworthy, land nothing. |
| [`phase-b.md`](phase-b.md) | B | First real landings — prompt artifacts (B-prompt), then the code-patch subsystem (B-code). |

Phase C+ (generalization) is described in [`../ROADMAP.md`](../ROADMAP.md); its gates follow the same model.

## Closeout

Each phase ends with a **closeout gate**: a receipt with a table covering every gate (status + receipt
link + key readback), a final perimeter re-verification (seals intact, import-closure clean, invariant
at its required value), and an **operator declaration** in the authority manifest. A phase is closed only
when every gate's exit criteria passed *with receipts*.
