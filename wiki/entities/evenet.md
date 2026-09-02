---
title: EveNet
type: entity
kind: model
tags: [ml, foundation-models, hep, transformer, diffusion, open-weights]
created: 2026-08-24
updated: 2026-08-30
sources: [evenet-foundation-model-2026, atlas-exotic-higgs-4b-6b-2025]
confidence: high
---

# EveNet

**What it is:** An open-weights **event-level foundation model** for collider physics — one point-edge transformer backbone, pretrained on 500M simulated LHC events, fine-tuned into classifiers, object-assignment models, neutrino reconstructors and background generators (per [[evenet-foundation-model-2026]]).

## Summary
EveNet is the first model in this wiki to treat a *whole collision event* — not a single jet, not a single object — as the unit a foundation model should represent. It encodes an event as a [[particle-cloud-event-representation|point cloud]] of reconstructed objects and runs a hybrid pretraining objective that mixes self-supervised masked denoising with physics-supervised heads ([[hybrid-pretraining-with-simulation-labels]]). Discriminative and generative modes are unified by conditioning on diffusion time t: t = 0 is the clean discriminative input, t > 0 is generation, and both live in one latent geometry. Its four published benchmarks span new-physics searches, a precision [[quantum-entanglement-in-collider-events|entanglement]] measurement, and anomaly detection on real [[cms-open-data]].

## Key facts
- Backbone: point-edge transformer (PET) — global attention + k-nearest-neighbour edges; **18.8M encoder params**, decoders 1.3–8.7M (per [[evenet-foundation-model-2026]]).
- Pretraining corpus: 2.93B generated → **543M selected** events, √s = 13 TeV, via [[monte-carlo-generator-stack]] with Delphes ([[fast-detector-simulation]]).
- Trained on **512 A100 GPUs + 16,384 CPU cores at [[nersc-perlmutter]]**; PyTorch 2.6 + Lightning + Ray; LION optimiser with EMA.
- Five heads: classification, assignment (uses [[spanet]]'s Symmetry Tensor Attention), segmentation (DETR-style, Hungarian matching), self-supervised generation, supervised generation (neutrinos).
- Three published variants form its own ablation ladder: **Scratch / SSL (Stage I) / Full (Stage I+II)**.
- Headline results: +50% SIC over Scratch on a 121-point mass grid; SIC 4.1 vs 1.4 for [[spanet]] on H→aa→4b; ΔD = 1.59% on tt̄ entanglement (70% better than its 5.3% benchmark); **7.6σ vs 6.4σ published** on Υ rediscovery in [[cms-open-data]].
- ~5× more stable than Scratch under 1% jet-energy-scale and soft-MET variations, evaluated **without retraining**.
- **Open:** weights + datasets at `huggingface.co/datasets/Avencast/EveNet`, code at `github.com/EveNet-HEP`. Pretraining configs are "upon request".

## Relationships
- **Built by** an 11-author collaboration across National Taiwan University, Tsung-Dao Lee Institute (SJTU), [[nersc-perlmutter|SLAC]], University of Washington, Stanford, and Nagoya — including Benjamin Nachman and Vinicius Mikuni.
- **Outperforms** [[spanet]] (assignment/classification), XGBoost, and TabPFN on the tasks reported.
- **Replaces** the conditional normalising flow in a CATHODE-style [[weakly-supervised-anomaly-detection]] pipeline.
- **Uses** [[foundation-models-in-hep]], [[hybrid-pretraining-with-simulation-labels]], [[particle-cloud-event-representation]].
- **Measured against** [[significance-improvement-characteristic]] and, for tt̄, the [[spin-correlation-matrix]] observable D.
- **Named as a future building block for** "autonomous analysis systems" by its own authors — the closest any wiki source comes to [[ml-in-hep-analysis]]'s agentic thesis.

## Timeline
| Date | Event | Source |
|---|---|---|
| 2026-01-23 | arXiv:2601.17126v1 posted; weights and code released | [[evenet-foundation-model-2026]] |

## The nearest thing to a counterfactual

EveNet's Benchmark 2 is H_SM → aa → 4b. [[atlas-exotic-higgs-4b-6b-2025]] is that same final state as an actual ATLAS search on 140 fb⁻¹ of collision data, published in the same window — with seven separately trained models (three taggers, a mass regression, a jet calibration, a deep-sets assignment network, per-mass BDTs) and no shared backbone. The wiki therefore holds both a foundation-model benchmark and the bespoke-pipeline result for one final state, which is the closest available approach to the deployment test below. What it does **not** hold is a comparison: the two report incomparable quantities (max-SIC on simulation vs a 95% CL limit on data). *(inference)*

## Open questions
- Has it been deployed inside an ATLAS or CMS analysis on collision data? The paper calls that "the definitive test" and does not claim it. *(gap)*
- How would an event-level backbone be **calibrated in data** the way a b-tagger is, so that it could enter a collaboration likelihood as nuisance parameters? Unanswered by any source here. See [[heavy-flavour-tagging]]. *(gap)*
- What does the latent space actually encode? Explicitly deferred by the authors.
- Named integration target **OmniLearned** (object-level framework) is mentioned once and never described. *(gap)*
