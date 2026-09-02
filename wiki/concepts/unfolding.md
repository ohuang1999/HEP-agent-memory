---
title: Unfolding
type: concept
tags: [hep, statistics, methods, inverse-problems, automation]
created: 2026-08-23
updated: 2026-08-24
sources: [severi-quantum-tops-entanglement-2022, evenet-foundation-model-2026]
confidence: high
---

# Unfolding

**Definition:** The inverse problem of correcting a measured distribution for detector resolution, efficiency and acceptance, so that a result can be compared against a theory prediction at particle or parton level rather than at reconstructed level.

## Why it matters
Unfolding is where sensitivity goes to die. [[severi-quantum-tops-entanglement-2022]] states it plainly: "the need to compare with theoretical expectations at unfolded level introduces a significant degradation of the naively estimated sensitivity just based on the sheer statistics." Their Bell measurement fails not because the correlations are absent — they are there at parton level — but because unfolding inflates the uncertainty on the [[spin-correlation-matrix]] past the point where a ~0.15 excess over the CHSH bound is resolvable. It is a methods problem standing directly in front of a physics result, which makes it a prime target for this wiki's methods half.

## How it works
The detector response is a matrix mapping true bins to reconstructed bins. Inverting it naively amplifies statistical noise catastrophically, so every practical method regularises — trading bias for variance. Two families appear in the source, both implemented in **RooUnfold** (part of the [[root-roofit]] ecosystem):

| Method | Regularisation knob | Failure mode |
|---|---|---|
| Iterative Bayesian (D'Agostini) | number of iterations | as iterations → ∞ it converges to unregularised matrix inversion; the source sees performance degrade above ~10 |
| Singular Value Decomposition | truncation parameter *k* | too small *k* biases, too large *k* reintroduces noise |

Unfolding also **introduces bin-to-bin correlations** that must be propagated into the final uncertainty — the source does this explicitly for the entries of *C*.

## Validation as practised
The source's procedure is the field's standard: vary every knob and check the answer does not move. Iterations 3→6, bins 6→12 for iterative Bayesian; bins 6→12 and *k* = 3→5 for SVD; then cross-check that at 35.9 fb⁻¹ with [[cms-experiment]]'s published cuts the unfolded statistical uncertainties match CMS's own. Stability across that grid is the evidence offered that the result is not an artefact of the regularisation.

## Automation surface *(inference)*
That validation grid is a hyperparameter sweep with a known ground truth (parton level is available in simulation) and a cheap inner loop. Two methods × bin counts × regularisation parameters × three cut selections is exactly the search an agent could run exhaustively rather than by spot-check — and the source publishes several points on the grid, so the answers are partially checkable. See [[ml-in-hep-analysis]].

The deeper question the source does not raise: whether unfolding is needed at all. Comparing at reconstructed level, or using simulation-based inference to bypass the inversion, would sidestep the degradation entirely *(inference — no source in the wiki yet, a real gap)*.

## Where it shows up
- [[severi-quantum-tops-entanglement-2022]] — the cos θ_i cos θ̄_j distributions feeding [[spin-correlation-matrix]]
- [[cms-experiment]] — the benchmark whose unfolded uncertainties the source reproduces
- [[root-roofit]] — RooUnfold's home ecosystem

## Debates / open problems
- Different entries of *C* have unequal unfolded uncertainties, **up to a relative factor of ~2** (per [[severi-quantum-tops-entanglement-2022]], citing CMS) — so which inequality you test changes how much unfolding costs you.
- Stability under knob variation is a necessary check, not a proof of unbiasedness; the source offers no closure test against a deliberately-wrong prior *(inference)*.


## A second data point: unfolding survives the ML era (2026)

[[evenet-foundation-model-2026]] measures the same t̄t observable D as [[severi-quantum-tops-entanglement-2022]] with a foundation model, and **still unfolds** — "for each component C_ij, an unfolding procedure is applied in the invariant-mass ranges of (0, 400) GeV to mitigate detector effects." The ML is spent entirely upstream, on reconstruction (lepton–quark pairing and neutrino inference), not on removing the inversion.

The two sources therefore locate the bottleneck in different places:

| | [[severi-quantum-tops-entanglement-2022]] (2022) | [[evenet-foundation-model-2026]] (2026) |
|---|---|---|
| Stated bottleneck | unfolding degrades naive statistical sensitivity | reconstruction: pairing ambiguity + 2 invisible neutrinos |
| Remedy applied | binning / regularisation sweeps, fixed axes | pretrained [[particle-cloud-event-representation]], assignment + generative heads |
| Result on D | >5σ significance for D > 1 at 139 fb⁻¹ (stat. only) | ΔD = 1.59%, a 70% improvement on its 5.3% benchmark |

Not a contradiction — different baselines and different quoted quantities — but worth holding together, because **neither takes the third option**: simulation-based inference, or comparing at reconstructed level and skipping the inversion altogether. The 2026 methods paper had every tool needed to drop unfolding and did not. That is a stronger signal about the field's conservatism here than the 2022 paper's silence was *(inference)*.

## Related
[[spin-correlation-matrix]] · [[chsh-bell-inequality]] · [[fast-detector-simulation]] · [[root-roofit]] · [[systematic-uncertainty-dominance]] · [[ml-in-hep-analysis]] · [[evenet-foundation-model-2026]] · [[foundation-models-in-hep]]
