---
title: CHSH / Bell inequality at colliders
type: concept
tags: [hep, quantum-information, bell-inequalities, statistics]
created: 2026-08-23
updated: 2026-08-23
sources: [severi-quantum-tops-entanglement-2022]
confidence: high
---

# CHSH / Bell inequality at colliders

**Definition:** The Clauser–Horne–Shimony–Holt bound |⟨ab⟩ − ⟨ab′⟩ + ⟨a′b⟩ + ⟨a′b′⟩| ≤ 2, which any local-hidden-variable theory must obey and quantum mechanics can violate — tested at a collider using particle spin projections along four axes as the four measurements.

## Why it matters
A collider Bell test would be the highest-energy test of quantum mechanics ever performed: per [[severi-quantum-tops-entanglement-2022]], a t̄t spin-correlation experiment in the high-p_T regime "is equivalent to the usual quantum optics experiment with entangled photons, except for being characterised by a 10¹² times larger energy." It is also the harder half of the programme — [[quantum-entanglement-in-collider-events]] is within reach of existing data, this is not.

## How it works
In terms of the [[spin-correlation-matrix]], CHSH becomes |Σ_ij C_ij (a_i b_j − a_i b′_j + a′_i b_j + a′_i b′_j)| ≤ 2. The maximum value predicted by QM is **2√(λ + λ′)**, where λ, λ′ are the two largest eigenvalues of CᵗC (Horodecki), attained for axes built from the corresponding eigenvectors. Two usable forms follow:

| Form | Statement | Character |
|---|---|---|
| **Fixed axes** | √2·\|−C_rr + C_nn\| ≤ 2 | linear; optimal in the m_t̄t ≫ m_t, θ = π/2 limit; k̂ drops out — consistent with the helicity of a near-massless particle being measured in the plane transverse to its motion |
| **Frame-independent** | λ + λ′ ≤ 1, which reduces to C²_rr + C²_nn ≤ 1 when C is diagonal with \|C_kk\| smallest | a disk, not a line — but essentially equivalent to the linear form in the region 0.7 ≲ C_rr ≲ 0.9, −0.8 ≲ C_nn ≲ −0.6 where the measurement actually lands |

**Two methodological traps the source identifies:**

1. **Per-event axis optimisation backfires.** Choosing the maximising axes at each point in (m_t̄t, θ) should in principle sharpen the signal, but it amplifies reconstruction systematics in exactly those variables. The fixed-axis method wins.
2. **λ + λ′ is upward-biased.** Using the same events both to find the maximising axes and to evaluate the inequality means fluctuations preferentially push the *selected* eigenvalues up; the resulting bias is "a notoriously difficult quantity to evaluate". The source's workaround is a hypothesis test rather than a bias correction — smear the measured *C* many times according to its uncertainties, do the same for a worst-case "classical" matrix diag(1/√2, 1/√2, −1/√2) which has λ+λ′ = 1 exactly, and read off the probability of rejecting it. Compare [[profile-likelihood-ratio]], the collaborations' usual machinery.

## Results (per [[severi-quantum-tops-entanglement-2022]], high-p_T region, statistical only)

| Observable | Parton level (weak/int./strong) | Significance at 3 ab⁻¹ |
|---|---|---|
| √2·\|−C_rr + C_nn\| (fixed axes) | 2.10 / 2.18 / 2.25 | 1.7σ / 1.8σ / 1.0σ |
| λ + λ′ (hypothesis test) | 1.12 / 1.20 / 1.30 | 1.9σ / 2.1σ / 1.3σ |

At 350 fb⁻¹ (Run 2 + Run 3) the uncertainty on the fixed-axis statistic is ±0.17 to ±0.76 on a signal sitting only 0.10–0.25 above the bound — not conclusive. **~2σ at HL-LHC regardless of strategy or observable** is the paper's headline negative result.

## The loopholes
- **Free choice:** no external agent can set the measurement axes on a t̄t system; the authors argue the decay lepton directions substitute for a random choice.
- **Locality:** the decays are microscopically separated, so causal independence holds only statistically — >90% of pairs decay space-like separated for m_t̄t > 800 GeV, but nearly none at threshold. Conveniently, high m_t̄t is also the only region where CHSH can be violated at all.
- **Fair sampling / detection:** 12% reconstruction efficiency, and one only ever observes ℓ⁻ℓ⁺bb̄ + E_miss — the tops themselves are inferred.

## Debates / open problems
- **Direct contradiction of earlier projections.** Fabbrichesi, Floreanini & Panizzo (PRL 127, 161801) were more optimistic; this source attributes the gap to the λ+λ′ bias and to sensitivity lost in [[unfolding]], and reproduces their test statistic to show the two methods agree once the bias is handled.
- Whether systematic uncertainties — unevaluated here — leave anything of a 2σ result at all. See [[systematic-uncertainty-dominance]].

## Related
[[quantum-entanglement-in-collider-events]] · [[spin-correlation-matrix]] · [[top-quark]] · [[unfolding]] · [[profile-likelihood-ratio]] · [[severi-quantum-tops-entanglement-2022]]
