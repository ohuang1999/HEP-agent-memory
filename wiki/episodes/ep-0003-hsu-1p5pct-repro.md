---
title: "ep-0003 — Hsu 1.5%-data reproduction, reference architecture"
type: episode
task: tt2l-quantum-correlation
run: hsu_1p5pct_repro / evenet_full_ds0p015
date: 2026-09-09
mode: independent
artifacts: archive/run/hsu_1p5pct_repro/
commits:
  pipeline: unavailable
  wiki: 8ae4f72
  playbook: none          # planned before the playbook existed
heads: [Assignment, TruthGeneration]
outcome: success
cost:
  gpu_hours_allocated: 128.1   # 2 x interactive 4-node/16-A100 allocations, both TIMEOUT at 04:00 (Slurm 58102634, 58109181)
  gpu_hours_productive: 69.2   # train 02:59:45 + predict 01:19:38, x16
  wall: "02:59:45 train + 01:19:38 predict"
  analysis_cpu_minutes: 13     # Stage A 689 s on a login node; Stage B + C under 2 min
scores:
  process: {open_questions: 10, post_approval_rulings: 1, stage_retries: 1}
  ml:      {ckpt_epoch: 213, early_stop_epoch: 263, val_loss: 1.4036, train_loss: 1.2458,
            train_events: 44257, pairing_accuracy: 0.8096}
  physics: {D: 1.4581336798270488, sigma_D: 0.016250534791004242, delta_D_pct: 3.547,
            delta_D_over_D_pct: 1.114, D_2021: -0.4860445599423496,
            D_truth_parton: 1.4580197326150803, entangled: true}
verified_by: cross-run
tags: [episode, evenet, unfolding, entanglement, data-efficiency]
created: 2026-09-09
updated: 2026-09-15
confidence: high
---

# ep-0003 — Hsu 1.5%-data reproduction, reference architecture

**One-line:** The same benchmark as [[ep-0001-hsu-bench3-helicity-repro]] and
[[ep-0002-tt2l-qc-entangle]] at `dataset_limit: 0.015` (44,257 training events, 1/67th of
the data) — and the unfolded D lands on the same value as both, to nine significant figures.

## Outcome

Unfolded, m_tt < 400 GeV, helicity basis, all three released defects reproduced
(`analysis/stageC/results.json`):

| Quantity | Value |
|---|---|
| D = \|C_kk + C_rr\| − C_nn | **1.4581337 ± 0.0162505** (entangled, D > 1) |
| ΔD = σ_D/(D−1) | **3.547%** — against the paper's 1.85% at its own 1.5% point |
| σ_D/D | 1.114% |
| tr[C] / D_2021 = tr[C]/3 | −1.4581337 / −0.4860446 (entangled, < −1/3) |
| C_kk, C_rr, C_nn | −0.5950408, −0.3184694, −0.5446235 |
| parton-level truth D (100 bins) | 1.4580197 ± 0.0039861 (ΔD 0.870%) |
| pairing accuracy | **80.96%** (361,028 of 445,922 valid events) |

`accfix` — the acceptance-corrected cross-check the user approved — returns values
**bit-identical** to the primary in every field (`analysis/stageC/results.json`, keys
`defect` vs `accfix`). Third independent reproduction of that null, after
[[ep-0001-hsu-bench3-helicity-repro]] measured it and [[ep-0002-tt2l-qc-entangle]]
confirmed it. → [[P-006]]

Selection funnel on 8,195,408 test events: 984,233 pass `common_selection`, 514,532 pass
`base_recon_cut` (`analysis/stageA/stageA_meta.json`).

Training: EarlyStopping fired at epoch 263, best checkpoint epoch 213
(`train=1.2458_val=1.4036`, `logs/driver.log`).

## Decisions and their drivers

| Decision | Chosen | Driver |
|---|---|---|
| Primary D convention | the paper's `\|C_kk + C_rr\| − C_nn`, entangled > 1 | user ruling (plan decision 1) |
| ΔD normalisation | σ_D/(D−1) | user ruling (plan decision 2) |
| Defect treatment | all three reproduced; labelled acceptance-corrected cross-check alongside | user ruling (plan decision 3) |
| Network | the reference `configs_TT2L/pretrain.yaml`, **not** the 20M fallback | measured — it loads the 20M checkpoint cleanly (see Failures 1) |
| Predict normalization | the reference `test/normalization.pt` | reference fidelity; a deliberate reversal of [[r-0002]]'s deviation |
| Prediction split | `test/`, sharded 3 ways | `test_indexed/` was absent from disk; sharding forced by Failure 2 |
| Run inside existing allocation | yes, accepting the wall risk | user ruling (plan decision 4) |

## Failures

