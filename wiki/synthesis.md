---
title: Synthesis
type: meta
tags: []
created: 2026-08-19
updated: 2026-08-30
confidence: low
---

# Synthesis

The evolving thesis. Opinionated by design; revised as sources arrive.

## Current position

**After four sources: the automation thesis survives, but its target moves again — from "build the model" to "calibrate the model", and the wiki now knows why the field has not simply adopted foundation models.**

[[atlas-exotic-higgs-4b-6b-2025]] is the first source that lets the ML claim and the physics claim be checked against each other, because it is the *same final state* as [[evenet-foundation-model-2026]]'s exotic-Higgs benchmark, done on real data with a full systematic budget. Three things fall out.

**1. The ML-saturation question is settled, and the answer reframes the bottleneck.** The wiki's oldest open question — is frontier HEP less ML-saturated than the methods literature implies? — is answered no. One 2025 search runs seven trained models before it reaches its own classifier: two b-taggers, a soft-vertex finder, a mass regression, a jet-energy calibration, a pileup tagger, and a deep-sets assignment network. The field is not ML-shy.

But every one of them is a **component whose efficiency is measured in data on a known-answer process** — tt̄, Z+g(→bb̄), Z→μμ — corrected by scale factors, and represented in the final likelihood by nuisance parameters (45 variations for DL1r b-jets; 12 eigenvectors for [[dexter|DeXTer]]). *That* is the rule, and it is the sharpest obstacle to [[foundation-models-in-hep]] the wiki holds. A b-tagger can be calibrated in tt̄. What known-answer process calibrates a backbone that eats a whole event and emits a significance? No source here answers, and [[evenet-foundation-model-2026]] explicitly disclaims being uncertainty-aware. See [[heavy-flavour-tagging]].

**2. In the regime that matters, a better classifier buys nothing.** In that search's low-mass 0ℓ channel the observed limit is a **factor 2 worse than the statistical limit**, and the dominant groups are tagger-efficiency and background-modelling uncertainty. No improvement in discrimination moves that number. Foundation-model gains are quoted as max-SIC on simulation; the binding constraint in a real search may sit somewhere those gains do not reach. This is the wiki's first concrete reason to doubt that methods-side improvements translate into published sensitivity *(inference)*.

**3. The judgement layer is now inventoried, not just named.** The previous position argued that if model-building collapses into a fine-tune, the residual human work is analysis *design*. A search exhibits far more of that layer than a measurement does, and this one supplies a list: choose ZH over WH on a background argument; invent the *b-object* abstraction unifying three taggers into one countable quantity; abandon cascade reconstruction in the 6b channel at 1% efficiency and count instead; parameterise the assignment network on mass but train the classifier per mass point; use reduced masses because jet-energy responses correlate; decide which systematics to de-correlate across channels. Each is small, physics-reasoned, and locally checkable in simulation. That combination is what makes the layer a plausible agentic target rather than a wall — and their sheer number, dozens in one paper, is what makes it worth automating.

**One convergence worth recording.** [[evenet-foundation-model-2026]] reports as a negative result that mass-parameterised training loses to per-point training. ATLAS, independently and without citing that literature, parameterises its **assignment** network on m_a while training its **classifier** per mass point. Two communities, opposite directions, the same split. The right question is probably not *whether* to share parameters across a scan but *which stage* should.

**And one hazard the wiki had not seen.** A 3.28σ local excess in that paper is 2.57σ global. An agent that searches analysis configurations against a metric evaluated on data is running an uncontrolled multiple-comparisons procedure with no trials factor available. Any agentic-analysis proposal needs a blinding protocol before it needs anything else. See [[look-elsewhere-effect]].

---

## After three sources (retained, still standing)

**The wiki finally knows what the ML half looks like, and the answer moves the thesis rather than confirming it.**

The headline is that the methods half is no longer empty. [[evenet-foundation-model-2026]] is a real methods paper — open weights, open code, 500M pretraining events, four benchmarks including one on **real collision data** — and it argues for collapsing the per-analysis ML layer into a single pretrained backbone ([[foundation-models-in-hep]]). Crucially it lands on this wiki's *existing* physics: the same dileptonic t̄t entanglement observable D as [[severi-quantum-tops-entanglement-2022]], where it reports a 70% improvement in precision by attacking reconstruction (pairing + neutrinos) rather than the inversion.

