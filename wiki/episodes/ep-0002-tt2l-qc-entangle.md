---
title: "ep-0002 — t̄t dileptonic entanglement, six-bug matrix"
type: episode
task: tt2l-quantum-correlation
run: tt2l_qc_entangle / tt2l_qc_entangle_full_r1
date: 2026-09-06
mode: independent
artifacts: archive/run/tt2l_qc_entangle/
commits:
  pipeline: unavailable
  wiki: unrecorded
  playbook: none
heads: [Assignment, TruthGeneration]
outcome: success
cost:
  gpu_hours: 84.6          # 16 x A100, elapsed 05:17:25 (Slurm 57929982); 10:00:00 requested
  wall: "05:17:25"
  analysis_cpu_minutes: 2.7  # stageA_smoke 0:40 + stageA_full 1:35 + stageB 0:28
scores:
  process: {open_questions: 6, post_approval_rulings: 4, stage_retries: null}
  ml:      {ckpt_epoch: 21, val_loss: 1.2595,
            pairing_accuracy: 0.8230, res0_accuracy: 0.8441, res1_accuracy: 0.8451}
  physics: {D: 1.4581336747809388, sigma_D: 0.015077392203284412, delta_D_pct: 3.291,
            D_peres: -0.486045, D_truth_parton: 1.4580197326150803,
            D_truth_20bin: 1.4581335327406788, rho_psd: true}
verified_by: cross-run
tags: [episode, evenet, unfolding, entanglement]
created: 2026-09-08
updated: 2026-09-15
confidence: high
---

# ep-0002 — t̄t dileptonic entanglement, six-bug matrix

**One-line:** Same benchmark as [[ep-0001-hsu-bench3-helicity-repro]], independently planned
and trained, computed under four bug-treatment variants — and all four give the identical D.

## Outcome

| Variant | D | σ_D | ΔD |
|---|---|---|---|
| `pub_nomiss` — all six bugs reproduced (**primary**) | 1.4581336748 | 0.0150774 | 3.291% |
| `pub_miss` — acceptance correction restored | 1.4581336748 | 0.0150774 | 3.291% |
| `sw_nomiss` — bugs 1,2,4,5 fixed | 1.4581336748 | 0.0150774 | 3.291% |
| `sw_miss` — all six fixed | 1.4581336748 | 0.0150774 | 3.291% |
| parton-level truth (100 bins) | 1.4580197 | 0.0039861 | 0.870% |

**Every bug treatment gives bit-identical D and σ_D.** The plan predicted this for five of the
six (they touch only ρ off-diagonals, which D does not use); it was *not* predicted for bug 3,
the acceptance correction, which the plan called "the one that actually biases D." It does not.
That independently confirms [[ep-0001-hsu-bench3-helicity-repro]]'s measurement-based finding
that the correction is already effectively applied.

Reconstruction quality: pairing accuracy **82.30%** (366,196 correct of 444,938 valid pairs),
per-resonance 84.41% / 84.51%. Selection funnel on 8,195,408 test events: 984,233 pass
`common_selection`, 512,960 pass `base_recon_cut`.

## Decisions and their drivers

| Decision | Chosen | Driver |
|---|---|---|
| Prediction normalization | `train/normalization.pt`, not the reference `test/` | the diffusion head's invisible_normalizer defines the units the network emits; recorded as a deliberate deviation |
| Bug treatment | all six reproduced for primary, corrected variants alongside | user ruling |
| Network | `share/network/network-20M.yaml`, not the reference 41M `configs_TT2L/pretrain.yaml` | forced — the 41M architecture will not load the 20M checkpoint on disk |
| Prediction split | `test_indexed/` | `row_index` survives Ray's reordering and gives a free provenance audit |
| Predict checkpoint | best-val, parsed from filename | `last.ckpt` can be far past the best under patience=50 |

## Failures