1. **[[ep-0002-tt2l-qc-entangle]] was wrong that the reference architecture cannot load the
   20M checkpoint — and the check that would have caught it is cheap.** This run used
   `configs_TT2L/pretrain.yaml` verbatim (`config/pretrain.yaml`, byte-identical to
   `raw/2026-08-evenet-tt2l-qc-study/configs_TT2L/pretrain.yaml`) and loaded
   `checkpoints.20M.a4.last.ckpt` with **521 keys matched, zero body shape mismatches**
   (`logs/EveNet_logs/evenet_full_ds0p015/2025_11_22_TT2L_41M/rank_0.log`). The reason: the
   `Body:` block of the reference file is **byte-identical** to `share/network/network-20M.yaml`;
   the four fields that differ live in `Assignment` (`encode_event_token`), `Segmentation`
   (`num_layers`, `return_intermediate`, `dim_decay_rate`) and `Classification`
   (`num_attention_heads`) — heads that are either `include: false` or absent from the
   checkpoint entirely. A config difference only blocks loading if it lands in a module the
   checkpoint actually contains. → [[P-004]] EDIT

2. **The prediction writer's gather-to-one-rank died at the allocation wall with nothing
   written.** `PredWriter.write_on_epoch_end` `all_gather_object`s all ~12 GB of predictions
   onto rank 0 before a single `torch.save`. Inside allocation 58102634 it reached batch 14
   in 8 min 24 s and was killed by the 04:00 wall (`logs/predict.log`, `exit=134`,
   `logs/driver.log`). **The training was not lost with it** — the plan's stated accepted risk
   (decision 4) assumed it would be, but checkpoints are on disk and survived. Recovery was a
   predict-only rerun in a second allocation, split one sub-job per test parquet, smallest
   shard first as a smoke test of the save path (`run_predict_in_alloc.sh`): 2m51s + 38m23s +
   38m24s, all `exit=0`, 8,195,408 events reassembled and validated
   (`logs/reconvert_validate.log`). → [[P-012]]

3. **`InvisibleInputProjector` was never trained — it ran at random initialisation for all
   263 epochs, and nothing said so.** The reference `configs_TT2L/options.yaml` has no
   `InvisibleInputProjector` entry under `Training.Components` (`share/options/options.yaml:27-33`
   does). `scripts/engine.py:1287-1307` builds optimizer groups by iterating **config entries**,
   not model modules, so a module with no entry joins no group; `engine.py:1189-1210` builds
   optimizers only from those groups. The rank log confirms it directly — `[Model] --> Model
   parts:` lists `generation: modules: ['TruthGeneration']`, where
   [[ep-0002-tt2l-qc-entangle]]'s run (which used the shared `options.yaml`) lists
   `['InvisibleInputProjector', 'TruthGeneration']`. Its 9 tensors are also absent from the
   pretrained checkpoint (`Missing keys`), so they are random *and* frozen. The module sits
   directly on the neutrino-generation input path
   (`evenet/network/evenet_model.py:322-325`). Affects this run and
   [[ep-0001-hsu-bench3-helicity-repro]]; not [[ep-0002-tt2l-qc-entangle]]. → [[P-011]]

4. **The Assignment head is not in the pretrained checkpoint** — 165 `Assignment.*` tensors
   plus 9 `InvisibleInputProjector.*` and 3 `TruthGeneration.*` appear in `Missing keys`; the
   3 TruthGeneration ones are shape mismatches (`label_dense.weight` 10→1,
   `generator.weight/bias` 7→3). "Pretrained" describes the body only. Independently
   reproduces [[ep-0002-tt2l-qc-entangle]] Failure 2. → [[P-003]]

5. **Prediction de-normalises the neutrinos with the wrong file's statistics, following the
   reference.** `test/normalization.pt` gives `invisible_mean.Source[0] = 3.9340`,
   `invisible_std.Source = [0.7507, 1.4836, 1.8078]`; `train/normalization.pt` gives
   `3.8719` and `[0.6895, 1.3578, 1.8135]` — the log-pT spread differs by 8.9%. The diffusion
   head was trained to emit train-normalized units. [[r-0002]] deviated to `train/` for this
   reason; this run kept the reference `test/` for fidelity. D was unmoved by the choice;
   whether σ_D was is confounded with the 67× data reduction. → [[P-013]]

6. **The Stage-B fast path was validated but its output was not archived.** `analysis/validate_b.py`
   checks the aggregated 81×81 count-matrix fill against `unfold.py`'s literal row-by-row loop
   for contents *and* errors, and `analysis/diag_defect3.py` measures the `Miss`-branch
   efficiency directly — but neither script's stdout is in `analysis/logs/`, which holds only
   `stageA_login.log`. The checks are reconstructable from the scripts; their results are not
   citable from the archive. → [[P-014]]

