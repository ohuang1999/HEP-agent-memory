---
title: "ep-0001 — EveNet Benchmark 3 reproduction (helicity basis)"
type: episode
task: tt2l-quantum-correlation
run: hsu_bench3_helicity_repro / evenet_full_a4_ep300
date: 2026-09-04
mode: independent
artifacts: /global/cfs/cdirs/m2616/ohuang/HEP-agent-memory/archive/run/hsu_bench3_helicity_repro/
commits:
  pipeline: unavailable
  wiki: 8ae4f72
  playbook: none
heads: [Assignment, TruthGeneration]
outcome: success
cost:
  gpu_hours: 68.7          # 16 x A100, elapsed 04:17:31 (Slurm 57855729); 12:00:00 requested
  wall: "04:17:31"
scores:
  process: {open_questions: 8, post_approval_rulings: 0, stage_retries: null}
  ml:      {ckpt_epoch: 32, val_loss: 1.2621}
  physics: {D: 1.4581336755747247, sigma_D: 0.015230920911279018, delta_D_pct: 3.32,
            concurrence_as_published: 0.3172751, concurrence_corrected: 0.2290718,
            rho_psd: true}
verified_by: cross-run
tags: [episode, evenet, unfolding, entanglement]
created: 2026-09-08
updated: 2026-09-08
confidence: high
---

# ep-0001 — EveNet Benchmark 3 reproduction (helicity basis)

**One-line:** Reproduced [[evenet-tt2l-qc-study-code-2026]]'s t̄t quantum-correlation
benchmark bug-for-bug on the full training split, and got a D consistent with entanglement
but a ΔD roughly twice the published figure.

## Outcome

Unfolded, m_tt < 400 GeV, helicity basis, as-published conventions:

| Quantity | Value |
|---|---|
| D = \|C_kk + C_rr\| − C_nn | **1.45813 ± 0.01523** (entangled, D > 1) |
| ΔD = σ_D/(D−1) | **3.32%** — against the paper's 1.59% at full statistics |
| C_kk, C_rr, C_nn | −0.59504, −0.31847, −0.54462 |
| Concurrence (as published) | 0.31728 ± 0.00504 |
| Concurrence (4 defects fixed) | 0.22907 |

σ_D is the released code's one-at-a-time ±1σ quadrature, **extended from its native two
terms to the three diagonal C entries D is built from** (`synth/scripts/stageC.py:139-141`).
That extension is a choice the released code never makes; see [[P-009]].

## Decisions and their drivers

| Decision | Chosen | Driver |
|---|---|---|
| Heads | Assignment + TruthGeneration only | matches the released `Train_example.yaml` (per [[evenet-tt2l-qc-study-code-2026]]) |
| Defect treatment | reproduce all four, emit a labelled corrected concurrence alongside | user ruling; "strictly their pipeline" |
| Basis | helicity | the released code's; the beam-basis objection (per [[helicity-basis]]) is not addressed here |
| GPUs | 16 across 4 nodes | the paper's Table II records 16 GPUs for this task |
| σ_D | three-term quadrature | extension of the code's own two-term convention |

## Failures

1. **The wiki's stated consequence of the acceptance-correction defect was wrong.**
   `unfold.py`'s guard `truth_val != np.nan` is indeed always true, so `RooUnfoldResponse.Miss()`
   is unreachable — but measuring what ROOT actually does showed `Fill(NaN, truth, w)` places the
   entry in the x-overflow of `Hresponse` while still filling `Htruth`, which is what `Miss()`
   would have achieved. The acceptance correction is effectively applied anyway. Found only by
   running RooUnfold inside `rootproject/root:latest`, not by reading either the paper or the wiki.
   → [[P-006]]

2. **A fourth defect, absent from the wiki.** The Wootters concurrence omits the square roots:
   the code takes eigenvalues of `R` directly instead of `√λ`. Materially changes the concurrence
   (0.317 → 0.229) and nothing else.

3. **Shipped metadata disagreed with shipped data.** `cutflow_summary.txt` claims 8,200,000 test
   events; the parquet holds 8,195,408. The luminosity weight moves by +0.056%. Harmless here
   because it is a common factor, but it propagates silently. → [[P-007]]

4. **RooUnfold cannot run in the analysis image.** `evenet:1.5` has no ROOT at all, forcing a
   two-container analysis with an `.npz` handoff (the fallback image has numpy only). → [[P-010]]

5. **`analysis.py:394` has the unfolded D commented out**, so it had to be recomputed from the
   returned result dict rather than read off.

## Deltas emitted

| Op | Target | Content |
|---|---|---|
| ADD | P-005 | a self-built response matrix pins the unfolded value to truth |
| ADD | P-006 | test a defect's claimed consequence before reproducing or fixing it |
| ADD | P-007 | shipped data beats shipped metadata; state the discrepancy |
| ADD | P-009 | state the correlation caveat on any quadrature uncertainty |
| ADD | P-010 | check container capability per stage |
| ADD | recipe [[r-0001]] | the full-statistics 20M-backbone configuration |

## Confirms / contradicts

- **Contradicts [[unfolding]] / [[evenet-tt2l-qc-study-code-2026]]** on the *consequence* of the
  dead `Miss` branch. The branch is dead (agreed); the acceptance correction is not lost
  (measured here). The wiki page still states the stronger claim.
- **Confirmed by [[ep-0002-tt2l-qc-entangle]]**: an independent fine-tune reproduced D to
  1.4581336748 vs this run's 1.4581336756 — agreement to ~8×10⁻¹⁰, while σ_D differed by 1%.
  See that episode for what this implies.

## Artifact note

`artifacts:` points at the **slim archive** — plan, configs, job scripts, all rank logs,
analysis scripts and their `work/` outputs (`result.json` / `stageC_results.json` / `.npz`).
Excluded: `output/*.pt`, `ckpts/*.ckpt`, `predict/`, `ray_results/` — multi-GB tensors that
no claim on this page quotes directly. Those remain in the live pipeline run directory
(`evenet-agent/EveNet-Full/run/<run>/`) for as long as it exists.

## Related
[[quantum-entanglement-in-collider-events]] · [[unfolding]] · [[spin-correlation-matrix]] ·
[[evenet-tt2l-qc-study-code-2026]] · [[r-0001]] · [[ep-0002-tt2l-qc-entangle]]
