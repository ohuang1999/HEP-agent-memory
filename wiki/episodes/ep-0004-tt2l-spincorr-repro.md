---
title: "ep-0004 — tt2l_spincorr_repro: the unfolding checked against its own truth leg"
type: episode
task: tt2l-quantum-correlation
run: tt2l_spincorr_repro / tt2l_spincorr_repro_r1
date: 2026-09-09
mode: independent
artifacts: archive/run/tt2l_spincorr_repro/
commits:
  pipeline: unavailable
  wiki: 8ae4f72
  playbook: none          # plan approved 2026-09-07, before the playbook existed
heads: [Assignment, TruthGeneration]
outcome: success
cost:
  gpu_hours_allocated: 74.3    # Slurm 58054608, 4 nodes x 4 A100, 16:46:14 -> 21:24:48 = 4 h 38 m 34 s
  gpu_hours_productive: 73.9   # train 3 h 14 m 17 s + predict 1 h 22 m 44 s, x16
  wall: "03:14:17 train + 01:22:44 predict, one 12:00:00 job (39% of budget used)"
  analysis_cpu_minutes: 5      # Slurm 58131499: Stage A 121 s, Stage B 16 s at 15-way, C+D seconds
  postprocess_minutes: 12      # merge_predictions 10 min + verify_reconverted 2 min
scores:
  process: {open_questions: 6, approval_rounds: 2, post_approval_rulings: 0,
            amendments: 0, stage_retries: 0}
  ml:      {ckpt_epoch: 33, val_loss: 1.2612, train_loss: 1.2712, final_epoch: 59,
            final_val_loss: 1.26434, train_events: 2950467, pairing_accuracy: 0.82146}
  physics: {D: 1.4581336758959407, sigma_D: 0.015092798281918634, delta_D_pct: 3.294409,
            D_response_truth_leg: 1.458133532739872, D_parton: 1.4580197326150803,
            D_reco_prefold: 1.8069345587728431,
            concurrence_faithful: 0.3172751169865698, concurrence_all4fixed: 0.22907183931640426,
            entangled: true}
verified_by: cross-run
tags: [episode, evenet, unfolding, entanglement, concurrence, acceptance]
created: 2026-09-09
updated: 2026-09-15
confidence: high
---

# ep-0004 — tt2l_spincorr_repro: the unfolding checked against its own truth leg

**One-line:** The fourth run of the same benchmark, at full statistics on a deliberately short
60-epoch budget — and the first to compute *D* at the response matrix's own truth axis, which
turns [[P-005]]'s cross-run inference into a single-run measurement.

## Outcome

Unfolded, m_tt < 400 GeV, helicity basis, all four released defects reproduced
(`analysis/results.json`, `analysis/summary.txt`):

| Level | D | σ_D | ΔD = σ_D/(D−1) |
|---|---|---|---|
| parton (`truth_ana`, 100 bins) | 1.4580197 | 0.0039861 | 0.870% |
| **response-matrix truth leg (20 bins)** | **1.4581335** | 0.0040017 | 0.873% |
| reco, pre-unfolding | 1.8069346 | 0.0251312 | 3.114% |
| **UNFOLDED (headline)** | **1.4581337** | 0.0150928 | **3.294%** |

C_kk = −0.5950408 ± 0.0087627, C_rr = −0.3184694 ± 0.0090359, C_nn = −0.5446235 ± 0.0083282.
Entangled under all three conventions (D > 1; paper Eq. 7 form 1.4581337; ATLAS tr[C]/3 =
−0.4860446 < −1/3). All six fixed-axis CHSH statistics negative, as [[chsh-bell-inequality]]
says they must be in this m_tt slice.

Concurrence, faithful vs all-four-defects-fixed (user ruling, plan round 2):
**0.3172751 → 0.2290718**, a −27.8% shift.

Selection funnel on 8,195,408 test events (`analysis/diagnostics.json`): 984,233 pass
`common_selection` (12.01%), 514,163 pass `base_recon_cut` (6.27%). In the quoted slice,
130,239 reco events against 1,652,898 truth events. Pairing accuracy **82.15%**
(366,148 / 445,730). Neutrino target validity `num_invisible_valid == 2` in 34.96%.
`y_p` singularities in the r̂ construction: **zero** at all three levels.

Training: all 60 epochs ran; best val at **epoch 33** (`val 1.2612`), epoch 59 finished at
`val/loss 1.26434` — the budget was not the binding constraint, the plateau was
(`logs/run_58054608.out`).

## Decisions and their drivers

