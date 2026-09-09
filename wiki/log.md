---
title: Log
type: meta
updated: 2026-09-01
---

# Log

Append-only. Newest at the bottom. Entry prefix is exact: `## [YYYY-MM-DD] verb | title`.
Recent activity: `grep "^## \[" wiki/log.md | tail -5`

## [2026-08-19] refactor | Wiki initialized
- scaffolded `raw/`, `wiki/`, `tools/`, templates, schema in `CLAUDE.md`
- pattern from `llm-wiki.md` (Karpathy gist)
- domain set to: agentic AI
- next: add first source to `raw/`

## [2026-08-19] refactor | Domain retargeted to agentic AI for HEP
- `CLAUDE.md`: domain is now the two-halves framing (physics + methods, bridged)
- added schema convention: every physics source page carries an `## Automation surface` section
- rationale: the wiki's subject is agentic AI *applied to* HEP, so physics sources are read for their workflow surface as well as their results

## [2026-08-19] ingest | ATLAS, A detailed map of Higgs boson interactions (Nature, 2022)
- raw: `raw/2022-07-atlas-higgs-boson-interactions-map.md` + 7 figures in `raw/assets/`
- created sources: `atlas-higgs-run2-combination-2022`
- created entities: `higgs-boson`, `atlas-experiment`, `lhc`, `cern`, `cms-experiment` (stub), `hepdata`, `root-roofit`
- created concepts: `standard-model`, `signal-strength`, `kappa-framework`, `simplified-template-cross-sections`, `profile-likelihood-ratio`, `systematic-uncertainty-dominance`, `higgs-self-coupling`, `ml-in-hep-analysis` (bridge)
- rewrote `overview`, `synthesis`, `index`
- notable: global signal strength μ = 1.05 ± 0.06; WH/ZH/ttH+tH newly observed; κ_V = 1.035 ± 0.031, κ_F = 0.95 ± 0.05
- notable: systematics now exceed statistics for the best-measured parameters — the thesis in [[synthesis]] builds on this
- caveat: a Correction (doi:10.1038/s41586-022-05581-5, 2022-12-06) exists and has **not** been retrieved
- caveat: raw extraction initially dropped all display equations, including μ; source file was regenerated before ingest

## [2026-08-23] query | How to benchmark an agent-memory contribution in HEP
- question: user is writing a paper on agentic AI for HEP whose novelty is agent memory; asked how to benchmark it
- pages: created `questions/benchmarking-agent-memory-in-hep`; updated `concepts/ml-in-hep-analysis` (new Evaluation section, inbound link), `index`
- answer shape: memory-ablation ladder on a fixed scaffold (incl. cost-matched full-context arm), multi-episode HEP task suite, memory-specific metrics (retention curve, causal ablation, contradiction handling), paired-seed statistics
- notable: **the answer is almost entirely unsourced inference** — the wiki still has zero methods-side sources, so eval-design claims and all named external benchmarks/frameworks are unverified from within the wiki
- notable: the ATLAS Correction (2022-12-06), still unretrieved, doubles as a natural test case for memory update-under-contradiction
- gap reinforced: ingest something real on agent memory / agent evaluation before this page is cited

## [2026-08-23] ingest | Severi et al., Quantum tops at the LHC: from entanglement to Bell inequalities (EPJC 2022)
- raw: `raw/2021-10-severi-quantum-tops-entanglement-bell.md` (arXiv:2110.10112v2 PDF text layer, PyMuPDF; figures not extracted)
- created sources: `severi-quantum-tops-entanglement-2022`
- created entities: `top-quark`, `monte-carlo-generator-stack`
- created concepts: `spin-correlation-matrix`, `quantum-entanglement-in-collider-events`, `chsh-bell-inequality`, `unfolding`, `fast-detector-simulation`
- updated: `lhc`, `atlas-experiment`, `cms-experiment`, `root-roofit`, `standard-model`, `systematic-uncertainty-dominance`, `profile-likelihood-ratio`, `ml-in-hep-analysis`, `atlas-higgs-run2-combination-2022`, `overview`, `synthesis`, `index`
- notable: entanglement marker |C_kk + C_rr| − C_nn > 1 reaches >5σ at threshold and 4–5σ at high pT with Run 2's 139 fb⁻¹; CHSH via √2|−C_rr + C_nn| only ~2σ at 3 ab⁻¹
- notable: **contradicts** Fabbrichesi, Floreanini & Panizzo (PRL 127, 161801) on Bell-test feasibility — traced to upward bias in λ+λ′ (same events pick the axes and evaluate the inequality) and to sensitivity lost in unfolding
- notable: **tension with [[atlas-higgs-run2-combination-2022]]** — statistical-only uncertainties here vs systematics-dominated there; `systematic-uncertainty-dominance` rewritten to scope the claim to mature measurements rather than to HEP generally
- notable: zero ML anywhere in the paper despite a hard inference problem; recorded as a negative datapoint on `ml-in-hep-analysis`
- notable: no HEPData, no Zenodo, no code, no tool versions — reproduction means rebuilding a fully public stack from prose, which makes it a well-posed agent benchmark
- caveat: systematic uncertainties explicitly out of scope in the source; ttV/diboson/fakes/Z+jets backgrounds neglected as "a few percent" on the collaborations' authority

