---
license: other
license_name: all-rights-reserved
pretty_name: ServeTruth Bench results (aggregate, probes sealed)
task_categories:
  - other
tags:
  - llm-serving
  - model-substitution
  - model-equality-testing
  - fingerprinting
  - audit
size_categories:
  - n<1K
---

# ServeTruth Bench — aggregate results (probe suite sealed)

Aggregate results for **ServeTruth**, a behavioral auditor that checks whether a hosted
LLM endpoint serves the model it claims. It covers identity substitution (E1), a
serving-degradation suspect flag (E2), routing dilution ε (E3), silent drift (E4), and
declared-cap mismatch (E5).

This dataset contains **aggregate numbers only**. It contains **no** probe text, answer
sets, transcripts, or reference fingerprints. The probe suite is sealed and pinned by its
hash: `suite-0.1.0`, sha256 `a07950ddfd836450b13076407daf68cf166abbc71196a1a971a7c2f2adee85e8`.
The sealed Gate-2 holdout is pinned by
`MANIFEST.sha256 = e1e7a963429376711dab8c93dd4b615095737ae5267f9dafcd34eac034bd2b35`.

> **Scope.** These results come from self-hosted open-weight Qwen 2.5 7B / coder-7B / 14B
> (plus one q4_K_M/q8_0 pair) served through Ollama on a single 16 GB laptop, at $0 spend.
> **Closed / frontier bounds: `UNMEASURED`.** N is small (Gate-2 E1 recall 3/3; E4 and
> E5 1/1). These numbers are not a frontier-scale accuracy claim.

## Contents

| file | what it is |
|---|---|
| `servetruth-results.json` | Gate 1 (development bench, not held out) and Gate 2 (sealed live holdout, scored once) aggregates, with budgets, per-class counts, and the E3 ε grid |

## Headline (see the JSON for every field)

- **Gate 2 (sealed holdout, $0 self-hosted scope): PASS.**
  - E1: recall 3/3, honest FPR 0/4. One scoring label behind this count was corrected
    before the seal; see `RESULTS.md` in the GitHub repository.
  - E3: ε = 0 not flagged; ε ≥ 0.1 all flagged.
  - E4: 1/1 drift detected, honest endpoint `STABLE`.
  - E5: 1/1 mismatch detected, honest control `CAP-OK`.
  - 0 silent drops; bit-for-bit deterministic.
  - **E2 not independently established**: the precision plant was caught by E1.
- **Gate 1 (development bench, after two pre-registered calibration rounds):**
  - E1: FPR 0/300, recall 300/300.
  - E2: FPR 1/40.
  - E3: false `DILUTED` at ε = 0 is 0.00; floor ε = 0.1.

## Not claimed

ServeTruth does not claim:

- quantization detection as an independent capability;
- abliteration or fine-tune detection;
- spoof resistance;
- any bound for closed or frontier models;
- anything about operator intent.

`not-judgeable` is not a clean result.

## Links and license

- **Code / docs:** <https://github.com/NagaYu/servetruth>
- **Demo:** <https://huggingface.co/spaces/NagaYu/servetruth-demo>
- **License:** All Rights Reserved. The files are visible for evaluation only.
  ServeTruth is available for license or transfer.
- **Contact:** <https://nagayu-portfolio.nagayu.workers.dev/en>