| Decision | Chosen | Driver |
|---|---|---|
| Unfolding in scope | yes, RooUnfoldSvd k=5 reproduced | user ruling (round 1 A) |
| Epoch budget | 60, not the published 300 | user ruling (round 1 B); 300 could not be certified inside the 12 h QOS ceiling, and a wall kill makes the job script skip prediction entirely (`job_submit_tt2l_spincorr_repro.sh:128-131`) |
| Response matrix built from the events it unfolds | reproduce faithfully, **no closure test** | user ruling (round 2 OQ2) — result to be labelled a projection |
| Defect treatment | report faithful **and** all-4-fixed | user ruling (round 2 OQ3) |
| Acceptance ("dead `Miss` branch") | reproduce as-is | measured inert before the run — `Fill(NaN,t,w)` ≡ `Miss(t,w)` bit-for-bit (`plan.md` caveat 2) |
| Network | `share/network/network-20M.yaml` with `Assignment.encode_event_token: true` | diffed per section; body block byte-identical to the reference, the one live difference overridden ([[P-004]]) |
| Options include | `share/options/options.yaml` | keeps `InvisibleInputProjector` in the optimizer groups — the module the reference `configs_TT2L/options.yaml` silently freezes ([[P-011]]) |
| Both normalization files | `train/normalization.pt` for train **and** predict | the head emits train-normalized units ([[P-013]]); a deliberate deviation from the reference, recorded |
| Prediction split | `test_indexed/`, unsharded, in the same job | `row_index` is the only key that restores input order after Ray `streaming_split`; the pre-authorised shard fallback was not needed |
| `Num_raw_ents` | 8,195,408 counted, not the cutflow's 8,200,000 | [[P-007]]; quantified as a 0.056% weight shift that cancels in D entirely |

## Failures

1. **The archived predict config is not the config that ran.**
   `config/predict_tt2l_spincorr_repro.yaml` sets
   `model_checkpoint_load_path: .../ckpts/last.ckpt`, and
   `job_submit_tt2l_spincorr_repro.sh:134` passes exactly that file to `predict.py` with no
   rewriting step anywhere in the script (`grep -i ckpt` on it returns nothing). But the run
   log shows `Loading checkpoint from model_checkpoint_load_path:
   .../ckpts/epoch=33_train=1.2712_val=1.2612.ckpt`
   (`logs/run_58054608.out:22772`). The config was edited between generation and submission and
   the archive kept the pre-edit copy. The right checkpoint was used — [[P-001]] was satisfied —
   but the archive alone cannot prove it, and a reader who trusted the config would reproduce a
   different run. → [[P-015]] ADD

2. **The reco leg is starved, and that — not the model — is where ΔD goes.**
   6.27% of test events survive `base_recon_cut`; the quoted slice keeps 130,239 reco events
   against 1,652,898 truth events, an 8:100 ratio (`analysis/diagnostics.json`). Stage B logs
   it directly: `truth integral=2700600.0 reco integral=169430.1` for every one of the 15
   parameters (`logs/stages_abcd_58131499.out`). The shipped `test/` split carries **no
   preselection at all** (`cut_0: all`, 100%) while `train/`+`val/` carry the full dilepton
   cutflow, so `common_selection` alone removes 88% before the kinematic cuts start. σ_D is set
   by the events that reach the reco histogram, so comparing this ΔD against a published one is
   only meaningful at matched acceptance. → [[P-017]] ADD

3. **A fourth, previously uncatalogued defect in the released concurrence — and it is the only
   one of the four that moves anything.** `core.py:57-66` computes
   `max(0, λ₁ − λ₂ − λ₃ − λ₄)` on the eigenvalues of R = √ρ · ρ̃ · √ρ; Wootters requires
   `max(0, √λ₁ − √λ₂ − √λ₃ − √λ₄)`. The run's own eigenvalues (`analysis/results.json`,
   `R_eigenvalues`) settle it arithmetically: the faithful and all-fixed variants return the
   *same* eigenvalues to 6 significant figures (0.377650 vs 0.377650), so defects 1 and 2 —
   the C_nr/C_nk swap and the A/B Kronecker-slot swap — contribute nothing here, exactly as
   expected when the off-diagonal C terms are consistent with zero. The entire
   0.3172751 → 0.2290718 shift is the missing square roots. → tooling fact, propagated to
   [[evenet-tt2l-qc-study-code-2026]] and [[spin-correlation-matrix]]

4. **`RooUnfold-build/`'s installed headers are all broken symlinks** into a path that no longer
   exists, and its generated `setup.sh` is stale with it; only `RooUnfold-install/` is
   relocation-safe (`plan.md` §U1). Found before the run, not during — but it is the kind of
   thing that produces an unreadable cling error rather than a clean failure, and
   [[r-0003]] records the build tree as the one to load from.

5. **The published RooUnfold rung is passable, and the wiki says it is not.** The checkout is
   the **official** `https://gitlab.cern.ch/RooUnfold/RooUnfold.git` at master `f9fd812` with a
   clean tree — not `ssh://git@gitlab.cern.ch:7999/yulei/RooUnfold.git`, the personal fork the
   wiki names as requiring a CERN account. Upstream `RooUnfoldSvd` + `Hunfold(2)` provide
   everything `unfold.py` calls, and the public `rootproject/root:latest` image (ROOT 6.38.00,
   GCC 15.2.0) is an exact match to the `CMakeCache.txt` build compiler. Silent private patches
   in the fork remain unexcludable. → tooling fact, propagated to [[root-roofit]] and
   [[evenet-tt2l-qc-study-code-2026]]