## [2026-08-23] lint | Post-ingest health check (29 pages)
- mechanical: `tools/wiki-lint` clean — 0 broken links, 0 orphans, 0 missing frontmatter, 0 stale pages, 0 un-ingested raw files
- fixed: `index` concept count (12 → 13); added `top-quark` cross-link from `higgs-boson` (ttH coupling)
- graph: hubs are `atlas-higgs-run2-combination-2022` (23 inbound), `severi-quantum-tops-entanglement-2022` (19), `systematic-uncertainty-dominance` (16), `unfolding` (14); thinnest are `cern` (5, stub) and `benchmarking-agent-memory-in-hep` (3, unsourced)
- contradictions verified as recorded on both sides: statistical-vs-systematic uncertainty regimes (`systematic-uncertainty-dominance` ↔ both source pages); Bell-test feasibility vs Fabbrichesi et al. (one side only — the wiki holds the rebuttal, not the original)
- concepts recurring without a page: **HL-LHC** (10 pages, only a row in `lhc`), **real-time trigger / online selection** (6 pages) — flagged, not created
- gaps proposed: (1) anything on LLM agents or agent memory in scientific workflows — now blocking `benchmarking-agent-memory-in-hep`; (2) simulation-based inference / unfolding-free measurement; (3) ATLAS or CMS experimental ttbar entanglement result; (4) CMS companion Higgs paper; (5) the 2022-12-06 ATLAS Correction

## [2026-08-24] ingest | Hsu et al., EveNet: A Foundation Model for Particle Collision Data Analysis (arXiv:2601.17126)
- raw: `raw/2026-01-hsu-evenet-foundation-model.md` (arXiv PDF text layer, 26 pages, PyMuPDF via uv; figures not extracted — Figs 3-8 are plots whose numbers survive only where the body text quotes them)
- created sources: `evenet-foundation-model-2026`
- created entities: `evenet`, `cms-open-data`, `spanet`, `nersc-perlmutter`
- created concepts: `foundation-models-in-hep`, `hybrid-pretraining-with-simulation-labels`, `particle-cloud-event-representation`, `weakly-supervised-anomaly-detection`, `significance-improvement-characteristic`
- updated: `ml-in-hep-analysis` (substantial — scaffold status lifted to half-fed), `unfolding`, `quantum-entanglement-in-collider-events`, `spin-correlation-matrix`, `systematic-uncertainty-dominance`, `fast-detector-simulation`, `monte-carlo-generator-stack`, `cms-experiment`, `top-quark`, `hepdata`, `lhc`, `higgs-boson`, `overview`, `synthesis`, `index`
- notable: **the wiki's first methods-side source.** The gap flagged by every prior lint and by `benchmarking-agent-memory-in-hep` is now half closed — ML half fed, agent half still empty
- notable: event-level foundation model, PET backbone (18.8M encoder), pretrained on 543M of 2.93B Delphes events with a hybrid SSL + physics-supervised objective; 512 A100 at NERSC Perlmutter; open weights (HuggingFace) + code (GitHub)
- notable: **lands on the wiki's existing physics** — same observable D = |C_kk + C_rr| − C_nn as `severi-quantum-tops-entanglement-2022`; ΔD = 1.59%, a 70% improvement on its 5.3% benchmark, achieved by fixing *reconstruction* (lepton–quark pairing 24% → 48% at 1.5% statistics, plus diffusion-based neutrino inference)
- notable: **tension with [[unfolding]] and [[ml-in-hep-analysis]]** — EveNet still unfolds each C_ij despite having every tool to skip the inversion. Two papers four years apart, one diagnosing unfolding as the bottleneck, neither taking the simulation-based-inference route. Recorded on `unfolding`
- notable: **third systematics regime** added to `systematic-uncertainty-dominance` — systematics as robustness of a learned function (JES/MET pseudo-experiments, ~5× more stable than scratch, no retraining), which is *not* the same as a smaller quoted uncertainty; the authors disclaim being uncertainty-aware
- notable: calibration diagnostic (force exact two-body kinematics, measure the correction: 11–16% pretrained vs 75% scratch, with the scratch significance collapsing 7σ-class → 1.45σ) is the wiki's first concrete example of a cheap known-answer check that catches a plausible-looking wrong number
- notable: honest negative result — parameterised training (mass as input feature), the field's standard mass-scan trick, *loses* to per-point fine-tuning for both EveNet and XGBoost
- notable: best disclosure of any source here — weights + datasets on HuggingFace, code on GitHub, 121 per-sample CMS Open Data DOIs; only pretraining configs are "upon request". Contrast `severi-quantum-tops-entanglement-2022` (nothing) and `atlas-higgs-run2-combination-2022` (configs on request)
- caveat: quantum-correlation and exotic-Higgs results are simulation-only; detector and modelling systematics explicitly "beyond the scope of this work"
- caveat: no agent, no LLM, no memory anywhere in the paper. Authors' own closing line — models of this class "may serve as building blocks for autonomous analysis systems" — is the closest the wiki has to an agentic claim from a source