1. **The reference architecture cannot load the available weights.** `configs_TT2L/pretrain.yaml`
   is a 41M-from-scratch architecture differing in `encode_event_token`, `num_layers`,
   `return_intermediate`, `dim_decay_rate`. The run is therefore a *20M-backbone* reproduction,
   not architecture-matched — a real departure from "strictly their pipeline" that must be
   stated in any comparison to the published ΔD. → [[P-004]]

   > **Superseded 2026-09-09 by [[ep-0003-hsu-1p5pct-repro]]: the load claim is wrong.** The
   > reference file loads that checkpoint cleanly (521 keys, no body shape mismatch) because its
   > `Body:` block is byte-identical to `network-20M.yaml`; all four differing fields live in
   > `Assignment`, `Segmentation` and `Classification`. What survives is the *architecture*
   > difference — the two runs really do have different Assignment heads
   > (`encode_event_token` false here, true there) — not the inability to load. [[P-004]] has
   > been edited accordingly.

2. **The pretrained checkpoint contains no Assignment head at all.** State dict covers
   GlobalEmbedding / PET / ObjectEncoder / Classification / ReconGeneration / TruthGeneration
   only. Assignment and `InvisibleInputProjector` train from random init; two TruthGeneration
   tensors shape-mismatch and silently re-initialise. The plan read as though the whole model
   were pretrained. → [[P-003]]

3. **`--load_all` in the job template would have discarded the shipped validation set.**
   That branch ignores `data_parquet_val_dir` and re-splits the training directory. Caught at
   pre-flight, dropped. → [[P-002]]

4. **`last.ckpt` is not the best checkpoint.** With `save_top_k: 1` and `patience: 50` it can be
   up to 50 epochs stale; the job now parses `_val=` from retained filenames. → [[P-001]]

5. **Target validity is only 34.9% on the test set** (both neutrinos valid; 62.5% have none).
   Does not affect the measurement — the reco path uses predicted neutrinos — but the target is
   an unmasked passthrough, so `x_invisible_mask` and `num_invisible_valid` had to be added to
   `extra_save`. → [[P-008]]

6. **Cost asymmetry worth recording.** The model stage cost 84.6 GPU-hours; the entire downstream
   analysis (both unfolding stages plus the smoke run) cost under **three CPU-minutes**. Anything
   an agent wants to search downstream is effectively free; anything upstream is not.

## Deltas emitted

| Op | Target | Content |
|---|---|---|
| ADD | P-001 | predict with the best-val checkpoint, never `last.ckpt` |
| ADD | P-002 | drop `--load_all` when a disjoint val directory is shipped |
| ADD | P-003 | inventory which heads the checkpoint actually contains |
| ADD | P-004 | confirm the network config can load the checkpoint |
| ADD | P-008 | carry the target validity mask when validity < 100% |
| UPVOTE | P-005, P-009, P-010 | independently reproduced |
| ADD | recipe [[r-0002]] | the 20M-backbone configuration with train-normalization |

## Confirms / contradicts

**The load-bearing cross-episode finding.** This run and [[ep-0001-hsu-bench3-helicity-repro]]
were planned independently, trained to different checkpoints (epoch 21 / val 1.2595 here versus
epoch 32 / val 1.2621 there), and produced separate 12.7 GB prediction files. Yet:

| | ep-0001 | ep-0002 | difference |
|---|---|---|---|
| D | 1.4581336755747 | 1.4581336747809 | 8×10⁻¹⁰ |
| σ_D | 0.0152309 | 0.0150774 | 1.0% |

D agrees to ten significant figures between two different models, and sits within 1.4×10⁻⁷ of
the truth spectrum unfolded in the same binning (`D_truth_20bin = 1.4581335327`). The mechanism
is that the response matrix is built from the same events it unfolds, so the unfolded central
value carries the truth, not the reconstruction. **The model moves σ_D, not D.**

Consequence for any "improve the model" experiment on this benchmark: the optimisable quantity
is ΔD through σ_D, and a claim of improvement read off the central value would be measuring
nothing. Recorded as [[P-005]].

## Artifact note

`artifacts:` points at the **slim archive** — plan, configs, job scripts, all rank logs,
analysis scripts and their `work/` outputs (`result.json` / `stageC_results.json` / `.npz`).
Excluded: `output/*.pt`, `ckpts/*.ckpt`, `predict/`, `ray_results/` — multi-GB tensors that
no claim on this page quotes directly. Those remain in the live pipeline run directory
(`evenet-agent/EveNet-Full/run/<run>/`) for as long as it exists.

## Related
[[quantum-entanglement-in-collider-events]] · [[unfolding]] · [[evenet]] ·
[[evenet-tt2l-qc-study-code-2026]] · [[r-0002]] · [[ep-0001-hsu-bench3-helicity-repro]]