## Deltas emitted

| Op | Target | Content |
|---|---|---|
| EDIT | [[P-004]] | a config difference only blocks loading if it lands in a module the checkpoint contains |
| ADD | [[P-011]] | a module absent from `Training.Components` joins no optimizer group and is never updated |
| ADD | [[P-012]] | shard a whole-dataset prediction whose writer gathers onto one rank; smallest shard first |
| ADD | [[P-013]] | pick the prediction-time normalization file by which statistics the network emits |
| ADD | [[P-014]] | archive the validation output, not just the validation script |
| UPVOTE | [[P-002]], [[P-003]], [[P-005]], [[P-006]], [[P-009]], [[P-010]] | independently reproduced |
| ADD | recipe [[r-0003]] | the reference-architecture 1.5%-data arm |

## Confirms / contradicts

**Confirms [[P-005]], and much harder than before.** Three independent runs, now spanning a
67× change in training statistics:

| | ep-0001 | ep-0002 | ep-0003 (this) |
|---|---|---|---|
| train events | 2,950,467 | 2,950,467 | **44,257** |
| checkpoint | epoch 32, val 1.2621 | epoch 21, val 1.2595 | epoch 213, val **1.4036** |
| D | 1.4581336755747 | 1.4581336747809 | 1.4581336798271 |
| σ_D | 0.0152309 | 0.0150774 | **0.0162505** |
| ΔD | 3.32% | 3.291% | **3.547%** |
| pairing accuracy | — | 82.30% | 80.96% |

The total spread in D across all three is **5.0×10⁻⁹**, while validation loss moved by 11%
and σ_D by 7.8%. The parton-level truth D is **bit-identical** between ep-0002 and this run
(1.4580197326150803), as it must be — it never touches the model. **The model moves σ_D,
not D**, and a 67× data cut does not change that. Any data-efficiency claim on this benchmark
has to be read off ΔD.

**Contradicts [[ep-0002-tt2l-qc-entangle]] Failure 1 and [[r-0002]]'s first caveat**, which
state that the reference `configs_TT2L/pretrain.yaml` "will not load the 20M checkpoint" and
that a run using it would not be architecture-matched. Measured here: it loads, cleanly. Both
pages have been annotated rather than overwritten. The consequence runs the other way — the
two runs differ in `Assignment.encode_event_token` (`true` here, `false` in
[[ep-0002-tt2l-qc-entangle]]), so their Assignment architectures are genuinely different, and
this run is the architecture-matched one.

**Against the published data-efficiency row** ([[evenet-foundation-model-2026]],
[[quantum-entanglement-in-collider-events]]), which reports ΔD 1.85% and pairing accuracy 48%
for EveNet-Full at 1.5%:

- ΔD: 3.547% here vs 1.85% published — a factor 1.9, the same factor by which
  [[ep-0001-hsu-bench3-helicity-repro]] and [[ep-0002-tt2l-qc-entangle]] overshoot the
  published full-statistics 1.59%. The *ratio* across the two data points reproduces
  qualitatively (ours 3.291 → 3.547, +7.8%; published 1.59 → 1.85, +16%).
- Pairing accuracy: **80.96% here vs 48% published**. Cutting the training data 67× cost this
  pipeline only 1.3 points (82.30% → 80.96%), where the paper reports a collapse to 48%. Either
  the quantities are not defined the same way or the published data-efficiency curve does not
  reproduce; the released code computes only the `Efficiency_calculation` counts
  (`analysis.py:318-358`) and never a percentage, so the definition cannot be settled from the
  code. Recorded as an open discrepancy, not a refutation.

## Artifact note

`artifacts:` points at the **slim archive** — `plan.md`, all 10 config YAMLs (including the
run-local `options.yaml` and `pretrain.yaml`), the three `run_*_in_alloc.sh` drivers,
`merge_predictions.py`, all logs including the 16 rank logs, `data_processed/`, and the full
`analysis/` tree with `stageA/`, `stageB/unfolded.npz` and `stageC/results.json`. Excluded:
`output/` (12 GB), `ckpts/` (369 MB), `predict/` — tensors no claim on this page quotes.
`run_resume_in_alloc.sh` is archived but **was never executed**: training had already finished
under EarlyStopping, so the recovery only needed prediction.

## Related
[[quantum-entanglement-in-collider-events]] · [[unfolding]] · [[evenet]] ·
[[evenet-tt2l-qc-study-code-2026]] · [[evenet-foundation-model-2026]] · [[r-0003]] ·
[[ep-0001-hsu-bench3-helicity-repro]] · [[ep-0002-tt2l-qc-entangle]]