## [2026-08-24] lint | Post-ingest health check (39 pages)
- mechanical: `tools/wiki-lint` clean — 0 broken links, 0 orphans, 0 missing frontmatter, 0 stale pages, 0 un-ingested raw files
- fixed: `index` counts (sources 2→3, entities 9→13, concepts 13→18) and per-page source counts for the 11 pages the ingest touched; refreshed one-liners for `higgs-boson`, `top-quark`, `cms-experiment`, `hepdata`, `unfolding`, `fast-detector-simulation`, `quantum-entanglement-in-collider-events`, `systematic-uncertainty-dominance`
- graph: hubs are now `evenet-foundation-model-2026` (24 inbound) tied with `atlas-higgs-run2-combination-2022` (24), then `severi-quantum-tops-entanglement-2022` (20), `systematic-uncertainty-dominance` (19), `ml-in-hep-analysis` (18); thinnest remain `cern` (7, stub), `nersc-perlmutter` (6, new), `benchmarking-agent-memory-in-hep` (4, still unsourced)
- contradictions verified as recorded on both sides: uncertainty regimes now three-way on `systematic-uncertainty-dominance` (nuisance-parameter / out-of-scope / learned-function robustness); unfolding-vs-reconstruction bottleneck recorded on `unfolding`, `quantum-entanglement-in-collider-events` and the source page; Bell-test feasibility unchanged (still one-sided)
- superseded: `synthesis`'s "frontier HEP is less ML-saturated than assumed" downgraded to *largely superseded* — the 2021 silence now reads as a publication-date artefact, not a property of the field
- concepts recurring without a page: **HL-LHC** (11 pages), **fine-tuning strategy / adapters / partial freezing** (10), **diffusion generative models** (8), **real-time trigger** (7), **simulation-based inference** (6 — but only ever as a gap, no source supports it). Flagged, not created
- gaps proposed, in priority order: (1) **anything on LLM agents, agent memory, or autonomous experimentation in science** — now the only entirely unfed half of the stated domain, and still blocking `benchmarking-agent-memory-in-hep`; (2) simulation-based inference / unfolding-free measurement, now sharpened by two sources four years apart neither of which drops the inversion; (3) a second, independent HEP foundation model, since everything on `foundation-models-in-hep` rests on one paper whose authors designed its own ablations; (4) the SPANet paper itself, currently known only through a successor's benchmark table; (5) the experimental ATLAS/CMS t̄t entanglement result; (6) the 2022-12-06 ATLAS Correction, still unretrieved

## [2026-08-30] lint | Post-injection health check (39 pages, 4 raw sources)
- raw injected (human-requested): `raw/2025-07-atlas-exotic-higgs-decays-4b-6b.md` — ATLAS, *Search for decays of the Higgs boson into scalar particles decaying into four or six b-quarks*, arXiv:2507.01165v2, Phys. Rev. D 112 (2025) 072005, CC BY 4.0. PDF text layer via PyMuPDF/uv; pages 1–49 kept, author list (50–67) dropped, 15 figures not extracted. **Not ingested** — no wiki page yet
- mechanical: `tools/wiki-lint` clean — 0 broken links, 0 orphans, 0 missing frontmatter, 0 stale (>90d) pages; 1 un-ingested raw file (the above) on the first run
- tool caveat: `wiki-lint`'s "raw sources not yet ingested" check is a bare filename `grep` over `wiki/`, so **this very log entry silences it** — the second run reports 0 un-ingested files while `2025-07-atlas-exotic-higgs-decays-4b-6b.md` still has no source page. Not patched (tooling change, needs a human call)
- fixed: `log` frontmatter `updated:` 2026-08-23 → 2026-08-30 (had trailed its own entries)
- graph unchanged since 2026-08-24: hubs `evenet-foundation-model-2026` (71 link mentions), `severi-quantum-tops-entanglement-2022` (68), `unfolding` (37), `atlas-higgs-run2-combination-2022` (37), `ml-in-hep-analysis` (32); thinnest `benchmarking-agent-memory-in-hep` (5, still unsourced), `nersc-perlmutter` (8), `cern` (9, stub)
- notable: the injected source is a **direct collision with [[evenet-foundation-model-2026]]** — EveNet's exotic-Higgs benchmark is H→aa, a→bb̄, the same channel ATLAS searches here with a per-mass-point XGBoost BDT. First chance in this wiki to compare a foundation-model benchmark against the real experimental analysis of the same final state, including EveNet's negative result that mass-parameterised training loses to per-point training — which is exactly what ATLAS does (per-mass-hypothesis BDTs)
- notable: it is also the wiki's first **null-result search** page-to-be (95% CL upper limits, no excess), a genre absent from the three existing sources (measurement, projection, benchmark)
- notable: no HEPData, Zenodo, or code reference found in the extracted text — worth verifying against the ATLAS record before the source page asserts it
- concepts recurring without a page (counts over 39 pages): **HL-LHC** (11), **fine-tuning strategy** (10), **BDT/XGBoost as the incumbent classifier** (9 — sharpened by the new source), **diffusion generative models** (8), **real-time trigger** (7), **simulation-based inference** (6, still only ever as a gap), **heavy-flavour tagging** (6, newly load-bearing), **exotic Higgs decays / hidden-sector scalars** (5). Flagged, not created
- gaps proposed, in priority order: (1) **still zero agent/LLM-memory sources** — the only entirely unfed half of the domain, still blocking [[benchmarking-agent-memory-in-hep]]; (2) ingest the injected ATLAS search itself; (3) simulation-based inference / unfolding-free measurement; (4) a second, independent HEP foundation model; (5) the SPANet paper; (6) the experimental ATLAS/CMS t̄t entanglement result; (7) the 2022-12-06 ATLAS Correction, still unretrieved

