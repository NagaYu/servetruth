# ServeTruth — does a hosted LLM endpoint serve the model it claims?

ServeTruth is a behavioral auditor for **LLM serving integrity**. Given an endpoint, the
model identity it claims, and the access channel, it runs a **sealed probe suite** and
emits one verdict per error class. Each verdict carries its probe count, its decision
statistic, and a **bench-measured false-positive bound**, or the literal `UNMEASURED` if
that bound has not been measured.

This repository publishes the **method, the report format, and the measured results with
their scope limits**. It does **not** publish the probe suite, the reference fingerprints,
or the sealed holdout transcripts. Those are the asset that makes the audit hard to game
(see [Why the probes are sealed](#why-the-probes-are-sealed)).

> **Scope in one line.** Every number below was measured on self-hosted open-weight
> **Qwen 2.5 models (7B / coder-7B / 14B)** served through **Ollama** on one 16 GB laptop,
> at **$0 spend**. Bounds for **closed and frontier models are `UNMEASURED`**. Sample
> sizes are small. Read the results as evidence that the procedure works in this scope.
> They are not a frontier-scale accuracy claim.

## What it checks: claimed vs actually served

The unit of audit is one **(endpoint × claimed model × channel)** triple.

| Class | Question | Verdicts |
|---|---|---|
| **E1** Identity substitution | Is a *different model* served than the one claimed? | `MATCH` / `MISMATCH` |
| **E2** Serving degradation | Same weights, but a materially different precision or stack than the reference? | `DEGRADED-suspect` (a flag, never "proven") |
| **E3** Routing dilution | Does only a fraction 1−ε of traffic reach the claimed backend? | `DILUTED(ε̂, CI)` |
| **E4** Silent drift | Has behavior changed against a pinned earlier fingerprint of the same endpoint? | `DRIFTED` / `STABLE` |
| **E5** Declared-cap mismatch | Do the declared context length / max output / honored parameters hold? | `CAP-MISMATCH` / `CAP-OK` |
| — | A precondition for a bounded verdict is missing | `not-judgeable` + a reason code |

`not-judgeable` is a first-class output. It comes with a reason, such as no reference for
this model and channel, a result inside the reference's own noise band, or an
indistinguishable mixture. **A `not-judgeable` endpoint is not a clean endpoint.** The
current procedure does not flag every case it cannot judge. E1 can return `MATCH` on too
few samples, and E5 can return `CAP-OK` for a limit that was never observed. Known gaps
are listed in [`METHOD.md` §7.1](METHOD.md#71-known-gaps).

## Method overview

Full public description: [`METHOD.md`](METHOD.md).

1. **Sealed probe suite.** A small, versioned, content-hashed set of benign probes. There
   are two channels: short categorical-answer probes (a fingerprint of the model's answer
   distribution) and short open-ended prompts compared with a two-sample test. The suite
   is pinned by hash (`suite-0.1.0`, sha256 `a07950dd…85e8`). Its contents are **sealed**.
2. **Sealed reference fingerprints.** For each (model × channel × protocol version), a
   reference is collected from a trusted source, here self-hosted weights. It is hashed
   when sealed and never edited in place.
3. **Decision with an error bound.** Each class has a fixed statistic and a decision rule
   whose false-positive rate is **measured on a bench with known ground truth**. The rules
   are calibrated from each model's own reference noise. No global constant was fitted to
   the scores. The procedure is a pure function of the recorded transcript. All
   randomness is seeded from the inputs, so **the same transcripts give the same verdicts,
   bit for bit**.
4. **Report format that does not infer intent.** Every verdict line prints the probe count,
   the statistic, the FP bound (or `UNMEASURED`), the reference hash, the spend, and the
   measurement window. A verdict describes the **observed behavior in that window only**.
   It does not say why the behavior occurred, who caused it, or that it will continue. A
   synthetic example is in [`METHOD.md` §6](METHOD.md#6-report-format).

ServeTruth is a **verifier, not an enforcer**. It reports what it measured and how sure it
is. It does not block, route, or certify.

## Measured results

Full tables: [`RESULTS.md`](RESULTS.md). Machine-readable:
[`results/servetruth-results.json`](results/servetruth-results.json).
Decision procedure `dec-0.3.0`, suite `suite-0.1.0`, total spend **$0**.

### Gate 2: sealed live holdout. **PASS, within the $0 self-hosted scope only**

17 real HTTP endpoints (relays in front of local Ollama) were probed over the wire. The
holdout was sealed before scoring (`MANIFEST.sha256 = e1e7a963…2b35`) and **scored once**
with the frozen procedure. Two defects in the test harness were fixed before the seal. One
was a scoring label that affects the E1 count
([details](RESULTS.md#fixes-made-before-the-seal)).

| Class | Result | N |
|---|---|---|
| E1 | recall **100%**, honest FPR **0.00%** | 3 substitutions, 4 honest endpoints |
| E2 | **not independently established** (see below) | 1 precision plant, 1 honest |
| E3 | ε = 0 not flagged; ε ∈ {0.1, 0.2, 0.3, 0.5, 0.8} all `DILUTED`; detectable floor **ε = 0.1** | 1 endpoint per ε |
| E4 | drift detected (p = 0.0025); honest endpoint `STABLE` (p = 0.96) | 1 drift, 1 honest |
| E5 | cap mismatch detected; honest control `CAP-OK` | 1 mismatch, 1 honest |
| all | 0 silent drops; re-score bit-for-bit identical; 0 honest false alarms; $0 | — |

### Gate 1: development bench. GO, not held out

On the dev bench, scored by resampling disjoint halves of each model's own collected pool:

- **E1:** FPR **0.00%** (0/300 honest trials), recall **100%** (300/300 substitution trials).
- **E2:** FPR **2.5%** (1/40), detection of the q8_0 rung **100%**.
- **E3:** false `DILUTED` rate at ε = 0 is **0.00**, and the detectable floor is **ε = 0.1**
  (20 trials per ε).

These numbers were reached **after two pre-registered calibration rounds on the same
bench**. The first scoring **failed** E1 (FPR 10.67%) and E2 (FPR 32.5%). The full history
is in [`RESULTS.md`](RESULTS.md#gate-1-history). Gate 1 is therefore not an out-of-sample
estimate. Gate 2 above is the held-out check.

## Honest scope limits

- **Models and channel.** Only Qwen 2.5 7B, coder-7B and 14B (Apache-2.0), plus one
  q4_K_M/q8_0 precision pair of the 7B, all through an Ollama HTTP channel. Nothing was
  measured on any closed model, any frontier model, or any large open model.
  **Closed / frontier bounds: `UNMEASURED`.**
- **Small N.** In Gate 2, E1 recall is 3/3, E4 and E5 are 1/1, and E3 has one endpoint per
  ε. Sample budgets are laptop-sized (48–60 categorical draws per probe, 24–120 open-ended
  completions per prompt). A 0% FPR on 4 honest endpoints is **not** a claim of 0% FPR at
  scale.
- **E2 is not independently established.** In Gate 2 the only precision contrast available
  on the machine (q4 vs q8) was large enough to trip E1 first. So the plant was **caught as
  an identity mismatch**, not by the E2 detector. The honest open-ended endpoint returned
  `not-judgeable` (low-power band).
- **E3 needs a named candidate substitute.** ε is estimated against a reference for a
  specific candidate substitute model. ServeTruth does not discover unknown substitutes.
  In live reports, E3 prints its FP bound as `UNMEASURED`.
- **Spoofing was not tested.** No adversarial mimic model was built on this hardware.
  There is no spoof-resistance number.
- **One window, one account.** A verdict covers the measurement window and the access path
  used. Routing that depends on account or prompt content can defeat any single external
  audit. The design reserves a `not-judgeable` reason code for that case, but the bench
  did not exercise it.

## What ServeTruth does **not** claim

- It does **not** claim to detect quantization as an independent capability.
- It does **not** claim to detect abliteration or fine-tuning.
- It does **not** claim spoof resistance against a model trained to mimic the reference.
- It does **not** claim any error bound for closed or frontier models (`UNMEASURED`).
- It does **not** claim anything about operator intent. A `MISMATCH` describes behavior.
  It is not an accusation.

## Why the probes are sealed

Any fixed behavioral test can be gamed by someone who knows it. An endpoint operator who
knows the probes could recognize them and route them to the honest backend. Publishing the
probe text, answer sets, or response normalization would therefore destroy the value of
the measured bounds. This repository publishes the suite's **hash** (a commitment) and
size, the method, and the results. It does not publish the suite's contents. The internal
decision log is cited by section number only (for example "decision log §9.1").

## Method lineage

The base techniques are published research. ServeTruth does not claim them as its own.

- I. Gao, P. Liang, C. Guestrin, *Model Equality Testing: Which Model Is This API
  Serving?* arXiv:2410.20247.
- D. Pasquini, E. M. Kornaropoulos, G. Ateniese, *LLMmap: Fingerprinting For Large
  Language Models.* arXiv:2407.15847.
- *One Token Is Enough: Fingerprinting and Verifying Large Language Models from
  Single-Token Output Distributions.* arXiv:2607.10252.

Titles and IDs were checked against arXiv on 2026-12-11. ServeTruth adds the sealed suite
and references, the bounds measured on a ground-truth bench, the ε estimator for
dilution, the declared-cap checks, and the report discipline.

## Status, license, contact

- **Status:** research prototype. Gate 1 GO (dev bench). Gate 2 PASS ($0 self-hosted
  scope). Closed / frontier measurement has not been run.
- **License:** proprietary, **All Rights Reserved**. The repository is visible for
  evaluation only. See [`LICENSE`](LICENSE). ServeTruth is available for license or
  outright transfer.
- **Dataset (aggregate results):** <https://huggingface.co/datasets/NagaYu/servetruth-bench>
- **Demo (synthetic report format):** <https://huggingface.co/spaces/NagaYu/servetruth-demo>
- **Contact:** <https://nagayu-portfolio.nagayu.workers.dev/en>
