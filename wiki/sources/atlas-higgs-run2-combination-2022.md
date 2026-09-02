---
title: "ATLAS: A detailed map of Higgs boson interactions (Run 2 combination, 2022)"
type: source
tags: [hep, higgs, atlas, run2, combination, statistics]
created: 2026-08-19
updated: 2026-08-30
author: The ATLAS Collaboration (~2,900 authors)
published: 2022-07-04
url: https://doi.org/10.1038/s41586-022-04893-w
raw: raw/2022-07-atlas-higgs-boson-interactions-map.md
license: CC BY 4.0
confidence: high
---

# ATLAS Run 2 Higgs combination (2022)

**One-line:** The ten-years-after paper — every ATLAS Run 2 Higgs measurement fitted in a single global likelihood, mapping the [[higgs-boson]]'s couplings to every accessible particle, and finding the [[standard-model]] intact everywhere.

Published alongside a companion paper from [[cms-experiment]] in the same issue of Nature.

## The measurement

| | |
|---|---|
| Dataset | Run 2, 2015–2018, pp at 13 TeV, 139 fb⁻¹ |
| Statistics | ~9 million Higgs bosons produced; **~0.3% experimentally accessible**; 30× the discovery dataset |
| Assumed mass | 125.09 GeV (ATLAS+CMS combined) |
| Method | product likelihood over all input analyses; [[profile-likelihood-ratio]] test statistic; asymptotic formulae |
| Systematics | **>2,600 sources** in the combined likelihood |

## Key claims

- **Global [[signal-strength]] μ = 1.05 ± 0.06** = 1.05 ± 0.03 (stat) ± 0.03 (exp) ± 0.04 (sig. th.) ± 0.02 (bkg. th.). Consistent with the SM. Both experimental and theoretical uncertainties are ~2× smaller than Run 1; total uncertainty ~30% below the partial-Run-2 combination.
- **Three production processes newly observed**: *WH* at 5.8σ (expected 5.1), *ZH* at 5.0σ (5.5), and combined *ttH*+*tH* at 6.4σ (6.6). ggF and VBF cross-sections now measured to **7%** and **12%**.
- **H→bb̄ observed at 7.0σ** (expected 7.7). γγ, ZZ, WW, ττ branching fractions measured to 10–12%.
- **Second-generation couplings are emerging, not established**: *H→μμ* 2.0σ (expected 1.7), *H→Zγ* 2.3σ (expected 1.1). Neither is an observation.
- **[[kappa-framework]] fits**: κ_V = 1.035 ± 0.031 and κ_F = 0.95 ± 0.05, with +39% correlation between them. Couplings to *t*, *b*, *τ* known to 7–12%; to *W*, *Z* to ~5%.
- **Charm**: with κ_c free, κ_c < 5.7 (expected 7.6) at 95% CL — better than the 8.5 (12.4) limit from the standalone *H→cc̄* analysis, *despite* looser assumptions, because the total-width parameterization propagates constraints from every other channel.
- **Limits on non-SM decays**: B_undetected < 0.12 (expected 0.21), B_invisible < 0.13 (expected 0.08). The invisible limit beats the best direct ATLAS search (0.145).
- **[[simplified-template-cross-sections]]**: 36 kinematic regions measured simultaneously, all SM-consistent, with much-extended reach at high Higgs transverse momentum where BSM effects would be enhanced.
- Run 2 analyses gained **up to 50% more sensitivity than luminosity scaling alone** — from better reconstruction under high pile-up, boosted *H→bb̄* techniques, more simulated events, finer kinematic binning, and improved theory predictions.

## Notable data