## [2026-08-30] ingest | ATLAS, Search for H → 2a / a₁a₂ → 4b / 6b in ZH production (arXiv:2507.01165)
- raw: `raw/2025-07-atlas-exotic-higgs-decays-4b-6b.md` (injected earlier the same day; arXiv v2 PDF text layer, PyMuPDF via uv, pages 1–49, author list and figures excluded)
- created sources: `atlas-exotic-higgs-4b-6b-2025`
- created entities: `dexter`, `trexfitter`
- created concepts: `heavy-flavour-tagging`, `exotic-higgs-decays`, `cls-limit-setting`, `look-elsewhere-effect`
- updated: `ml-in-hep-analysis` (substantial), `systematic-uncertainty-dominance` (substantial — maturity framing corrected), `foundation-models-in-hep`, `particle-cloud-event-representation`, `profile-likelihood-ratio`, `signal-strength`, `standard-model`, `fast-detector-simulation`, `higgs-boson`, `top-quark`, `atlas-experiment`, `lhc`, `cms-experiment`, `hepdata`, `root-roofit`, `monte-carlo-generator-stack`, `spanet`, `evenet`, `evenet-foundation-model-2026`, `atlas-higgs-run2-combination-2022`, `overview`, `synthesis`, `index`
- notable: **the wiki's first null-result search** — 140 fb⁻¹, ZH, three signal models, m_a 12–60 GeV; 95% CL limits 4–25% (H→2a→4b), 24–38% (a₁a₂→4b), 10–20% (a₁a₂→3a₁→6b); largest deviations local 2.83σ → global 2.04σ (m_a = 25 GeV) and 3.28σ → 2.57σ at (50,70) GeV. First use of the 0ℓ (Z→νν) channel, worth ~15% at low mass
- notable: **matched pair with [[evenet-foundation-model-2026]]** — this is EveNet's Benchmark 2 final state (H→aa→4b) done on real data with a full systematic budget. The wiki now holds both ends; it cannot compare them (max-SIC on simulation vs a CL limit on data)
- notable: **the ML-saturation question is settled.** Seven trained models run before the analysis reaches its own classifier (DeXTer, DL1r, TC-LVT, a Huber-loss mass regression, a global-NN jet calibration, multivariate JVT, a deep-sets quadruplet selection NN). The constraint on HEP ML is not appetite but **calibratability** — every component's efficiency is measured in data and enters the likelihood as nuisance parameters (45 DL1r b-jet variations; 12 DeXTer eigenvectors). Recorded as the sharpest open challenge to `foundation-models-in-hep`
- notable: **Table 10 puts both uncertainty regimes in one analysis.** m_a = 12 GeV: 0ℓ stat-only 0.060 → observed 0.12 (×2.0), 2ℓ 0.029 → 0.039 (×1.34); m_a = 25 GeV: 0ℓ ×2.5, 2ℓ ×1.11. `systematic-uncertainty-dominance` rewritten — the axis is the channel and what its sensitivity rests on, **not** the field's maturity as previously framed
- notable: in the systematics-limited regime the limit is capped by DeXTer efficiency and Z+jets/tt̄ heavy-flavour modelling, so **a better classifier would not have improved it** — the wiki's first concrete reason to doubt that methods-side gains translate into published sensitivity *(inference)*
- notable: **convergent design with [[spanet]]/[[evenet]], with no cross-citation either way.** The quadruplet selection NN is per-object-type encoders feeding two nested deep sets (invariant under b↔b̄ and (bb̄)↔(bb̄)). It also **refines EveNet's negative result on parameterised training**: ATLAS parameterises the *assignment* network on m_a but trains the *classifier* per mass point
- notable: a 3.28σ local excess is 2.57σ global — recorded on the new `look-elsewhere-effect` page as a multiple-comparisons hazard for any agent that searches analysis configurations against a data-evaluated metric. Blinding before anything else *(inference)*
- notable: richest inventory of the **judgement layer** in the wiki — ZH over WH, the b-object abstraction, abandoning 6b cascade reconstruction at 1% efficiency, reduced masses, de-correlation choices. Recorded on `ml-in-hep-analysis`
- caveat: **no HEPData, Zenodo, or code reference found anywhere in the extracted text.** Recorded as absence of evidence on `hepdata` and on the source page's Automation surface — figures were not extracted and ATLAS often posts HEPData separately. **Verify before citing either way**
- caveat: the 0ℓ-vs-2ℓ systematics contrast is not a controlled comparison — the channels differ in trigger, background, and in that 0ℓ uses no BDT at all. Flagged inline on both pages
- caveat: 139 vs 140 fb⁻¹ across sources for the same ATLAS Run-2 dataset is a luminosity re-calibration, not a discrepancy. Noted on `lhc`

