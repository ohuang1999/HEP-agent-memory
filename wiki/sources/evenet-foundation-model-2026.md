---
title: "Hsu et al.: EveNet — A Foundation Model for Particle Collision Data Analysis (2026)"
type: source
tags: [ml, foundation-models, hep, pretraining, self-supervised, diffusion, anomaly-detection, entanglement, cms-open-data, methods]
created: 2026-08-24
updated: 2026-09-02
author: Ting-Hsiang Hsu, Bai-Hong Zhou, Qibin Liu, Yue Xu, Shu Li, George Wei-Shu Hou, Benjamin Nachman, Shih-Chieh Hsu, Vinicius Mikuni, Yuan-Tang Chou, Yulei Zhang
published: 2026-01-23 (arXiv v1; dated 2026-01-27)
url: https://arxiv.org/abs/2601.17126
raw: raw/2026-01-hsu-evenet-foundation-model.md
confidence: high
---

# Hsu et al., EveNet (2026)

**One-line:** The wiki's first methods-side source — an **event-level** [[foundation-models-in-hep|foundation model]] ([[evenet]]) pretrained on 500M simulated collision events with a *hybrid* self-supervised + physics-supervised objective, benchmarked on four downstream analyses including a [[quantum-entanglement-in-collider-events|tt̄ entanglement]] measurement and an anomaly search on real [[cms-open-data]].

Not a collaboration paper: an 11-author cross-institution methods paper (NTU, TDLI/SJTU, SLAC, U. Washington, Stanford, Nagoya) that ships **public weights and code**. Its explicit ambition is a paradigm shift from "one bespoke model per analysis" to "one shared backbone, fine-tuned".

## The core argument

Standard practice trains a separate ML model per task per analysis — [[significance-improvement-characteristic|discriminate]] signal, assign objects to resonances, reconstruct neutrinos — each from scratch, each needing its own simulated training set. EveNet's claim is that a single [[particle-cloud-event-representation|point-cloud]] backbone pretrained across diverse Standard Model processes captures enough of the *shared* physical structure (conservation laws, decay cascades, detector response) that all of these become cheap fine-tunes.

The distinguishing design choice is stated bluntly: **SSL alone is not the right recipe for HEP.**
> "While SSL dominates in language and vision domains, the unambiguous truth labels from physics simulations provide powerful inductive signals that guide the representation more effectively than SSL alone in our setting."

That is the paper's central methods claim, and its ablation ladder (Scratch / SSL / Full) exists to test it. See [[hybrid-pretraining-with-simulation-labels]].

## Architecture and pretraining

| Element | Detail |
|---|---|
| Backbone | Point-Edge Transformer (PET) — global attention + k-NN edges over an unordered event point cloud |
| Input | reconstructed jets, electrons, muons + kinematics, flavour tagging, lepton ID, charge; 10% feature dropout in pretraining |
| Unifying trick | **shared parameterisation over diffusion time t** — t=0 is the discriminative input, t>0 is generation; one latent geometry for both |
| Heads | classification (Cls), assignment (Asn, via Symmetry Tensor Attention from [[spanet]]), segmentation (Seg, DETR-style with Hungarian matching), self-supervised generation (SS-Gen), supervised generation (Sup-Gen, = neutrinos) |
| Stage I | SSL only — masked-token diffusion inpainting; base LR 1.8×10⁻⁵ |
| Stage II | Cls + SS-Gen + Sup-Gen jointly, initialised from Stage I; base LR 1.2×10⁻⁵ |
| Optimiser | LION with EMA, cosine warm-up/decay; LR_eff = base × √N_GPU |
| Size | encoder 18.8M params + decoders 1.3–8.7M depending on heads |
| Compute | **512 NVIDIA A100 + 16,384 CPU cores on [[nersc-perlmutter]]**; PyTorch 2.6 + Lightning + Ray |

Losses from all heads are summed directly — "without gradient surgery or adaptive weighting, as empirical checks indicated that their gradient directions were not conflicting."

The key structural insight linking the two generative heads: **recovering an invisible neutrino is, from the backbone's point of view, the same operation as recovering a masked token.** Both are diffusion-conditioned denoising. That is what lets one pretraining objective serve a precision measurement.

## Pretraining corpus

Generated with the fully public [[monte-carlo-generator-stack]] — MadGraph5_aMC@NLO → Pythia → Delphes (generic detector), all pp at √s = 13 TeV.

