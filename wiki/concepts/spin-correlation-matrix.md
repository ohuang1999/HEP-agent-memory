---
title: Spin correlation matrix (C)
type: concept
tags: [hep, top-quark, quantum-information, observables]
created: 2026-08-23
updated: 2026-08-24
sources: [severi-quantum-tops-entanglement-2022, evenet-foundation-model-2026]
confidence: high
---

# Spin correlation matrix (C)

**Definition:** The 3×3 real matrix C_ij parameterising the spin state of an unpolarised two-fermion system, ρ = ¼(1⊗1 + Σ_ij C_ij σ_i⊗σ_j) — and the single object every t̄t quantum measurement reduces to.

## Why it matters
Entanglement tests and Bell tests at a collider are not separate measurements: both are inequalities on the entries of one matrix. Measure *C* well and both questions are answered at once. This is what lets [[severi-quantum-tops-entanglement-2022]] claim "a unique set of observables suitable for both measurements."

## How it works
For a t̄t pair, *C* is **directly measurable, not fitted**. The differential cross section in x_ij ≡ cos θ_i cos θ̄_j (θ_i = angle between the antilepton and axis *i* in its parent top's rest frame; θ̄_j the same for the lepton and the antitop) is

> (1/σ) dσ/dx_ij = −C_ij x_ij · ½ log|x_ij|  →  **C_ij = −9⟨x_ij⟩**

So each entry is nine times minus the mean of a product of two cosines over the observed events. Since C_ij ≈ C_ji in practice, a suitable basis makes *C* nearly diagonal, reducing t̄t to the Werner-state form.

**Basis.** The helicity basis {k̂, r̂, n̂} is the advantageous choice: k̂ = top direction, r̂ = (p̂ − k̂ cos θ)/sin θ, n̂ = k̂ × r̂, with p̂ the beam axis and θ the CM scattering angle. Reaching the measurement frames takes two boosts — lab → t̄t CM along ẑ, then along k̂ into each top's rest frame. That chain is why [[unfolding]] and neutrino reconstruction matter so much: the observable is defined in a frame you have to reconstruct.

## The inequalities it feeds

| Question | Condition on *C* | Source |
|---|---|---|
| Entangled? (sufficient) | \|C₁₁ + C₂₂\| − C₃₃ > 1 | Peres criterion, per [[severi-quantum-tops-entanglement-2022]] |
| — at threshold | −C_kk − C_rr − C_nn > 1 | same |
| — at high p_T | C_kk + C_rr − C_nn > 1 | same |
| CHSH violated? (fixed axes) | √2\|−C_rr + C_nn\| > 2 | [[chsh-bell-inequality]] |
| CHSH violated? (frame-independent) | λ + λ′ > 1, the two largest eigenvalues of CᵗC | Horodecki, per same |

Werner-state limit: C_xx = C_yy = C_zz = −η is entangled for η > 1/3 and violates CHSH for η > √2/2. The conditions above generalise these to unequal entries.

## Where it shows up
- [[top-quark]] — the system whose spins *C* describes
- [[quantum-entanglement-in-collider-events]] · [[chsh-bell-inequality]] — the two readings of the same matrix
- [[unfolding]] — the cos θ_i cos θ̄_j histograms must be unfolded before ⟨x_ij⟩ means anything at parton level

## Debates / open problems
- Different entries carry **different statistical uncertainties at unfolded level, up to a relative factor ~2** (per [[severi-quantum-tops-entanglement-2022]], citing CMS) — so inequalities weighting C_rr against C_nn are not equally easy.
- Using the same events to diagonalise CᵗC and to test λ+λ′ > 1 biases the result upward — see [[chsh-bell-inequality]].


## Extracting C with a learned reconstruction

[[evenet-foundation-model-2026]] writes the same Fano–Bloch decomposition (its Eq. 5, including the polarisation terms B^± that are negligible for t̄t at the [[lhc]] and are dropped), and the same double-differential angular distribution in which each C_ij governs one angular correlation pattern. It reconstructs C by the **decay-angle method** in the helicity basis, then unfolds each component over m_t̄t ∈ (0, 400) GeV.

What is new is the reconstruction feeding it: an assignment head for the lepton↔b pairing and a diffusion-based supervised generative head for the two neutrino momenta, both fine-tuned from one pretrained backbone ([[evenet]]). The paper's framing is worth recording — the C matrix is downstream of a **combinatorics problem and an inverse problem**, and pretraining improves both at once (pairing accuracy 24% → 48% in the low-statistics regime).

So C remains the object every t̄t quantum measurement reduces to; what changed between 2022 and 2026 is who computes the angles.

## Related
[[quantum-entanglement-in-collider-events]] · [[chsh-bell-inequality]] · [[top-quark]] · [[unfolding]] · [[severi-quantum-tops-entanglement-2022]] · [[evenet-foundation-model-2026]] · [[evenet]]
