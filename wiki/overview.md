---
title: Overview
type: meta
tags: []
created: 2026-08-19
updated: 2026-08-30
confidence: low
---

# Overview

The map of the domain: **agentic AI for high-energy physics**. Two halves, one bridge.

## Shape of the field

**Physics half** — what HEP measures and how. Three sources in, spanning the three genres a collider produces — a measurement, a projection, and a search:

- **The mature measurement.** Anchored on the [[higgs-boson]]: discovered 2012, mapped in detail by [[atlas-experiment]] at the [[lhc]] through Run 2, and so far exactly as the [[standard-model]] predicts ([[atlas-higgs-run2-combination-2022]]). The machinery — [[signal-strength]], the [[kappa-framework]], [[simplified-template-cross-sections]], [[profile-likelihood-ratio]] — is the vocabulary any agent working here has to speak. Limited by [[systematic-uncertainty-dominance]].
- **The frontier projection.** [[top-quark]] pairs as a TeV-scale two-qubit system ([[severi-quantum-tops-entanglement-2022]]): [[quantum-entanglement-in-collider-events]] is a >5σ measurement sitting in already-recorded data, while a [[chsh-bell-inequality]] test stalls at ~2σ even after HL-LHC. Statistical uncertainties only; the bottleneck is [[unfolding]], not systematics.
- **The null-result search.** [[exotic-higgs-decays]] into light hidden-sector scalars ([[atlas-exotic-higgs-4b-6b-2025]]): 140 fb⁻¹, no excess, [[cls-limit-setting|95% CL limits]] of 4–25%, and two ~2σ deviations that the [[look-elsewhere-effect]] deflates. Most of the intellectual work is in [[heavy-flavour-tagging]] and region design, not in the statistics. This is where the wiki learns what a *calibrated* learned component looks like — see [[dexter]] and [[trexfitter]].

**Methods half** — ML and agentic systems applied to that workflow. **Open, but only halfway.** [[evenet-foundation-model-2026]] is the wiki's first dedicated methods source: [[evenet]], an event-level [[foundation-models-in-hep|foundation model]] pretrained on 500M simulated events with [[hybrid-pretraining-with-simulation-labels]], which replaces the per-analysis model-building layer with one fine-tunable backbone and validates on **real** collision data ([[cms-open-data]]). It lands directly on the physics half — same t̄t observable D as [[severi-quantum-tops-entanglement-2022]] — which makes it the first source that genuinely bridges rather than sits in one half. It now has a second point of contact: its exotic-Higgs benchmark is the same final state as [[atlas-exotic-higgs-4b-6b-2025]], so the wiki holds one matched pair of *foundation-model benchmark* and *real collaboration search*.

The **agent** half is still empty. Nothing here describes an LLM agent, a memory system, or an autonomous workflow. The closest any source comes is EveNet's own closing line, that models of its class "may serve as building blocks for autonomous analysis systems."

**Bridge** — [[ml-in-hep-analysis]].

## Main threads
| Thread | Status | Key pages |
|---|---|---|
| Higgs couplings, measured | well covered, one source | [[higgs-boson]] · [[kappa-framework]] · [[atlas-higgs-run2-combination-2022]] |
| Collider quantum information | one source, unusually self-contained | [[quantum-entanglement-in-collider-events]] · [[chsh-bell-inequality]] · [[spin-correlation-matrix]] · [[top-quark]] |
| Statistical machinery | three approaches: profiled likelihood, resampling, CLs exclusion | [[profile-likelihood-ratio]] · [[signal-strength]] · [[cls-limit-setting]] · [[look-elsewhere-effect]] |
| Simulation and correction chain | well covered — the most automatable surface found so far; fast sim now doubles as pretraining substrate | [[monte-carlo-generator-stack]] · [[fast-detector-simulation]] · [[unfolding]] |
| **ML for collider analysis** | **newly opened — one strong source, open weights and code** | [[foundation-models-in-hep]] · [[evenet]] · [[hybrid-pretraining-with-simulation-labels]] · [[particle-cloud-event-representation]] · [[spanet]] |
| Model-independent searches | one source, real collision data | [[weakly-supervised-anomaly-detection]] · [[cms-open-data]] |
| ML evaluation metrics | one source | [[significance-improvement-characteristic]] |
| Kinematic / BSM searches | one full source; null result, hidden-sector scalars | [[exotic-higgs-decays]] · [[atlas-exotic-higgs-4b-6b-2025]] · [[cls-limit-setting]] · [[look-elsewhere-effect]] |
| Reconstruction and calibrated ML components | **new — the rule ML must satisfy to enter a published result** | [[heavy-flavour-tagging]] · [[dexter]] · [[particle-cloud-event-representation]] |
| The precision bottleneck | now known to be regime-dependent, not universal | [[systematic-uncertainty-dominance]] |
| Tooling and data infrastructure | stubs, plus three real ones | [[root-roofit]] · [[trexfitter]] · [[hepdata]] · [[cms-open-data]] · [[nersc-perlmutter]] |
| Agents in scientific workflow | **still no sources** | [[ml-in-hep-analysis]] · [[benchmarking-agent-memory-in-hep]] |
| Open physics frontier | named, not measured | [[higgs-self-coupling]] |

## Hubs
[[ml-in-hep-analysis]] (the bridge, now fed from both directions) · [[atlas-higgs-run2-combination-2022]] · [[severi-quantum-tops-entanglement-2022]] · [[evenet-foundation-model-2026]] · [[atlas-exotic-higgs-4b-6b-2025]] · [[systematic-uncertainty-dominance]] · [[higgs-boson]] · [[top-quark]] · [[unfolding]]

## Frontier
The imbalance has shifted but not closed: **three physics sources, one ML source, zero agent sources.** The third source removed the wiki's worst gap — it now knows what modern ML in collider analysis actually looks like, from a paper that publishes weights, code and 121 dataset DOIs — and in doing so made the remaining gap specific rather than vague. The open question is no longer "does ML matter here" but **what is left for an agent once the ML layer is a fine-tune**: analysis design, recipe search, and the checks that catch a plausible-looking wrong number ([[weakly-supervised-anomaly-detection]]'s calibration diagnostic is the one worked example the wiki has).

The fourth source narrows it further from the other side. Frontier HEP is **not** ML-shy — a single 2025 search runs seven trained models before its own classifier — but every one of them is a *component calibrated in data* whose uncertainty enters the likelihood. That, not conservatism, is the barrier an end-to-end model faces; and in the regime where that source is systematics-limited, a better discriminant would not have improved the result at all. See [[heavy-flavour-tagging]] and [[synthesis]].