| Process | Generated /M | Sel. eff. | Used /M |
|---|---|---|---|
| QCD (2,3,4j) | 30.4 | 61.9% | 18.9 |
| tt̄ | 422.0 | 16.6% | 70.0 |
| tt̄W | 692.0 | 9.0% | 62.1 |
| tt̄Z | 630.0 | 8.9% | 55.8 |
| W+jets | 121.0 | 39.9% | 48.4 |
| Z+jets | 129.0 | 41.2% | 53.0 |
| WW / ZZ / WZ | 262 / 196 / 256 | 24.8 / 18.0 / 25.8% | 64.9 / 35.3 / 66.1 |
| H_SM(WW*) | 192.0 | 36.0% | 69.4 |
| **Total** | **2930.4** | **18.5%** | **543.0** |

Note what is *absent*: no exotic Higgs decays, no BSM resonances. Tasks 1 and 2 are therefore genuinely out-of-distribution tests.

## The four benchmarks

### 1. Heavy resonance X → Y H_SM → bb̄ + ℓνqq (121 mass points, CMS Open Data simulation)
The motivating pain point: a mass scan needs hundreds of signal hypotheses, each with only ~1–10k signal events, so per-point training is both statistically starved and computationally wasteful.

- EveNet–Full with individual fine-tuning wins across essentially the whole (m_X, m_Y) grid: **+50% max-SIC over Scratch, +20% over XGBoost, +10% over TabPFN**.
- **~3× faster convergence** (~1k optimiser steps vs ~3k for Scratch).
- Fine-tuning is cheap: backbone mostly frozen, adapters between transformer blocks, 20M → **8M trainable parameters**.
- **Negative result the paper reports honestly:** *parameterised* training (mass as an input feature) — the standard trick for grid scans — **underperforms** per-point fine-tuning, for EveNet and XGBoost alike. Kinematic diversity across the grid defeats parameter sharing.
- Pretrained on fast [[fast-detector-simulation|Delphes]] simulation, fine-tuned on **full CMS detector simulation**, and it transfers — a non-trivial domain shift.

### 2. Exotic Higgs decay H_SM → aa → 4b (out of distribution)
Baseline is [[spanet]] at matched ~20M capacity.

| Model | Max SIC (full data) | Max SIC (5% data) | Pairing eff. |
|---|---|---|---|
| EveNet–Full (Cls) | **4.1** | **1.7** | 58% → 77% |
| EveNet–Scratch | 1.6 | 1.2 | — |
| SPANet | 1.4 | 1.3 | 26% → (never reaches Full) |

EveNet–Full at **5% of the data beats both baselines trained on 100%**. The subtler finding: for Scratch and SPANet, adding the auxiliary assignment/segmentation head improves classification (as expected); **for EveNet–Full that benefit vanishes** — the pretrained representation already encodes the cascade decay structure, even though Asn/Seg heads were never used in pretraining.

### 3. Quantum correlations in dileptonic tt̄ — *the page that touches the rest of this wiki*
Same observable as [[severi-quantum-tops-entanglement-2022]]: **D = |C_kk + C_rr| − C_nn**, entanglement if D > 1, with C the [[spin-correlation-matrix]]. Same two hard sub-problems: lepton↔b-quark pairing and two unobserved neutrinos. EveNet attacks both at once with an assignment head + a supervised generative (neutrino) head.

| Training size | EveNet–Full ΔD | SSL | Scratch |
|---|---|---|---|
| 1.5% | **1.85%** | 2.96% | 2.68% |
| 15% | 1.61% | — | — |
| 150% | **1.59%** (plateau) | 1.69% | 1.64% |

- **70% improvement on the precision of D relative to the 5.3% benchmark** of the prior work it compares against.
- Lepton–quark pairing accuracy at 1.5% of typical statistics: **48% (Full) vs 24% (Scratch)** — pretraining roughly doubles it in the starved regime.
- Scaled to ATLAS Run-2 luminosity (140 fb⁻¹).
- **Still unfolds.** "For each component C_ij, an unfolding procedure is applied in the invariant-mass ranges of (0, 400) GeV to mitigate detector effects." See [[unfolding]] and the tension noted below.
- Systematics explicitly out of scope for the physics interpretation: "such considerations lie beyond the scope of this work" — the same disclaimer [[severi-quantum-tops-entanglement-2022]] makes.

### 4. Anomaly detection on **real** 2016 CMS Open Data — Υ rediscovery
The only task using actual collision data. Baseline is CATHODE-style [[weakly-supervised-anomaly-detection]]: a conditional normalising flow trained on m_μμ sidebands generates the signal-region background; EveNet replaces the flow with a diffusion point-cloud generator (5-model ensemble, 5 folds).

