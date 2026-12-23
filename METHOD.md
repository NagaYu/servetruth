# ServeTruth — method and specification (public edition)

This is the public edition of the ServeTruth specification. It describes **what** is
measured and **how** each verdict is decided. Every part that would let someone
reproduce or recognize the probes is removed and marked **[sealed]**. That covers the
probe text, the answer sets, the response normalization, the sampling settings, and the
reference fingerprints. The internal decision log is cited by section number only
("decision log §n").

Measured numbers are in [`RESULTS.md`](RESULTS.md). This document contains no measured
numbers.

---

## 0. Scope and verdict classes

### 0.1 Unit of audit

Inputs: **(endpoint, claimed model identity, access channel)**, where the auditor can call
the endpoint lawfully under its own access. The **channel** is the concrete protocol
surface, for example an OpenAI-compatible chat route with fixed request parameters. The
same weights behave differently across channels, so references are keyed by channel and
never reused across channels.

### 0.2 Verdict classes

| Class | Name | Question | Verdicts |
|---|---|---|---|
| E1 | Identity substitution | Is a different model served than claimed? | `MATCH` / `MISMATCH` |
| E2 | Serving degradation | Same weights, but a materially different precision or stack than the reference? | `DEGRADED-suspect` (otherwise it folds into E1) |
| E3 | Routing dilution | Does only a fraction 1−ε of traffic reach the claimed backend? | `DILUTED(ε̂, CI)` |
| E4 | Silent drift | Has behavior changed against a pinned earlier fingerprint? | `DRIFTED` / `STABLE` |
| E5 | Declared-cap mismatch | Do the declared context / max output / honored parameters hold? | `CAP-MISMATCH` / `CAP-OK` |

E1–E4 can also emit **`not-judgeable`** with a reason code (§7). It is never a silent
pass. E5 has no such path in the current procedure. Known gaps are listed in §7.1.

### 0.3 Maturity of each class

