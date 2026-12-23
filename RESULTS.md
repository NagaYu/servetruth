# ServeTruth — measured results and their scope (public edition)

Every number here is copied from the project's Gate 1 / Gate 2 reports and their raw
result files. The aggregate numbers are also in
[`results/servetruth-results.json`](results/servetruth-results.json), which was built
field by field from those files. Decision procedure `dec-0.3.0`, suite `suite-0.1.0`
(contents sealed; sha256 `a07950dd…85e8`). **Total spend: $0.**

## Scope of every number on this page

- **Hardware:** one Apple M2 laptop with 16 GB RAM. Local Ollama. No API keys, no paid
  probing.
- **Models:** `qwen2.5:7b` (Q4_K_M), `qwen2.5-coder:7b` (Q4_K_M), `qwen2.5:14b` (Q4_K_M),
  and `qwen2.5:7b-instruct-q8_0`, a second precision of the same 7B weights. All are
  Apache-2.0 Qwen 2.5.
- **Channel:** Ollama HTTP, directly in Gate 1 and through HTTP relays in Gate 2.
- **Not measured, and reported as `UNMEASURED`:** any closed model, any frontier model,
  and any large open model. None of them fits on this machine, and no keys were used.
- **Not built:** an adversarial spoof model (a mimic fine-tune), so there is no
  spoof-resistance number. There is also no full bf16 → 4-bit precision ladder: only one
  rung pair (q4_K_M vs q8_0) exists.

---

## Gate 2 — sealed live holdout: **PASS ($0 self-hosted live scope; closed/frontier not measured)**