**What this does to the automation thesis.** The wiki's working position had been that HEP's bottlenecks are methodological, and that ML/agents are the lever. The ML half of that is now sourced, not inferred — and it is further along than the physics sources suggested. But the consequence is not "the thesis is confirmed"; it is that **the thesis has to move upstream**. If building the analysis's ML model becomes a fine-tune on a public checkpoint, the remaining human work is analysis *design*: choosing the final state, the preselection, which heads to attach, whether to unfold, and what check would catch a plausible-looking wrong number. That is a judgement layer, and it is where an agent would have to operate. See [[ml-in-hep-analysis]].

**One transferable finding.** EveNet's calibration diagnostic — force generated events onto an exact known constraint, and measure how hard you had to push — separated a model that learned physics (11–16% correction) from one that memorised data (75%), and the latter's apparently-fine 7σ-class result collapsed to 1.45σ once the constraint was enforced. This wiki has repeatedly noted that HEP pipelines emit *numbers, not errors* when they go wrong ([[monte-carlo-generator-stack]]). This is the first concrete example of a cheap, known-answer check that catches that failure mode, and it generalises well beyond anomaly detection *(inference)*.

---

**After two sources (retained, still standing): the earlier thesis was right about the direction and wrong about its generality — and the second source hands the wiki its first tractable experiment.**

The position after one source was that HEP's precision frontier had become a methods-and-bookkeeping problem, on the evidence that [[atlas-higgs-run2-combination-2022]] is systematics-limited for everything it measures well. That still holds *for mature measurements*. But [[severi-quantum-tops-entanglement-2022]] is a frontier measurement, and its limits are entirely different: statistical uncertainty, a 12% reconstruction efficiency, and above all [[unfolding]], which the authors name as the thing that turns a comfortable signal into a 2σ non-result. Same field, opposite bottleneck.

The revised claim is narrower and more useful: **HEP's bottlenecks are methodological in both regimes, but the methods differ — bookkeeping at the mature end, inference and correction at the frontier.** Automation aimed only at the first misses half the field.

More concretely, the second source changes what this wiki can *do*. The ATLAS combination is the highest-value automation target and almost untestable from outside: internal software, request-only configs, no ground truth. The t̄t analysis is the opposite — public [[monte-carlo-generator-stack]], laptop-scale [[fast-detector-simulation]], parton-level ground truth available in simulation, an enumerable knob space, and published tables to score against. **That is a benchmark, not a hypothesis.** See [[ml-in-hep-analysis]].

One negative observation deserves standing: the t̄t paper solves a hard inference problem — a 3×3 matrix behind two unseen neutrinos and a regularised inversion — with **no machine learning at all**, and never raises the unfolding-free alternatives its own diagnosis points to. Either the field's frontier is less ML-saturated than the methods literature suggests, or this paper is unrepresentative. The wiki cannot yet tell which, and that is a real gap.

## Claims, ranked by confidence

| Claim | Confidence | Support | Contested by |
|---|---|---|---|
| Higgs couplings match the SM within current precision | **high** | [[atlas-higgs-run2-combination-2022]] (single collaboration) | nothing yet — needs [[cms-experiment]] as an independent check |
| Systematics dominate the best-measured Higgs parameters | **high** | explicit in the source's Methods | — (scope narrowed: not a universal HEP condition) |
| t̄t entanglement is observable at >5σ in existing Run 2 data | **medium–high** | [[severi-quantum-tops-entanglement-2022]], margins 0.31–0.42 over a threshold of 1 | statistical-only; systematics unevaluated; small backgrounds neglected |
| A collider Bell test is out of reach through HL-LHC | **medium** | ~2σ at 3 ab⁻¹ across two observables, two unfolding methods, three selections | directly contradicts Fabbrichesi et al. (PRL 127, 161801), which the source argues was upward-biased |
| Unfolding, not luminosity, caps frontier spin measurements | **medium** | stated outright by the source and consistent with its own tables | one paper; no methods-side source on alternatives |
| Method improvements contributed comparably to data volume in Run 2 | **medium** | "up to 50%" better sensitivity than luminosity scaling | one paper's characterization; unquantified per-technique |
| The precision bottleneck is amenable to agentic automation | **low — hypothesis, not finding** | inference in [[ml-in-hep-analysis]] | no methods source; the judgement-vs-tedium counterargument is unaddressed |
| Frontier HEP analysis is less ML-saturated than assumed | **low — largely superseded** | zero ML in [[severi-quantum-tops-entanglement-2022]] | [[evenet-foundation-model-2026]] does the same physics with a foundation model four years later; the 2021 silence reads as a publication-date artefact |
| Pretraining on simulation transfers to real collision data | **medium** | [[evenet-foundation-model-2026]]: Delphes-pretrained model beats a published 6.4σ benchmark with 7.6σ on 2016 [[cms-open-data]] | single paper, single narrow task (Υ → μμ); no test under severe simulation mis-modelling |
| Hybrid (supervised + self-supervised) pretraining beats SSL alone in HEP | **medium** | the paper's own three-arm ablation; SSL alone is sometimes worse than scratch | one architecture, one corpus, and the authors chose the ablation |
| Pretraining reduces sensitivity to detector systematics | **medium–low** | ~5× smaller response spread under JES / soft-MET variation | robustness of a learned function ≠ a smaller quoted systematic; the authors disclaim an uncertainty-aware framework |
| Frontier HEP applies ML widely, but only as calibrated components | **medium–high** | 7 trained models in [[atlas-exotic-higgs-4b-6b-2025]], each with a data-driven calibration and its own nuisance parameters | one search; other subfields may differ |
| Whether systematics or statistics dominate depends on the channel, not the field's maturity | **medium–high** | [[atlas-exotic-higgs-4b-6b-2025]] Table 10: ×2.0–2.5 (0ℓ) vs ×1.11–1.34 (2ℓ), one dataset, one signal model | channels differ in more than systematics; limits are not measurements |
| The calibratability requirement, not conservatism, is what blocks end-to-end models in published results | **low — hypothesis** | inference from [[heavy-flavour-tagging]]; no source states it | no source has been asked the question |
| Unfolding remains unchallenged even by ML practitioners | **medium** | [[evenet-foundation-model-2026]] still unfolds each C_ij despite having every tool to avoid it | absence of evidence; the paper never discusses the choice |

