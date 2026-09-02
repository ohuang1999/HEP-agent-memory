---
title: CLs limit setting
type: concept
tags: [statistics, limits, searches]
created: 2026-08-30
updated: 2026-08-30
sources: [atlas-exotic-higgs-4b-6b-2025]
confidence: high
---

# CLs limit setting

**Definition:** The convention HEP uses to quote an upper limit when a search sees no excess: exclude a signal hypothesis at 95% CL when CLs = p_{s+b} / (1 − p_b) < 0.05.

## Why it matters

Most collider searches find nothing. What they publish is therefore not a measurement but an **exclusion** — and how you convert "no excess" into a number is a convention with consequences. CLs exists to fix a specific pathology of the naive frequentist limit: when an experiment is insensitive to a signal (say, because it fluctuated low), a plain p_{s+b} test will exclude signals the experiment had no power to see. Dividing by 1 − p_b penalises exactly that case, so an under-fluctuating experiment sets a weaker limit rather than a spuriously strong one.

The price is that CLs is **not a confidence interval with the coverage its name implies** — it is deliberately conservative, over-covering. The field accepts this as the cost of not claiming exclusions it hasn't earned.

## How it works

1. Build the binned likelihood L(μ, θ) over all signal and control regions — μ the [[signal-strength]], θ the nuisance parameters (see [[profile-likelihood-ratio]]).
2. Form the test statistic q̃_μ = −2 ln( L(μ, θ̂̂_μ) / L(μ̂, θ̂) ), with 0 ≤ μ̂ ≤ μ.
3. Get p-values for the signal+background and background-only hypotheses, usually via the **asymptotic formulae** (Cowan–Cranmer–Gross–Vitells) rather than by generating pseudo-experiments.
4. Scan μ; the smallest μ with CLs < 0.05 is the 95% CL upper limit.

Practical points from [[atlas-exotic-higgs-4b-6b-2025]]:

- Implemented in RooStats, driven by [[trexfitter]] over [[root-roofit|RooFit]].
- **The asymptotic approximation is checked against pseudo-experiments** for representative cases and agrees to better than 10%. This is the standard hygiene step — asymptotics fail at low event counts, which is exactly the regime a null search lives in.
- The **expected** limit (median under background-only) is quoted alongside the observed one; the comparison is what tells a reader whether an apparently strong limit came from sensitivity or from a downward fluctuation.
- Limits are quoted on σ/σ_SM × B, i.e. as a fraction of a Standard Model rate — the same normalisation habit as [[signal-strength]].

## Where it shows up

- [[atlas-exotic-higgs-4b-6b-2025]] — 95% CL limits of 4–25% / 24–38% / 10–20% depending on channel
- [[profile-likelihood-ratio]] — supplies the test statistic
- [[look-elsewhere-effect]] — the companion correction on the *discovery* side of the same fit

## Automation note *(inference)*

Limit setting is the most fully automated step of a HEP analysis — [[trexfitter]] takes a configuration and emits limits, pulls, ranking plots, and impact tables without further human input. It is also, for that reason, the step least worth automating further. The human decisions upstream of it (region definition, which uncertainties to de-correlate, whether the asymptotic check passed) are where the judgement lives. See [[ml-in-hep-analysis]].

## Related
[[profile-likelihood-ratio]] · [[look-elsewhere-effect]] · [[signal-strength]] · [[systematic-uncertainty-dominance]]
