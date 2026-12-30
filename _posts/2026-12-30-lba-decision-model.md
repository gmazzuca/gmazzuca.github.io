---
layout: post
title: Evaluating Linear Ballistic Accumulator Models on 23,848 Fast Decisions
date: 2026-12-30 10:00:00
description: Extending an undergraduate Linear Ballistic Accumulator project with stimulus-dependent drifts, session-grouped cross-validation, convention recovery notes, and parameter diagnostics.
tags: Mathematical-Modeling, Python, Probability, Scientific-Computing
categories: research
published: true
---

In a [previous post]({% post_url 2026-05-04-LBA_model %}), I shared an undergraduate research project by Haley Daniel on the **Linear Ballistic Accumulator (LBA)** of [Brown and Heathcote (2008)](https://doi.org/10.1016/j.cogpsych.2007.12.002). Haley derived the single-accumulator response-time distributions, implemented the model in Python, and tested it on the brightness-discrimination data from Experiment 1 of [Ratcliff and Rouder (1998)](https://doi.org/10.1111/1467-9280.00067).

The repository **[lba-decision-model](https://github.com/gmazzuca/lba-decision-model)** builds on that baseline. It turns the initial model into a reproducible Python package with a companion mathematical PDF, compares five model specifications plus a non-parametric check on unseen sessions, and tests where the fitted parameters hold up and where they break.

### The data and two limits of the baseline

In Experiment 1 of Ratcliff and Rouder (1998), three participants (`jf`, `kr`, and `nh`) judged whether squares of black and white pixels were "dark" or "light" across 33 brightness levels ($x \in \{0, \dots, 32\}$). Blocks alternated between speed and accuracy instructions. Distributed as `rr98` in the R package [rtdists](https://github.com/rtdists/rtdists), the dataset leaves $N = 23{,}848$ trials after dropping the 510 flagged outliers, with response times in $[0.2, 2.5]$ seconds.

Aggregated response-time histograms from the pooled baseline look reasonable, which can hide two structural limits:

1. **Stimulus blindness.** The baseline assigns the same drift to a nearly white square and a 50/50 gray square, even though observed choices and speeds vary sharply with brightness.
2. **A noisy target label.** Each square was sampled from one of two overlapping source distributions ("dark" or "light"), and the dataset column `correct` records whether the response matched that hidden source. Even among the darkest squares, about 5% came from the "light" source. Modeling the observed response ("dark" or "light") as a function of brightness removes that mismatch.

### Model progression and session-grouped validation

To evaluate extensions without overfitting, I used 5-fold cross-validation grouped by whole recording sessions (15 participant-fold tests across the three participants). Random trial splits leak session-level state: in `jf`'s first accuracy session, median response time was about 1.04 s compared with 0.54-0.74 s in later sessions. Holding out entire sessions tests generalization to unseen sittings.

Starting from the pooled baseline (`original`, 10 parameters), I compared per-person fits (`per person`, 30 parameters), a uniform lapse mixture on $[0.2, 2.5]$ following Ratcliff and Tuerlinckx (2002) (`+ lapses`, 36 parameters), a stimulus-dependent logistic drift curve targeting observed `light` responses with shared `t0` and `p_guess` (`+ stimulus`, 33 parameters), and an extended model allowing speed instructions to shift both response caution and evidence quality (`+ evidence`, 42 parameters). Because the logistic curve in brightness is a modeling choice rather than canonical LBA, I also fitted a 90-parameter `free drifts` check with one free drift per 3-level brightness bin (11 bins).

| Model                | Parameters |         BIC | Held-out avg. log-likelihood |
| -------------------- | ---------: | ----------: | ---------------------------: |
| 1. `original`        |         10 |      -2,596 |                        0.047 |
| 2. `per person`      |         30 |      -5,038 |                        0.086 |
| 3. `+ lapses`        |         36 |      -5,665 |                        0.100 |
| 4. `+ stimulus`      |         33 |     -17,788 |                        0.348 |
| 5. `+ evidence`      |         42 | **-20,227** |                    **0.403** |
| Check: `free drifts` |         90 |     -19,275 |                        0.391 |

Model 5 (`+ evidence`) beats every competing specification in all 15 participant-fold tests. Compared with the pooled baseline, its held-out gain of $+0.356$ nats per trial corresponds to $e^{0.356} \approx 1.43$, or about 43% higher geometric-mean probability density. Over the stimulus-dependent caution-only Model 4, the gain is $+0.055$ nats per trial (about 5.6% higher geometric-mean density). The 11-bin `free drifts` check traces nearly the same S-curve and scores slightly lower (0.391, BIC -19,275).

On choice prediction alone, Model 5 reaches 87.3% held-out accuracy (-0.312 answer log-likelihood per trial), matching a logistic regression baseline (87.3%, -0.318) while jointly predicting full response-time distributions.

### What changes under time pressure, and what conventions matter

Comparing Model 4 and Model 5 indicates that speed instructions affect more than decision caution, consistent with [Rae et al. (2014)](https://doi.org/10.1037/a0036801). The scale-invariant drift-to-noise span across extreme brightnesses, $(v_{\text{white}} - v_{\text{black}})/s$, drops under speed pressure for all three participants: from 3.1 to 2.0 (`jf`), from 5.5 to 2.7 (`kr`), and from 4.1 to 3.3 (`nh`).

Two literature conventions deserve explicit disclosure because they affect parameter interpretation:

- **Cross-condition scaling (Donkin, Brown, & Heathcote, 2009).** Model 5 imposes $v_{\text{dark}}(x) + v_{\text{light}}(x) = 1$ in both instructions while freeing $s$, $A$, $b-A$, $v_{\text{black}}$, and $v_{\text{white}}$. By an exact analytical rescaling, holding $s$ fixed at $s_{\text{accuracy}}$ across instructions multiplies all speed parameters $(v_{\text{light}}, v_{\text{dark}}, s, A, b)$ by $c = s_{\text{accuracy}}/s_{\text{speed}}$ (2.34x to 4.27x across participants). The likelihood is unchanged, the speed drift sum becomes $c$, and $(v_{\text{white}} - v_{\text{black}})/s$ stays invariant.
- **Untruncated vs. truncated normal drifts (Terry et al., 2015).** The race density in `src/lba/model.py` uses untruncated normal drifts conditioned jointly on at least one accumulator finishing (`1 - Phi(-v_w/s) Phi(-v_l/s)`, matching `rtdists` with `posdrift=FALSE`). The modern `rtdists` default (`posdrift=TRUE`) truncates each accumulator independently at $D_i > 0$. Because Model 5 fits negative mean drifts on dark stimuli under accuracy instructions ($v_{\text{black}} = -0.878$ for `kr` and $-0.179$ for `nh`), the two conventions produce different parameter estimates.

### Diagnostics and limits

Two diagnostics keep the conclusions grounded:

- **Model dependence of `t0`.** Profile likelihoods show that `t0` is tightly constrained within each model yet disagrees across models: 0.18-0.20 s in Model 4 vs. 0.03-0.11 s in Model 5. Because `t0` is held equal across instructions while `A` varies, I treat the fitted `t0` as sensitive to specification rather than a direct estimate of motor latency.
- **Slow response tails.** On ambiguous accuracy trials, Model 5 still underestimates the slowest responses (90th percentile of 1.34 s predicted vs. 1.63 s observed).

### Engineering and verification

The repository is structured for reproducible execution:

- **Closed-form vectorized likelihood** in NumPy and SciPy (`src/lba/model.py`), fitted via multi-start L-BFGS-B with BLAS thread capping inside `ProcessPoolExecutor` (`scripts/run_analysis.py`).
- **SHA-256 dataset verification** on download from `rtdists` (`src/lba/data.py`), with saved CSV outputs under `results/` and fast figure regeneration (`python scripts/run_analysis.py --figures`).
- **Unit test suite and CI** (`pytest`, 14 tests in `tests/test_model.py`, plus `ruff` and `mypy` in GitHub Actions) checking analytic PDFs against central finite differences, asymptotic CDF limits, quadrature normalization, parameter validation, 200,000-trial Monte Carlo simulator agreement, offline data/checksum handling, all six model specs, and synthetic parameter recovery.

Full code, saved CSVs, figures, and the companion mathematical PDF are in [github.com/gmazzuca/lba-decision-model](https://github.com/gmazzuca/lba-decision-model).