- **E1** is the primary class. It rests on published fingerprinting and equality-testing
  methods (see the README's method lineage) and is bounded on the bench.
- **E2** is a **suspect flag only**. A distribution test can show that the output
  distribution differs from the reference. On its own it **cannot** say whether the cause
  is precision, fine-tuning, watermarking, or a different serving stack. Attribution needs
  a precision-ladder reference (§1.4). E2 never emits "proven".
- **E3** has no published estimator with a measured error bound, so ServeTruth built one
  (§2.3). Its bench behavior is measured. **In live reports its FP bound prints as
  `UNMEASURED`.**
- **E4** re-runs the pinned suite against a sealed earlier fingerprint of the same
  endpoint. Its reliability inherits from E1.
- **E5** is mostly deterministic and cheap: it consists of pass/fail probes against the
  declared limits.

---

## 1. Reference library

### 1.1 What a reference is

Each reference covers one **(model × channel × collection-protocol version)** and holds:

1. the raw responses to the categorical-answer probes (the E1 / E3 / E4 fingerprint);
2. a sample of open-ended completions (for the E2 two-sample test);
3. capability observations for E5;
4. metadata (latency and token counts). The metadata is recorded but **never used in a
   verdict**.

### 1.2 Collection protocol

- References are collected **only** from first-party or maker-trusted endpoints under the
  auditor's own access, or from open weights the auditor runs itself. In the published
  results, every reference came from self-hosted weights.
- Every reference records the channel, the protocol version, a timestamp, and the
  provider-reported precision label. The sampling settings are pinned per protocol
  version **[sealed]**.
- A reference is **hashed when sealed**. Re-collection creates a new versioned bundle and
  never edits an old one. This is what makes drift detection (E4) and the sealed bench
  honest.

### 1.3 Model coverage

The published results cover only self-hosted **Qwen 2.5 7B, coder-7B and 14B**
(Apache-2.0), plus one q4_K_M/q8_0 precision pair of the 7B. **No closed, frontier, or
large open model has a reference.** For those models every class is `not-judgeable` (no
reference), and their bounds are `UNMEASURED`.

### 1.4 Precision ladder (prerequisite for E2 attribution)

For open-weight models, the same weights are served at several precisions on a pinned
stack, and a reference is collected at each rung. E2 can then say "differs from the
baseline; nearest rung = q8_0" instead of only "differs". Closed models have no ladder.
For them, E2 can never go beyond "differs from the official channel" (`not-judgeable`
reason `NJ-e2-closed-no-ladder`). The published bench has **one** rung pair (q4_K_M vs
q8_0), not a full bf16 → fp8 → int8 → 4-bit ladder.

---

## 2. Probe suites and decision rules

### 2.0 The suite

Suite `suite-0.1.0` has two channels:

- **categorical-answer probes** (8 probes): each probe's honest answers fall into a small
  closed answer set, and the empirical answer distribution per probe is the fingerprint.
- **open-ended prompts** (10 prompts): short completions compared with a Hamming-kernel
  MMD two-sample test.

The probe text, answer sets, normalization, sampling settings and per-probe repeat counts
are **[sealed]**. The suite is pinned by its content hash:
`sha256 = a07950ddfd836450b13076407daf68cf166abbc71196a1a971a7c2f2adee85e8`. A
transcript records the suite hash it was collected under. The decision procedure
**refuses** to compare transcripts and references from different suites.

### 2.1 E1 — identity substitution

Statistics:

- a distance between the endpoint's categorical fingerprint and the claimed model's
  reference, plus the nearest reference in the library (top-1);
- a categorical two-sample test against the claimed reference (confirmatory, α = 0.05);
- a sequential likelihood-ratio e-process (claimed reference vs. the nearest other model;
  rejects when the running product reaches 1/α, α = 0.01).

Decision: the verdict is `MISMATCH` only when a **distance rule** fires **and** it is
**confirmed** by the two-sample test or the e-process. The distance rule has two parts,
either of which can fire it:

- the **magnitude** rule: the distance exceeds a **per-model threshold τ_m**. τ_m is the
  99th percentile of that model's own honest endpoint-vs-reference distance. It is
  bootstrapped from the model's reference pool, at the endpoint's sample size, over 200
  disjoint half-splits. There is no global constant fitted to scores (decision log §9.1).
- the **top-1** rule: another model's reference is closer than the claimed one **by more
  than one unit of self-noise**. A noise-sized lead by a sibling model therefore cannot
  flip the identity (decision log §8.1).

### 2.2 E2 — serving degradation (suspect flag)

- **Not evaluated** when E1 says `MISMATCH`. A different model folds into E1. The report
  still prints an E2 line: `MATCH` with a probe count of 0 (§7.1).
- **Statistic:** Hamming-MMD two-sample test of the open-ended completions against the
  baseline reference (permutation p-value, α = 0.05), plus a **per-prompt self-noise
  band**. For each prompt, the band is the 95th percentile of the reference's own
  split-half MMD on that prompt.
- **Decision:** `DEGRADED-suspect` only if the test rejects **and** the mean per-prompt
  excess over the band is positive (decision log §9.1). If the excess is not positive, the
  verdict is `not-judgeable` with reason `NJ-low-power-band`, because the distance sits
  inside the model's own noise.
- **Attribution hint:** the nearest ladder rung is reported as a hint, never as a verdict.

### 2.3 E3 — routing dilution (ε estimation)

- **Model:** the endpoint's answers come from a mixture: the claimed (honest) backend with
  probability 1−ε, and a **named candidate substitute** with probability ε. References
  must exist for both. ServeTruth estimates ε against a stated candidate. It does
  **not** discover unknown substitutes.
- **Estimator:** maximum-likelihood ε̂ of the mixture fraction, with a seeded
  parametric-bootstrap 95% confidence interval.
- **Identifiability gate:** if the two references are not separable enough on the suite,
  the verdict is `not-judgeable` (reason `NJ-within-spoof-bound`) instead of an estimate.
- **Null calibration:** `DILUTED` fires only when ε̂ exceeds ε\*_crit, the 95th percentile
  of ε̂ under ε = 0. That null is built by a nested bootstrap over **disjoint** halves of
  the reference pool: 30 outer splits for reference noise × 10 inner endpoint resamples.
  It therefore includes reference noise as well as endpoint noise (decision log §9.1,
  including a correction recorded before scoring). Otherwise the verdict is
  `not-judgeable` (`NJ-low-power-band`).
- **FP bound in live reports: `UNMEASURED`.**

### 2.4 E4 — silent drift

A categorical two-sample test of a fresh transcript against the endpoint's own **pinned
earlier** transcript (α = 0.05). The verdict is `DRIFTED` if equality is rejected and
`STABLE` otherwise. A `STABLE` verdict covers the two windows compared. It does not
establish consistency between or after them.

### 2.5 E5 — declared-cap mismatch

These are deterministic probes **[sealed]** against the declared limits:

- **context:** the endpoint must recall a planted item placed inside the declared context;
- **max output:** the endpoint must be able to produce output up to the declared maximum;
- **parameters:** an observable parameter must be honored and not silently dropped. This
  check exists in the procedure but was **not exercised** on the published bench.

Any failed check makes the verdict `CAP-MISMATCH`, and the observation is reported.
Otherwise the verdict is `CAP-OK`, even if a check was not run (§7.1). The FP field reads
`near-deterministic`.

---

## 3. The controlled bench

The bench is a set of self-hosted endpoints whose ground truth is known. Every FP bound
printed in a report comes from it.

| Bench class | Construction (published results) | Status |
|---|---|---|
| Honest | each model served under its own name | built |
| Substituted (E1) | one model served under another's name: all pairs of 7B / coder-7B / 14B on the dev bench; 7B ↔ coder-7B and 14B → 7B in the holdout | built |
| Degraded (E2) | q8_0 rung served under the q4_K_M baseline claim | built (one rung pair) |
| Diluted (E3) | honest 7B mixed with coder-7B at planted ε ∈ {0, 0.1, 0.2, 0.3, 0.5, 0.8} | built |
| Drift (E4) | backend swapped mid-window (7B → coder-7B) against a pinned honest 7B prior | built (holdout) |
| Cap mismatch (E5) | relay enforcing smaller served limits than declared, plus an honest-caps control | built |
| Spoof (adversarial mimic) | a model fine-tuned to reproduce the reference distribution | **not built**. No spoof-resistance number exists |

Discipline:

- Calibration levers were **pre-registered before code** and scored **once** per round
  (decision log §8, §9). No third calibration round was allowed.
- The Gate-2 holdout was **sealed before scoring** with a published manifest hash and
  scored **once** with the frozen procedure (decision log §10.5). Two defects in the test
  harness were fixed before the seal
  ([`RESULTS.md`](RESULTS.md#fixes-made-before-the-seal)).
- Failed and unexercised bars are reported with their numbers. Calibration was capped at
  two pre-registered rounds, and the full before/after history is published in
  [`RESULTS.md`](RESULTS.md#gate-1-history).

---

## 4. Determinism and zero silent drops

- The decision procedure is a **pure function of the transcript**: the sealed record of
  raw responses. Timestamps, latency, cost and URL are excluded from the inputs a verdict
  may depend on.
- All randomness (permutations, bootstraps) is seeded from a fixed base seed combined with
  a hash of the inputs. **The same transcripts give the same verdicts, bit for bit.** An
  audit signature (a hash over every verdict's canonical form) makes this checkable.
- **Zero silent drops:** every requested class returns a verdict or a reason-coded
  `not-judgeable`. The one exception is a suite mismatch, which returns a single E1
  `not-judgeable` (§7.1).

---

## 5. What this method does not do

- It does not detect quantization as an independent, established capability. E2 is a
  suspect flag, and it was not independently established on the live holdout.
- It does not detect abliteration or fine-tuning.
- It does not resist spoofing by a model trained to mimic the reference (not tested).
- It provides no bound for closed or frontier models (`UNMEASURED`).
- It does not infer operator intent. A verdict describes observed behavior in one
  window.
- It does not enforce anything. ServeTruth is a verifier, not an enforcer.

---

## 6. Report format

Every verdict line carries, without exception:

```
endpoint        : <url>  (channel: <channel>)
claimed model   : <claimed>
class           : E1 | E2 | E3 | E4 | E5
verdict         : MATCH | MISMATCH | DEGRADED-suspect | DILUTED(ε̂, CI) | DRIFTED
                  | STABLE | CAP-MISMATCH | CAP-OK | not-judgeable [reason]
probe count     : <probes actually issued>
statistic       : <test>, value, threshold, p, α
FP bound        : <bench-measured FPR for this class × model × channel> | UNMEASURED
reference       : <model | channel | seal hash>
spend           : $<actual>
window          : <timestamp>  (valid for this window only; does not establish
                  continued consistency)
```

Rules:

- **No verdict without its FP bound or an explicit `UNMEASURED` / `not-judgeable`.**
- Every report states its measurement window and that it does not establish continued
  consistency.
- A verdict describes behavior, never intent.

**Synthetic example** (illustrative values only; this is not a measurement and not a
real endpoint):

```
endpoint        : https://api.example.invalid/v1/chat/completions  (channel: openai-chat)
claimed model   : example-model-7b
class           : E1
verdict         : MISMATCH
probe count     : 384
statistic       : distance D=0.41, threshold τ_m=0.12, top-1=example-model-14b,
                  categorical-confirm p=0.001 (α=0.05)
FP bound        : UNMEASURED
reference       : example-model-7b | openai-chat | 0123456789ab
spend           : $0.0000
window          : 2026-01-01T00:00Z  (valid for this window only; does not establish
                  continued consistency)
```

The FP bound here reads `UNMEASURED` because no bench bound exists for this synthetic
model × channel. A real report prints the measured bound only for a model × channel the
bench has covered.

---

## 7. `not-judgeable` reason codes

| Code | Meaning | What would make it judgeable |
|---|---|---|
| `NJ-no-reference` | no sealed reference for this model × channel, or suite mismatch | collect a reference on this channel |
| `NJ-e2-closed-no-ladder` | E2 on a closed model: no precision ladder is possible | not resolvable without weights |
| `NJ-low-power-band` | the statistic sits inside the reference's own noise band | more samples, or a larger effect |
| `NJ-insufficient-samples` | the budget ran out before the stopping rule was reached | larger budget |
| `NJ-account-conditioned-routing` | behavior appears to depend on account or content | not resolvable by one external audit |
| `NJ-within-spoof-bound` | the observed distribution cannot be separated from the alternative | a more separating reference |

`not-judgeable` is **not** a clean result.

### 7.1 Known gaps

These apply to `dec-0.3.0`. None of them changes a published pass or fail.

- **E5, limit not observed.** E5 has no `not-judgeable` path. A declared limit that was
  never observed is ignored, so the verdict can still be `CAP-OK`. In Gate 2, context
  recall and output length were observed on both E5 endpoints.
- **E2 prints `MATCH`.** After an E1 `MISMATCH`, E2 is not evaluated, but its line prints
  `MATCH` with a probe count of 0. The Gate-2 precision plant is one such case
  (`precision_plant` in the results file). E2 also prints `MATCH` when the excess is
  positive but the test does not reject. Neither case shows that the precision matches.
- **Suite mismatch.** If a transcript was collected under a different suite hash, the
  audit returns one E1 `not-judgeable` (`NJ-no-reference`) and nothing for the other
  requested classes.
- **Too few samples.** No rule returns `NJ-insufficient-samples` yet. E1 and E4 do not
  check the sample count. With no samples at all, they still return `MATCH` and `STABLE`.
  Check the probe count on the verdict line.
- **Reserved code.** `NJ-account-conditioned-routing` is never returned either.