- Regions: sidebands 5–9 and 10.6–16 GeV, signal region 9–10.6 GeV; 10,640 OS sideband training events, 1692 SR events.
- **Median significance 7.6⁺⁰·⁴₋₀.₄σ (EveNet–Full) vs 6.4σ published benchmark**; SSL 7.4σ; **Scratch collapses to 1.45σ**.
- The paper's cleverest instrument: a **calibration diagnostic**. Generated dimuons are forced onto exact two-body kinematics (boost to the dimuon rest frame, make the muons back-to-back and on-shell at the conditioned mass). Pretrained models need only **11–16%** per-event momentum adjustment; Scratch needs **75%**. "Calibration not only ensures physical validity but also serves as a diagnostic for genuine physics understanding" — and the scratch model "was merely memorising noise and data rather than learning the underlying physics."
- Control tests (SS→SS, OS→SS) consistent with zero; no mass sculpting.

## Stability under systematics — the claim that matters for [[systematic-uncertainty-dominance]]

Models trained once on nominal samples, then evaluated on systematically varied data **without retraining**.

| Benchmark | Variation | EveNet–Full | Scratch |
|---|---|---|---|
| Exotic Higgs | JES, 1% Gaussian prior, 100 pseudo-experiments | ΔSIC width 0.21 (68%) / 0.34 (95%) | 0.71 / 1.42 |
| Exotic Higgs | JES → jet-pairing eff. | 0.48 (95%) | 0.62 |
| Quantum corr. | JES + soft-MET log-normal noise, 50 each | shift < 5×10⁻⁴ (68%), < 1×10⁻³ (90%) | **~5× larger** |

So pretraining buys robustness, not just accuracy. But the authors are careful: EveNet "does not yet constitute a fully uncertainty-aware framework" — no explicit propagation of detector or theory systematics.

## Limitations the paper concedes

- Not uncertainty-aware; systematics are probed for *stability*, not *propagated*.
- Multi-head outputs are **not constrained to satisfy conservation laws or exact symmetries**; the anomaly-detection calibration step exists precisely because the generator does not guarantee two-body kinematics.
- No systematic evaluation under **severe simulation mis-modelling** relative to real data.
- Latent-space interpretability left to future work.
- Pretraining configurations "can be provided upon request" — the one non-open piece.

## Automation surface