## Confirms / contradicts

**Confirms [[P-005]] in-run, which no previous episode could do.** Three earlier runs inferred
that the unfolded central value is pinned to truth from the fact that D agreed across them to
5×10⁻⁹ while their models differed. This run measures it directly: the response matrix's own
truth-axis projection, in the same 20 bins as the unfolded histogram, gives
D = 1.458133533 against the unfolded 1.458133676 — **agreement to 1.4×10⁻⁷**, while the
reco-level D sits at 1.807, 24% away. The unfolding does not recover D from the reconstruction;
it recovers the truth leg it was built from. The four runs together:

| | ep-0001 | ep-0002 | ep-0003 | ep-0004 (this) |
|---|---|---|---|---|
| train events | 2,950,467 | 2,950,467 | 44,257 | 2,950,467 |
| epoch budget | 300 | 300 | 300 | **60** |
| checkpoint | ep 32, val 1.2621 | ep 21, val 1.2595 | ep 213, val 1.4036 | ep 33, val **1.2612** |
| D | 1.4581336756 | 1.4581336748 | 1.4581336798 | 1.4581336759 |
| σ_D | 0.0152309 | 0.0150774 | 0.0162505 | **0.0150928** |
| ΔD | 3.32% | 3.291% | 3.547% | **3.294%** |
| pairing accuracy | — | 82.30% | 80.96% | **82.15%** |
| GPU-h productive | 68.7 | 84.6 | 69.2 | **73.9** |

Total spread in D across four runs: **5.0×10⁻⁹**. The parton-level D is bit-identical to
ep-0002 and ep-0003 (1.4580197326150803), as it must be — it never touches the model.

**Confirms [[P-006]] a fourth time** on the `Miss` branch, and extends it: the same
"test the claimed consequence" habit applied to the *concurrence formula* is what surfaced
Failure 3. A defect list is a hypothesis set, not a finding set.

**Contradicts [[unfolding]] line 75**, which still asserts the response matrix carries no
acceptance correction. Four measurements now say otherwise; the source page was annotated after
ep-0001 and the concept page was not. Fixed in this pass.

**Contradicts [[root-roofit]] and [[evenet-tt2l-qc-study-code-2026]]'s "one broken rung"** on
its mechanism — see Failure 5. The rung is real as a *documentation* problem (the README names
the fork, `unfold.py:10` hard-codes a macOS `.dylib`) and not as an *access* problem.

**On the playbook itself.** This plan was approved 2026-09-07, before `playbook.md` existed, and
its "Wiki consulted" section records no playbook read. It nonetheless independently satisfies
**13 of the 14** entries — best-val checkpoint, `--load_all` dropped, checkpoint head inventory,
per-section network diff, counted rows over shipped cutflow, validity mask in `extra_save`,
correlation caveat stated, per-stage container check, optimizer-group check, normalization-file
choice, archived validation output. That is evidence the entries are *valid* (independent
rediscovery), and simultaneously a caution: a rule a careful planner rederives every time buys
less at plan time than its count suggests. Recorded, not acted on.

## Deltas emitted

| Op | Target | Content |
|---|---|---|
| ADD | [[P-015]] | archive the config the job actually read, not the template it was generated from |
| ADD | [[P-016]] | recompute the observable from the response matrix's own truth leg and report it beside the unfolded one |
| ADD | [[P-017]] | quote the reco-leg acceptance next to any unfolded uncertainty before comparing it to a published one |
| EDIT | [[P-012]] | the shard trigger is wall-clock headroom as much as payload size |
| UPVOTE | [[P-001]] [[P-002]] [[P-003]] [[P-004]] [[P-005]] [[P-006]] [[P-007]] [[P-008]] [[P-009]] [[P-010]] [[P-011]] [[P-013]] [[P-014]] | independently rediscovered without reading the playbook |
| ADD | recipe [[r-0004]] | full statistics at a 60-epoch budget, single-job train+predict |

## Artifact note

`artifacts:` points at the slim archive: `plan.md` (566 lines, Rev. 2 as approved), the three
config YAMLs, the multi-node job script, all 10 stage scripts, `analysis/` (15 `unf_*.npz`,
`parton.npz`, `nu_resolution.npz`, `results.json`, `diagnostics.json`, `summary.txt`, 3 PNGs),
and `logs/` including 16 rank logs, `merge_predictions.log` and `verify_reconverted.log`.
Excluded: `output/predicted.pt` and `output/reconverted.pt` (17.8 GB) and `ckpts/`.
The predict config in this archive is superseded by the run log — see Failure 1.

## Related
[[quantum-entanglement-in-collider-events]] · [[unfolding]] · [[spin-correlation-matrix]] ·
[[helicity-basis]] · [[evenet]] · [[evenet-tt2l-qc-study-code-2026]] ·
[[evenet-foundation-model-2026]] · [[root-roofit]] · [[r-0004]] ·
[[ep-0001-hsu-bench3-helicity-repro]] · [[ep-0002-tt2l-qc-entangle]] · [[ep-0003-hsu-1p5pct-repro]]