## Live tensions
- **The gap moved, it did not close.** The domain is *agentic* AI for HEP. Four sources in: three physics, one ML, **zero agents**. The wiki now has a detailed picture of the substrate an agent would drive and no picture at all of the agent.
- **Benchmark ≠ measurement, again.** EveNet's t̄t numbers are simulation-only with systematics explicitly out of scope — the same disclaimer that made the 2022 entanglement projection the wiki's most hedged claim. Two of the three strongest-sounding quantitative claims here share that caveat.
- **Two regimes, one wiki.** "Systematics dominate HEP precision" and "statistics dominate HEP precision" are both sourced here. Recorded on [[systematic-uncertainty-dominance]]; do not let it collapse back into a single slogan.
- **A projection is not a measurement.** The >5σ entanglement claim rests on Delphes, neglected backgrounds, and no systematics. It is the wiki's strongest-sounding physics claim and its most hedged.
- **An open contradiction in the literature.** Bell-test feasibility is actively disputed; the wiki holds only one side's account of why the other is wrong.
- **Single-collaboration risk, still.** Every Higgs claim rests on ATLAS alone; the CMS companion paper is unread.
- **Unretrieved correction.** The 2022-12-06 Correction to the ATLAS paper has not been read; every number there carries that asterisk.
- **The wiki is still lopsided.** Its stated domain is agentic AI *for* HEP, and it has zero sources on the AI half. Three physics sources have made the physics half genuinely useful and left the thesis untested on its own subject.
- **A matched pair that cannot actually be compared.** [[evenet-foundation-model-2026]] and [[atlas-exotic-higgs-4b-6b-2025]] do the same final state, and report incomparable quantities — max-SIC on simulation versus a 95% CL limit on data. The wiki's most tempting cross-source claim is the one it cannot make.
- **Disclosure got worse, not better.** No HEPData record, code, or dataset reference appears anywhere in the newest source's text. Verify before repeating; but if it holds, the reproducibility trend across the wiki's sources is not monotone.

## What would move this
0. **A source on how a learned component is calibrated for a published result** (a DL1r or DeXTer calibration paper). Newly the load-bearing methods gap: it is the rule that decides whether a foundation model can enter a real search at all, and every claim in the current position above rests on inference about it.
1. **Ingest something real on agent memory / agent evaluation / LLM agents in science.** Now the single blocking gap — it is the only thing that turns [[benchmarking-agent-memory-in-hep]] from inference into work, and the only half of the stated domain with no sources at all.
2. A source on **simulation-based inference or unfolding-free measurement** — sharper than before: two papers four years apart, one explicitly diagnosing [[unfolding]] as the bottleneck and one with every tool to avoid it, and **neither drops the inversion**. Either there is a good argument the wiki hasn't heard, or this is inertia.
3. A **second, independent** HEP foundation model — everything on [[foundation-models-in-hep]] currently rests on one paper whose authors designed its own ablations.
4. The **experimental** t̄t entanglement result from ATLAS or CMS, if published — the cleanest available test of what real systematics do to a fast-sim projection.
5. Ingest the CMS companion Higgs paper — turns single-source claims into cross-checked ones.
6. Retrieve the 2022-12 Correction.