## [2026-09-01] refactor | wiki-search switched from AND to OR
- `tools/wiki-search`: a page now matches on ANY term, ranked by distinct terms matched then total hits. Pages that would have satisfied the old AND still sort first, but a page matching one term is no longer dropped
- also added `-a` to the greps: `raw/2021-10-severi-quantum-tops-entanglement-bell.md` was being reported as "Binary file matches" with no excerpt, so its content was invisible in results even when it ranked
- updated: `CLAUDE.md` (Query step 1 — OR semantics, plus guidance to cover every axis of a question, not just the method), `README.md` (tools table)
- rationale: a downstream consumer searched `unfolding SVD Tikhonov RooUnfold regularization` in one call. No page contains all five, so the tool returned `no matches` and the caller fell back to `index.md` and read only `wiki/concepts/`. It never opened `wiki/sources/` or `wiki/entities/`, which is where the event selection lives (`severi-quantum-tops-entanglement-2022` line 54: ≥2 jets p_T > 25 GeV, |η| < 2.5, ≥1 b-tagged; exactly 2 opposite-charge isolated leptons p_T > 25 GeV, |η| < 2.5). The analysis was then built on a different, looser cut
- notable: **the failure mode was silent.** AND-with-no-fallback makes an under-specified query indistinguishable from a genuine gap — `no matches` read as "the wiki has nothing on this" when the wiki had it in explicit numeric form. Recall now takes priority over precision; ranking carries the precision instead
- verified: the exact five-term query above now returns `severi-quantum-tops-entanglement-2022` at rank 3 (3/5 terms). Single-term, zero-match and no-argument cases unchanged (`no matches` exit 0; usage exit 1)