- **Already automated (per the source):** classification, object→resonance assignment, per-particle segmentation, neutrino inference, and background generation are all learned heads on one backbone. The paper's whole thesis is the collapse of "traditional multi-stage pipelines into a single, efficient backbone."
- **Described as laborious or bottlenecked:** training hundreds of per-mass-point models across a scan grid ("impractical and necessitates compromises"); the "hundreds of targeted analyses" framing in the introduction; per-analysis simulation budgets that starve low-mass signal points.
- **Machine-accessible artefacts — the best of any source in this wiki so far:** pretrained weights + pretraining and fine-tuning datasets on HuggingFace (`Avencast/EveNet`), source and baseline-training scripts at `github.com/EveNet-HEP`, 121 individually DOI'd CMS Open Data signal datasets in Appendix A, and the 2016 CMS Open Data DoubleMu release. Contrast [[severi-quantum-tops-entanglement-2022]] (no code, no HEPData) and [[atlas-higgs-run2-combination-2022]] (config "available upon request").
- **Explicit agentic endpoint *(the authors' own words, not inference)*:** "models of this class may serve as building blocks for **autonomous analysis systems** that optimise data-taking or actively assist the search for new phenomena." Also: integration with differentiable simulation to realise "fully differentiable analysis pipelines… enabling gradient-based optimisation from experimental observables directly to fundamental theory parameters."
- **What is *not* automated *(inference)*:** every downstream task still required a human to pick the final state, design the preselection, choose the heads, set per-layer learning-rate ratios, and decide the calibration procedure. EveNet removes the *model-training* burden, not the *analysis-design* burden. The knob space it exposes (which heads, freeze ratio, adapter vs full fine-tune, dataset fraction) is exactly the kind of enumerable, cheaply-evaluated grid an agent could search — and the paper's own ablation ladder is a hand-run instance of that search. See [[ml-in-hep-analysis]].

## Contradictions / tensions

- **vs [[severi-quantum-tops-entanglement-2022]] on where tt̄ entanglement sensitivity is lost.** Severi's diagnosis is that [[unfolding]] destroys the naive statistical sensitivity, and its remedy is choices of binning and regularisation. EveNet attacks *reconstruction* instead (pairing + neutrinos), still unfolds, and reports ΔD = 1.59% — a 70% improvement on the 5.3% benchmark. Not a direct contradiction (different baselines, different scope: Severi quotes significance on D > 1, EveNet quotes normalised precision on D − 1), but the two locate the bottleneck in different places. **Neither paper tests the obvious third option** — skipping the inversion entirely via simulation-based inference. Recorded on [[unfolding]].
- **vs [[systematic-uncertainty-dominance]].** That page scopes systematics-dominance to mature measurements. EveNet is a third regime again: systematics enter as a *robustness* property of a learned function, tested by pseudo-experiments, not as nuisance parameters in a [[profile-likelihood-ratio]]. A 5× reduction in JES-response spread is not the same as a 5× reduction in a quoted systematic uncertainty *(inference)*.
- **vs [[atlas-exotic-higgs-4b-6b-2025]] on the exotic-Higgs benchmark.** That ATLAS search is Benchmark 2's final state (H → aa → bb̄bb̄) done on real data with a full systematic budget. Three points of contact: (i) its **assignment** network is mass-parameterised while its **classifier** is trained per mass point — a refinement of this paper's negative result on parameterised training, arrived at independently; (ii) its low-mass limit is a factor 2 worse than the statistical limit because of *tagger-calibration* and *background-modelling* uncertainty, neither of which a better discriminant improves — so the max-SIC gains reported here do not obviously translate into a better limit *(inference)*; (iii) every learned component in that analysis is calibrated in data and enters the fit as nuisance parameters, and this paper describes no analogous procedure for a backbone. Recorded on [[foundation-models-in-hep]] and [[heavy-flavour-tagging]].
- **vs [[ml-in-hep-analysis]]'s "negative datapoint".** That page recorded Severi's total absence of ML as notable. EveNet is the counter-example arriving four years later, on the same physics, from the methods community rather than the phenomenology one.

## Open questions

- Does the ΔD improvement survive a real experimental systematic budget? The paper does not claim it does.
- Parameterised training losing to per-point fine-tuning is stated as a property of the bb̄WW* final state — is it general?
- The 500M-event corpus is Delphes; Task 1 fine-tunes on full CMS simulation and works. Where does that transfer break?
- No agent, no LLM, no memory anywhere in this paper. It is the substrate an agent would drive, not an agent. *(gap — still no source on LLM agents in scientific workflows.)*

## Code release (2026-08)

The downstream analysis for Benchmark 3 was subsequently released as [[evenet-tt2l-qc-study-code-2026]] (`github.com/EveNet-HEP/TT2L-QC-Study`, HEAD 2026-08-16), with its dataset on HuggingFace and a pinned Docker image. Nothing in it contradicts this paper; it makes several things checkable that were prose here:

| This paper says | The code says |
|---|---|
| "an unfolding procedure is applied … in (0, 400) GeV" | `RooUnfoldSvd`, regularisation *k* = 5, 20 bins × 4 m_tt bins flattened to 80, single fixed configuration with no stability sweep |
| assignment + neutrino generation | exactly those two heads `include: true`; all others off |
| Scratch / SSL / Full ablation | one scalar ratio: body LR 5e-5 vs 5e-6, plus `pretrain_model_load_path` |
| "scaled to ATLAS Run-2" | 140 fb⁻¹ × ~19.29 pb; leptons and b-jets p_T > 25 GeV, \|η\| < 2.47 / 2.5 |
| D as the reported observable | full ρ, Wootters **concurrence**, and three fixed-axis **CHSH** statistics are all computed and none are reported |
| 512 A100 pretraining | ~2 h on 16 A100 per downstream fine-tune |

Three implementation defects visible in the released code (swapped off-diagonal C terms in the density matrix, A/B attached to opposite Kronecker slots in the polarisation terms, and an unreachable `RooUnfoldResponse.Miss` branch that removes the acceptance correction) are recorded on that page. None touch the diagonal C_kk, C_rr, C_nn that D is built from.

## Entities
[[evenet]] · [[cms-open-data]] · [[spanet]] · [[nersc-perlmutter]] · [[cms-experiment]] · [[atlas-experiment]] · [[lhc]] · [[top-quark]] · [[higgs-boson]] · [[monte-carlo-generator-stack]]

## Concepts
[[foundation-models-in-hep]] · [[exotic-higgs-decays]] · [[heavy-flavour-tagging]] · [[hybrid-pretraining-with-simulation-labels]] · [[particle-cloud-event-representation]] · [[weakly-supervised-anomaly-detection]] · [[significance-improvement-characteristic]] · [[spin-correlation-matrix]] · [[quantum-entanglement-in-collider-events]] · [[unfolding]] · [[fast-detector-simulation]] · [[systematic-uncertainty-dominance]] · [[ml-in-hep-analysis]]

## Related sources
[[evenet-tt2l-qc-study-code-2026]] — the released downstream code for Benchmark 3