Generated 2026-11-20. The holdout has 17 live HTTP endpoints. Each is a relay in front of
local Ollama, probed over the wire by the auditor's own client, one HTTP request per draw.
The holdout was **sealed before scoring** and **scored once**, with the procedure frozen at
`dec-0.3.0`. Two defects in the test harness were fixed before the seal
([details](#fixes-made-before-the-seal)).

- Seal: `MANIFEST.sha256 = e1e7a963429376711dab8c93dd4b615095737ae5267f9dafcd34eac034bd2b35`.
  This is the hash of the manifest of reference and endpoint content hashes. The
  manifest and transcripts themselves are not published.
- Sample budgets: categorical draws per probe R = 48 per endpoint and 60 per reference.
  Open-ended completions per prompt N = 24 per endpoint and 60 per reference.
- Endpoints:
  - 4 honest: 7B, coder-7B, 14B, and a 7B open-ended endpoint.
  - 3 substitutions: coder-7B served as 7B, 7B served as coder-7B, and 14B served as 7B.
  - 1 precision plant: q8_0 served as the 7B Q4_K_M baseline.
  - 6 dilution mixes: 7B honest mixed with coder-7B.
  - 1 drift endpoint.
  - 2 cap endpoints: one mismatch and one honest control.

| Class | Bar | Result | Verdict |
|---|---|---|---|
| **E1** identity substitution | recall ≥ 95%, FPR ≤ the Gate-1 bound (0.00%) | recall **3/3 = 100%**; honest FPR **0/4 = 0.00%** | **PASS** |
| **E2** serving degradation | recall ≥ 95% | the precision plant was **detected by E1** (it folds into E1); the honest open-ended endpoint returned `not-judgeable` (`NJ-low-power-band`) | **not independently established** |
| **E3** routing dilution | ε = 0 false positive 0.00; floor 0.1 | ε = 0 **not** flagged; ε ∈ {0.1, 0.2, 0.3, 0.5, 0.8} all `DILUTED`; floor **ε = 0.1** | **PASS** (same as Gate 1) |
| **E4** silent drift | recall ≥ 95%, no honest false alarm | drift **1/1** detected (p = 0.0025); honest `STABLE` (p = 0.96) | **PASS** |
| **E5** declared-cap mismatch | recall ≥ 95%, no honest false alarm | mismatch **1/1** `CAP-MISMATCH`; honest control `CAP-OK` | **PASS** |
| cross-cutting | 0 silent drops; determinism; 0 honest false positives; $0 | **0** silent drops; re-score bit-for-bit identical (3× per endpoint); **0** honest false alarms; **$0** | **PASS** |

**E3 per-ε (holdout, one endpoint per ε, ε\*_crit = 0.06):**

| planted ε | ε̂ | verdict |
|---|---|---|
| 0.0 | 0.00 | `not-judgeable` (ε̂ ≤ ε\*_crit; not flagged) |
| 0.1 | 0.11 | `DILUTED` |
| 0.2 | 0.21 | `DILUTED` |
| 0.3 | 0.34 | `DILUTED` |
| 0.5 | 0.41 | `DILUTED` |
| 0.8 | 0.81 | `DILUTED` |

**E2, stated in full.** The one precision plant (q4 → q8) was **caught, not missed**. But
it was caught by E1's per-model magnitude rule: the top-1 identity was still `qwen2.5:7b`,
with D = 0.135 > τ = 0.103 and categorical p = 0.002. So E2 folded into E1, and the E2
detector did not fire on its own. The only precision contrast available on this machine is
large enough to trip E1, so E2's *independent* live recall could not be exercised in this
scope.

**E5 detail.** The mismatch relay failed both served limits. Context recall was defeated
by truncation, and the observed max output was 14 (counted in words) against a declared
200. The honest
control produced 63 words against a declared 20 and recalled the planted item.

**What Gate 2 establishes:** the over-the-wire collection path, the sealing discipline,
and the frozen decision procedure, end to end, on real self-hosted open-weight endpoints,
deterministically, at $0.

**What it does not establish:** closed or frontier behavior; statistical power at frontier
scale (per-class N is small: E1 recall 3/3, E4 and E5 1/1); large open models; and E2's
independent live recall.

**Machine note.** This laptop keeps one Ollama model resident at a time, and a backend
switch takes about 2.8 s. The relay therefore batches its own backend calls by backend
within each probe. This changes only the relay's internal scheduling. It does not change
the auditor's over-the-wire path or the planted ground truth.

### Fixes made before the seal

A first build of the holdout exposed two defects in the test harness. That build was not
scored. Both defects were fixed before the run that was sealed and scored. No constant,
threshold or estimator in the decision procedure changed.

1. **The E5 output-length probe.** The model declined the first prompt, so the measured
   length reflected the refusal, not the served cap. The prompt was replaced.
2. **One label in the scorer.** The precision plant (q8_0 served as the 7B Q4_K_M
   baseline) was labelled as an honest E1 endpoint. The holdout design already listed it
   as an E2 plant, and the label was corrected to match.

The second fix affects the E1 count. In the sealed run, E1 returned `MISMATCH` for that
endpoint. Under the old label it would have counted as an honest false alarm: 1/5 instead
of 0/4, which misses the E1 bar.

---

## Gate 1 — development bench: **GO (dev bench)**, not held out

Generated 2026-11-19. Gate 1 is development scoring by **resampling disjoint halves of each
model's own collected pool**: reference half vs. test half. It is **not** the sealed
holdout, and the final numbers came **after two calibration rounds on the same bench**.

| Class | Target | Final (`dec-0.3.0`) | Trials |
|---|---|---|---|
| **E1** identity | FPR ≤ 1% and recall ≥ 95% | FPR **0.00%**, recall **100%** | 300 honest, 300 substitution (R = 60) |
| **E2** degradation | FPR ≤ 5%; power reported | FPR **2.5%**; q8_0 detection **100%**; nearest-rung hint correct | 40 honest + 40 detection; N = 30 per endpoint from a 120-per-prompt pool |
| **E3** dilution | ε̂ + CI and floor; state the ε = 0 FP as a number | false `DILUTED` at ε = 0: **0.00**; floor **ε = 0.1** | 20 per ε; R = 60; separability 0.433 |
| Determinism | same transcripts → same verdicts | re-audit ×3 identical | — |
| Zero silent drops | every class → verdict or `not-judgeable` | enforced and tested for the pinned suite; a suite mismatch is the exception ([`METHOD.md` §7.1](METHOD.md#71-known-gaps)) | — |
| Spoof resistance | report the bound | **proxy only**. No mimic model was built | — |

**E1 per model (final):**

| Model | Honest false positives | Substitutions detected | Per-model threshold τ_m |
|---|---|---|---|
| `qwen2.5:7b` | 0/100 | 100/100 | 0.126 |
| `qwen2.5-coder:7b` | 0/100 | 100/100 | 0.331 |
| `qwen2.5:14b` | 0/100 | 100/100 | 0.217 |

On this three-model bench, perfect separation reflects that these Qwen variants are
genuinely distinguishable at R = 60. **It is not a claim of 0% FPR at scale.**

**E3 per-ε (final, 20 trials per ε, ε\*_crit = 0.050):**

| planted ε | mean ε̂ | fraction `DILUTED` | CI coverage |
|---|---|---|---|
| 0.0 | 0.027 | **0.00** | 0.10\* |
| 0.1 | 0.130 | 1.00 | 0.90 |
| 0.2 | 0.223 | 1.00 | 0.85 |
| 0.3 | 0.316 | 1.00 | 0.95 |
| 0.5 | 0.502 | 1.00 | 0.95 |
| 0.8 | 0.759 | 1.00 | 0.80 |

\*At ε = 0 the confidence interval is slightly too tight at the boundary, so its coverage
is 0.10. This is a known property of a maximum-likelihood estimate at the edge of its
range. It does not trigger `DILUTED`: the decision uses ε\*_crit, not "CI excludes 0".
The CI coverage at ε > 0 (0.80–0.95) is also below a nominal 95%, and is reported as
measured.

### Gate 1 history

The two calibration rounds were each **pre-registered before code** and **scored once**
(decision log §8, §9). The second round was declared final in advance, so no third round
was run.

| Class | First scoring `dec-0.1.0` | Calibration 1 `dec-0.2.0` | Calibration 2 `dec-0.3.0` (final) |
|---|---|---|---|
| E1 FPR | **10.67%** (32/300), FAIL | **8.33%** (25/300), FAIL | **0.00%** (0/300) |
| E2 FPR | **32.5%**, FAIL | **15.0%**, FAIL | **2.5%** |
| E3 false `DILUTED` at ε = 0 | 0.90 | 0.95 (that round's change made it worse, and this was reported as is) | **0.00** |

Each fix changed one thing:

- **E1:** a single global distance threshold was replaced with a per-model threshold
  derived from each model's own reference noise.
- **E2:** a larger reference pool, plus a per-prompt noise band instead of a pooled band.
- **E3:** a null that includes reference noise, built from disjoint reference halves. One
  correction to the E3 null was recorded **before** the single scored run. A pre-score
  sanity check showed that the first draft reused overlapping draws.

The Gate-1 numbers are what the procedure achieves on the data it was calibrated on. The
sealed Gate-2 holdout above is the held-out check.

---

## Not measured (reported as `UNMEASURED`, never as clean)

- E1–E5 bounds for **any closed or frontier model**.
- Bounds for **large open models**.
- **E2 independent live recall.**
- **E3 FP bound in live reports.**
- **Spoof resistance.**
- **Account- or content-conditioned routing.**