## [2026-09-02] ingest | EveNet-HEP/TT2L-QC-Study — released analysis code for the t̄t quantum-correlation benchmark
- raw: `raw/2026-08-evenet-tt2l-qc-study/` — `git clone --depth 1 https://github.com/EveNet-HEP/TT2L-QC-Study`, HEAD `ba0f905` (2026-08-16, "Add learning rates summary table to README"). 12 files, ~2.1k lines. **First raw source that is a directory, and first that is code rather than a document.**
- created sources: `evenet-tt2l-qc-study-code-2026`
- created concepts: `helicity-basis`
- updated: `unfolding` (substantial), `spin-correlation-matrix` (substantial), `quantum-entanglement-in-collider-events`, `chsh-bell-inequality`, `ml-in-hep-analysis` (substantial — surface #3), `foundation-models-in-hep`, `hybrid-pretraining-with-simulation-labels`, `evenet`, `evenet-foundation-model-2026`, `root-roofit`, `hepdata`, `overview`, `synthesis`, `index`
- notable: **this is the executable version of Benchmark 3 of [[evenet-foundation-model-2026]]**, so nothing here is new physics. Its value is that prose becomes literal. Event selection, absent from the paper: exactly 2 opposite-sign leptons and b-jets at p_T > 25 GeV, |η| < 2.47 (leptons) / 2.5 (b-jets), total charge 0, signal region **m_tt < 400 GeV**, normalised to 140 fb⁻¹ × ~19.29 pb
- notable: **the unfolding configuration is now on the record** — `RooUnfoldSvd`, regularisation **k = 5**, `Hunfold(2)`, 20 bins per observable × 4 m_tt bins [0, 400, 500, 800, ∞] flattened to one 80-bin problem, all 15 parameters (6 B_i + 9 C_ij) unfolded separately. **No stability sweep anywhere in the repo**, against [[severi-quantum-tops-entanglement-2022]]'s method × iterations × bins × k grid plus a CMS cross-check. Recorded on `unfolding` and promoted in `synthesis` as the sharpest concrete agentic target the wiki holds *(inference on the agentic reading)*
- notable: **fine-tuning reduces to one learning-rate ratio.** Head LR 5e-5 in all three variants; body LR 5e-5 (Scratch) vs **5e-6** (SSL, Full). Only `Assignment` and `TruthGeneration` heads are `include: true`; everything else off. SSL and Full are fine-tuned identically and differ only in the pretraining checkpoint — a clean isolation; Scratch differs in LR schedule too, so "Scratch is worse" mixes two effects *(inference, noted on `hybrid-pretraining-with-simulation-labels`)*
- notable: **first per-fine-tune compute figure** — ~2 h on 16 × A100 40GB, ~30–40 h on one A100, with the README explicit that the paper's full study is many such runs. Set against the one-off 512-GPU pretraining at [[nersc-perlmutter]]. Recorded on `foundation-models-in-hep`
- notable: the code computes **more than the paper reports** — the full 15-parameter density matrix, Wootters **concurrence**, and three fixed-axis **CHSH** statistics |C_ii ± C_jj| − √2 for all axis pairs. None appear in the paper, and they are quoted only in the m_tt < 400 threshold region where CHSH cannot fire. Recorded as a gap on `chsh-bell-inequality` and `spin-correlation-matrix`
- notable: **estimator convention confirmed across communities.** The code computes C_ij = 9⟨cos θ_A^i cos θ_B^j⟩/(κ_A κ_B) with κ = (+1, −1) — i.e. exactly the C_ij = −9⟨x_ij⟩ that [[severi-quantum-tops-entanglement-2022]] derives four years earlier. One helicity triad built from the top, both leptons projected onto it, the `helicity_m2` code present and commented out. New page `helicity-basis`
- notable: **openness is two axes, not one.** Most re-executable source in the wiki (code + HuggingFace dataset + pinned Docker `avencast1994/evenet:1.5`) and still does not run end-to-end: unfolding needs RooUnfold from `ssh://git@gitlab.cern.ch:7999/...` (CERN account) plus a from-source ROOT build, and `unfold.py:10` hard-codes a macOS `.dylib` path. The **statistics** dependency, not the model, is the reproduction wall. Recorded on `hepdata` and `root-roofit`
- observations from reading the code (verified, not claims the source makes; recorded on the source page and summarised in `synthesis`):
  - `analysis_core/core.py:49-50` — `C['nr']` is paired with σ_z⊗σ_x and `C['nk']` with σ_z⊗σ_y; by the file's own k→x, r→y, n→z mapping the two are interchanged
  - `analysis_core/core.py:36-41` — `B['B*']` occupies the first Kronecker slot and `B['A*']` the second, opposite to the C terms, so the polarisation vectors sit on the wrong subsystem. Consistent with the paper dropping B as negligible for t̄t
  - `analysis_core/unfold.py:61-63, 81-83` — guards written `if truth_val != np.nan` are always true, so `RooUnfoldResponse.Miss()` is unreachable and the response carries migration but **no acceptance correction**
  - none of the three touches the diagonal C_kk, C_rr, C_nn that D is built from; "minor" is itself an inference and is flagged as such in `synthesis`
- notable: **this ingest partially closes the 2026-09-01 refactor's postmortem.** That entry recorded a consumer building an analysis on a looser cut because the event selection was invisible to a five-term AND query. The EveNet-side selection is now written out explicitly on `quantum-entanglement-in-collider-events` and on the source page, in the same numeric form as the Severi cuts
- caveat: no systematic-variation code is present; the paper's JES / soft-MET pseudo-experiments must live in `EveNet-Full` or elsewhere *(gap)*
- caveat: nothing here is agentic. It is, more sharply than the paper was, the substrate an agent would drive

## [2026-09-08] ingest | Afik & Muñoz de Nova — Entanglement and quantum tomography with top quarks at the LHC (EPJ Plus 136:907)
- raw: `raw/2021-09-afik-munoz-de-nova-tops-entanglement-quantum-tomography.md` — arXiv **LaTeX source** of v3 (`https://arxiv.org/e-print/2003.02280v3`, `Entanglement.tex`), body verbatim from `\title` to `\end{document}`; figures (12 .eps) not extracted. Springer HTML is paywalled and redirects through an IdP; the accepted manuscript is arXiv v3. **First raw source captured as LaTeX rather than PDF text or clipped HTML** — cleaner than the PyMuPDF route used for [[severi-quantum-tops-entanglement-2022]], and equations survive intact.
- created sources: `afik-munoz-de-nova-tops-entanglement-2021`
- created concepts: `quantum-tomography`
- updated: `quantum-entanglement-in-collider-events` (substantial), `spin-correlation-matrix` (substantial), `helicity-basis` (**new Contradictions section**), `chsh-bell-inequality`, `top-quark`, `lhc`, `cms-experiment`, `monte-carlo-generator-stack`, `ml-in-hep-analysis`, `overview`, `synthesis` (new six-source position, 4 new claim rows, 2 new live tensions), `index`
- notable: **this is the origin paper of the wiki's best-covered thread.** It is the "earlier Afik & de Nova estimate" that [[severi-quantum-tops-entanglement-2022]] names and confirms, and the ancestor of the observable [[evenet-foundation-model-2026]] and [[evenet-tt2l-qc-study-code-2026]] benchmark against. Ingested **backwards** in time; the value was not new results but conflicts between pages the wiki already held
- notable: **contradiction — basis.** The source argues the [[helicity-basis]] is *invalid* for reconstructing the angular-averaged t̄t state, because the triad co-moves with the top direction; it uses the fixed **beam basis** {x̂, ŷ, ẑ = p̂}, in which C is diagonal with C_x = C_y ≡ C_⊥ and the criterion reads δ ≡ −C_z + 2|C_⊥| − 1 > 0. Three later sources use the helicity basis and none addresses it. **Harmless for entanglement markers** (tr[C] is basis-invariant, which is why all sources agree on >5σ), **unresolved for [[quantum-tomography]]**. Recorded as a `## Contradictions` section on `helicity-basis`, on the source page, on `quantum-tomography`, and in `synthesis` live tensions
- notable: **notation collision, flagged wiki-wide.** "D" = **tr[C]/3**, entangled at **D < −1/3** (this source, and the collaborations' convention) versus "D" = **|C_kk + C_rr| − C_nn**, entangled at **D > 1** (the 2026 sources). The latter is this paper's Δ + 1. In the threshold sign regime tr[C] = −(1+Δ), so D_2021 = −D_2026/3 and the two thresholds coincide *(inference — arithmetic from the two published definitions; neither source states the relation)*. "ΔD" precision figures are **not** interchangeable. Recorded on the source page, `quantum-entanglement-in-collider-events`, `ml-in-hep-analysis` and `synthesis` as a demonstrated failure mode for automated literature synthesis
- notable: **the measurement was gated by a selection, not by precision.** CMS's published D = −0.237 ± 0.011 (4.6%) already beat the 6% relative uncertainty this paper says 5σ needs — and showed nothing, because it applied no upper mass cut. The angular average destroys entanglement above M_c ≈ 2.58 m_t ≈ 446 GeV. Recorded as a fourth role on `cms-experiment`
- notable: **[[quantum-tomography]] is proposed here and has never been performed.** 2 parameters (C_⊥, C_z) under beam-axis symmetry + LO, 4 with B_z^±, 15 in general — plus a **positivity-constrained maximum-likelihood estimation** forcing ρ ⪰ 0, which is what makes it a state rather than 15 expectation values. [[evenet-tt2l-qc-study-code-2026]] unfolds all 15 and skips both the basis and the constraint. Now the wiki's second named "small, checkable thing no released pipeline does", beside the unfolding-regularisation sweep
- notable: physics recorded — gg → t̄t at threshold gives the **spin singlet** (rotationally invariant, hence survives the angular average); q̄q gives a separable beam-aligned mixture; both converge on the maximally entangled triplet at high energy and central angles. So gg dominance at a *pp* collider is a precondition for the measurement, recorded on `lhc`
- notable: proposed selection M_t̄t ∈ [2m_t, 450 GeV] → **~5 × 10⁴ events at 139 fb⁻¹**, 5σ if ΔD/D ≤ 6%. Threshold 2m_t ≈ 346 GeV; critical mass 446 GeV. Compare EveNet's m_tt < 400 GeV signal region, which sits just inside that boundary
- caveat: analytic LO only. No shower, no detector simulation, no [[unfolding]], no backgrounds, no systematics — all explicitly out of scope; the event yield is borrowed from an existing ATLAS measurement rather than simulated. MadGraph + MadSpin appear **only to validate** the closed-form D(M_t̄t) curve, an inversion of the usual dependency recorded on `monte-carlo-generator-stack`
- caveat: **worst disclosure in the wiki** — "all data available upon reasonable request", no HEPData, no code, no Zenodo. The reproducibility trend across sources is non-monotone in both directions
- caveat: no ML, no agents. Its contribution to the methods half is that it defines the target function everything downstream optimises, and names one unclaimed automatable step

## [2026-09-09] refactor | Episodic memory layer added
- schema: `CLAUDE.md` gains a `### Reflect` operation, an `archive`/episodic layer row, `episode`/`recipe` page types, the `run`/`reflect` log verbs, and three new hard rules (7-9)
- created: `wiki/episodes/`, `wiki/recipes/<task>/`, `wiki/playbook.md`, `_templates/episode.md`, `_templates/recipe.md`
- tools: `tools/wiki-episode` (new episode/recipe page), `tools/playbook-apply` (vote arithmetic + audit); `tools/wiki-lint` extended with 8 episodic checks and taught to resolve playbook-entry links (`P-` ids) against playbook headings
- design: three-tier, following the pattern common to the working systems — raw run artifacts (immutable) -> episodes (experience pool) -> playbook (procedural rules, read in full) + recipes (scored configurations, retrieved within a task family). Playbook entries carry an ExpeL-style importance count (init 2, removed at 0); recipes are never deleted, only superseded, keeping losing branches as stepping stones
- **the firewall**: no measured physics result may enter `playbook.md`, enforced by lint. This is what lets the pipeline read procedural memory on every run without violating run isolation. Recipes carry the numbers and are gated behind an explicitly declared `warm-start` mode; episodes expose only their `## Failures` section, on the rule that failures transfer and decisions do not
- notable: propagation to the semantic layer is **off by default** for a reflect — the opposite of an ingest, which touches 5-15 pages

## [2026-09-09] reflect | hsu_bench3_helicity_repro — EveNet Benchmark 3, helicity basis
- artifacts: `evenet-agent/EveNet-Full/run/hsu_bench3_helicity_repro/` (Slurm 57855729, 16 x A100, 04:17:31 = 68.7 GPU-h)
- created: `episodes/ep-0001-hsu-bench3-helicity-repro`, `recipes/tt2l-quantum-correlation/r-0001`
- playbook: ADD P-005, P-006, P-007, P-009, P-010
- result: unfolded D = 1.45813 +- 0.01523 (m_tt < 400, helicity, as-published), **Delta_D = 3.32%** against the paper's 1.59%. sigma_D is the released code's two-term quadrature **extended to three terms** over C_kk, C_rr, C_nn (`synth/scripts/stageC.py:139-141`) — a choice the released code never makes
- notable: **contradicts the wiki on the acceptance-correction defect.** The dead `Miss` branch is real, but measuring ROOT's actual behaviour showed `Fill(NaN, truth, w)` sends the entry to the x-overflow of `Hresponse` while still filling `Htruth` — what `Miss()` would have done. The correction is effectively applied. `unfolding` and `evenet-tt2l-qc-study-code-2026` still assert the stronger claim and need revisiting
- notable: a **fourth** defect not in the wiki — the Wootters concurrence omits the square roots (0.317 as-published vs 0.229 corrected). Touches concurrence only
- caveat: prediction used `last.ckpt`, not the best-val checkpoint

## [2026-09-09] reflect | tt2l_qc_entangle — six-bug treatment matrix
- artifacts: `evenet-agent/EveNet-Full/run/tt2l_qc_entangle/` (Slurm 57929982, 16 x A100, 05:17:25 = 84.6 GPU-h; downstream analysis 2.7 CPU-minutes total)
- created: `episodes/ep-0002-tt2l-qc-entangle`, `recipes/tt2l-quantum-correlation/r-0002`
- playbook: ADD P-001, P-002, P-003, P-004, P-008; UPVOTE P-005, P-009, P-010
- result: **all four bug-treatment variants give bit-identical D = 1.4581336748 +- 0.0150774** (Delta_D = 3.291%). The plan predicted this for five of six bugs but named bug 3 (acceptance correction) as "the one that actually biases D" — it does not, independently confirming ep-0001. Pairing accuracy 82.30%
- notable: **the load-bearing cross-episode finding.** ep-0001 and ep-0002 were planned independently and trained to different checkpoints (epoch 32/val 1.2621 vs epoch 21/val 1.2595), yet D agrees to 8e-10 while sigma_D differs by 1.0%. Unfolded D sits within 1.4e-7 of the truth spectrum in the same binning. Mechanism: the response matrix is built from the events it unfolds, so the central value carries truth, not reconstruction. **The model moves sigma_D, not D** — any "improve the model" experiment on this benchmark must be scored on Delta_D via sigma_D, never on the central value. Recorded as P-005
- notable: the run is a **20M-backbone** reproduction, not architecture-matched — the reference `configs_TT2L/pretrain.yaml` is a 41M from-scratch architecture that will not load the only checkpoint on disk. Any comparison to the published Delta_D must say so
- notable: the pretrained checkpoint contains **no Assignment head**; that head and `InvisibleInputProjector` train from random init, so "pretrained" describes the body only

## [2026-09-09] refactor | Archive slimmed; ttbar_spin removed
- archived (evidence only): `archive/run/hsu_bench3_helicity_repro` (34K), `archive/run/tt2l_qc_entangle` (16K) — plan, configs, job scripts, all 16 rank logs, analysis/synth scripts and their `work/` outputs (`result.json`, `stageC_results.json`, `.npz`). Excluded `output/*.pt`, `ckpts/*.ckpt`, `predict/`, `ray_results/`: ~37 GB of tensors no episode claim quotes. Those stay in the live run dirs under `evenet-agent/EveNet-Full/run/`
- repointed: `ep-0001` and `ep-0002` `artifacts:` now cite the archive copies; both carry an `## Artifact note` stating what the archive does and does not contain
- **deleted: `archive/run/ttbar_spin` (16 GB), at the user's explicit and repeated instruction.** It was never ingested. It held the only closure test on disk (unfolded vs Truth-P per m_tt bin, plus a swap-halves cross-check resolving a 1.5 sigma offset as a fluctuation) and the only amendment record (A1-A21) — so the wiki now has **no episode with `verified_by: closure`** and no baseline for the amendment-count process metric. Both would have to be regenerated by a new run
- consequence for the episodic design: `archive/` remains outside `.claude/`, hence outside `physics-planner`'s read scope. Run isolation is unaffected by any of the above
