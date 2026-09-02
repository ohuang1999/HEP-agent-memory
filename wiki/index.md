---
title: Index
type: meta
updated: 2026-08-30
---

# Index

Catalog of every page in the wiki. Updated on every ingest. Read this first when answering a query.

**Domain:** agentic AI for high-energy physics · **Counts:** sources 4 · entities 15 · concepts 22 · questions 1

## Meta
- [[overview]] — the map of the domain; start here
- [[synthesis]] — current thesis and confidence
- [[log]] — chronological record of every operation

## Sources

| Page | Source | Date | Touches |
|---|---|---|---|
| [[atlas-higgs-run2-combination-2022]] | ATLAS, *A detailed map of Higgs boson interactions*, Nature | 2022-07 | 15 pages |
| [[severi-quantum-tops-entanglement-2022]] | Severi, Degli Esposti Boschi, Maltoni, Sioli, *Quantum tops at the LHC: from entanglement to Bell inequalities*, EPJC (arXiv:2110.10112) | 2022-04 | 15 pages |
| [[evenet-foundation-model-2026]] | Hsu et al., *EveNet: A Foundation Model for Particle Collision Data Analysis* (arXiv:2601.17126) — **first methods-side source** | 2026-01 | 18 pages |
| [[atlas-exotic-higgs-4b-6b-2025]] | ATLAS, *Search for decays of the Higgs boson into scalar particles decaying into four or six b-quarks*, PRD 112 072005 (arXiv:2507.01165) — **first null-result search**; same final state as EveNet's Benchmark 2 | 2025-07 | 24 pages |

## Entities

| Page | Kind | One-line | Sources |
|---|---|---|---|
| [[higgs-boson]] | particle | Spinless excitation of the Higgs field; couplings fixed by mass; the ≤12% headroom is now partly searched | 3 |
| [[top-quark]] | particle | The collider's qubit, the bulk of EveNet's corpus — and the sample every b-tagger is calibrated in | 3 |
| [[atlas-experiment]] | experiment | General-purpose LHC detector; co-discovered the Higgs; a Delphes card; and, in detail, a tracking-and-trigger machine | 3 |
| [[cms-experiment]] | experiment | The other LHC general-purpose detector; reference measurement, data provider, and competing search | 4 |
| [[lhc]] | facility | Proton–proton collider; Run 2 = 139/140 fb⁻¹ at 13 TeV; HL-LHC = 3 ab⁻¹ | 4 |
| [[cern]] | org | Host laboratory — thin stub | 1 |
| [[hepdata]] | infrastructure | Machine-readable published results — and a four-source disclosure ladder, newest source at the bottom | 3 |
| [[root-roofit]] | software | The C++ statistics stack HEP combinations are built in; [[trexfitter]] sits on top | 3 |
| [[monte-carlo-generator-stack]] | framework | MadGraph → Pythia → Delphes → RooUnfold; and the collaboration version, where every generator choice becomes a systematic | 3 |
| [[evenet]] | model | Event-level foundation model; open weights; 500M pretraining events; beats a published 6.4σ with 7.6σ on real data | 1 |
| [[cms-open-data]] | infrastructure | Real CMS collision data + full-sim MC, per-sample DOIs — the outsider's route to genuine LHC events | 1 |
| [[spanet]] | model | Symmetry-preserving assignment network; ATLAS built the same thing independently and did not cite it | 2 |
| [[nersc-perlmutter]] | infrastructure | 512 A100s; where the pretraining bill is paid, once | 1 |
| [[dexter]] | model | ATLAS deep-sets tagger for merged double-b jets; its calibration uncertainty caps a published limit | 1 |
| [[trexfitter]] | framework | Config-driven fitting layer over RooFit/RooStats; the fitting stage is already declarative | 1 |

## Concepts

| Page | One-line | Sources |
|---|---|---|
| [[standard-model]] | The null hypothesis every measurement is quoted against | 3 |
| [[signal-strength]] | μ = observed rate / SM prediction; the ladder of assumptions; the same parameter in a search | 2 |
| [[kappa-framework]] | Coupling modifiers κ; why the total width couples all channels | 1 |
| [[simplified-template-cross-sections]] | Kinematic-region measurement; the complement to κ fits | 1 |
| [[profile-likelihood-ratio]] | The test statistic, how systematics enter, the resampling alternative — and what pruning quietly approximates away | 3 |
| [[systematic-uncertainty-dominance]] | Four regimes, and the axis is the channel, not the field's maturity — one source now holds two of them | 4 |
| [[higgs-self-coupling]] | The unmeasured property; the real frontier | 1 |
| [[spin-correlation-matrix]] | C_ij = −9⟨cos θ_i cos θ̄_j⟩; the one object both quantum tests reduce to | 2 |
| [[quantum-entanglement-in-collider-events]] | Peres criterion on C; >5σ available in Run 2 data; precision on D is reconstruction-limited | 2 |
| [[chsh-bell-inequality]] | √2\|−C_rr + C_nn\| ≤ 2; ~2σ even at HL-LHC | 1 |
| [[unfolding]] | Detector correction as an inverse problem — where sensitivity goes to die, and still unchallenged in 2026 | 2 |
| [[fast-detector-simulation]] | Delphes; enables outside phenomenology, pretrains foundation models — and ATLAS rations full sim too | 3 |
| [[foundation-models-in-hep]] | One pretrained backbone, many analyses; the compute economics — and the calibration barrier | 2 |
| [[hybrid-pretraining-with-simulation-labels]] | Why SSL alone is the wrong recipe when your simulator ships perfect truth labels | 1 |
| [[particle-cloud-event-representation]] | The event as an unordered set; and the same inductive bias arrived at independently inside ATLAS | 2 |
| [[weakly-supervised-anomaly-detection]] | Sideband → generate → classify; plus the calibration diagnostic that catches a fake result | 1 |
| [[significance-improvement-characteristic]] | SIC = ε_S/√ε_B — the metric HEP actually wants, and why not AUC | 1 |
| [[heavy-flavour-tagging]] | b-tagging as the most ML-saturated step — and the calibratability rule that governs all HEP ML | 3 |
| [[exotic-higgs-decays]] | The hidden-sector portal in the ≲12% branching-fraction window; soft, hadronic, hard | 3 |
| [[cls-limit-setting]] | How "we found nothing" becomes a number; deliberately conservative by construction | 1 |
| [[look-elsewhere-effect]] | Local vs global significance — and the multiple-comparisons hazard for any searching agent | 1 |
| [[ml-in-hep-analysis]] | **Bridge page** — where ML/agents touch the HEP workflow | 4 |

## Questions

| Page | Status | Asked |
|---|---|---|
| [[benchmarking-agent-memory-in-hep]] | answered — **unsourced, methods-side gap** | 2026-08-23 |
