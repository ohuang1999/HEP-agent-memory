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