| Quantity | Value |
|---|---|
| Production shares | ggF 87% · VBF 7% · VH 4% · ttH ~1% · bbH ~1% · tH 0.05% |
| Branching fractions | bb̄ 58% · WW 22% · ττ 6% · ZZ 3% · cc̄ 3% · γγ 0.2% · Zγ 0.2% · μμ 0.02% |
| SM invisible BR | 0.1% |
| Higgs lifetime | 1.6 × 10⁻²² s |
| Trigger | 40 MHz bunch crossings → <100 kHz (L1) → ~1 kHz to disk |
| tH upper limit | 15 × SM observed (7 expected), −56% correlated with ttH |

Figure 5 (`raw/assets/atlas-higgs-2022-fig5.png`) is the paper's central image: coupling strength versus particle mass, on the SM line across three decades from μ (0.1 GeV) to *t* (173 GeV), with *c* present only as an upper limit.

## Automation surface

- **Already automated (per the paper):** production-process assignment within each decay mode is done "mostly via dedicated machine-learning approaches" — see [[ml-in-hep-analysis]]. Two-level trigger discards >99.99% of collisions in real time. Full detector simulation, reconstruction, and calibration run as an "extensive software suite". Statistical modelling runs on [[root-roofit]].
- **Described as hard:** propagating >2,600 systematic uncertainty sources coherently across ~20 input analyses, deciding which nuisance parameters correlate across which analyses (only "a few components" correlate between full-Run-2 and 2015–16 analyses, because of differing assessments, reconstruction algorithms, and software releases). Merging [[simplified-template-cross-sections]] regions when input sensitivity is too thin. This is bookkeeping at a scale where an agent is plausibly useful *(inference)*.
- **Machine-accessible artefacts:** results on [[hepdata]] (doi:10.17182/hepdata.130266); ATLAS data-reduction software on Zenodo (record 4772550); ROOT/RooFit/RooStats on Zenodo (record 3895852). Config and post-processing code is **"available upon request"** — a hole in the reproducibility chain.

## Downstream

The **B_undetected ≲ 12%** bound from this combination is the motivation cited by [[atlas-exotic-higgs-4b-6b-2025]], which searches directly in that window for H → 2a → 4b/6b and finds nothing at the 4–25% level on σ(ZH)/σ_SM × B. Coupling fits bound what the Higgs decays into indirectly; that search looks. See [[exotic-higgs-decays]].

## Contradictions / tensions

- **Systematics now exceed statistics** for the most precisely measured parameters — global μ (5% systematic vs 3% statistical), ggF, VBF, and the WW and ττ branching fractions. More luminosity alone will not improve these. See [[systematic-uncertainty-dominance]]. Statistical uncertainty still dominates κ_μ, κ_Zγ, κ_c, and B_u.
- Mild fluctuations worth watching, neither significant: *ZH* observed **below** expectation (5.0σ vs 5.5σ), *Zγ* observed **above** (2.3σ vs 1.1σ).
- **Not the general HEP condition.** [[severi-quantum-tops-entanglement-2022]] quotes statistical uncertainties only, with systematics explicitly out of scope. Both papers are internally consistent — a mature combination versus a frontier projection — but the wiki should not read "systematics dominate" as a universal fact. See [[systematic-uncertainty-dominance]].

## Provenance caveat

A **Correction** to this paper was published 2022-12-06 (doi:10.1038/s41586-022-05581-5). Not yet retrieved — flagged in [[synthesis]] as a live tension. Any number quoted here should be re-checked against it before being treated as final.

## Open questions

- The **[[higgs-self-coupling]]** is untouched by this analysis and is the single largest unmeasured property. HL-LHC promises ~20× the dataset.
- Does the charm coupling become accessible before HL-LHC, or does κ_c stay a limit?
- What would it take to make the combination itself reproducible end-to-end, given that the configuration code is request-only?

## Related
[[atlas-experiment]] · [[lhc]] · [[cern]] · [[higgs-boson]] · [[standard-model]] · [[kappa-framework]] · [[signal-strength]] · [[profile-likelihood-ratio]] · [[simplified-template-cross-sections]] · [[systematic-uncertainty-dominance]] · [[ml-in-hep-analysis]]
