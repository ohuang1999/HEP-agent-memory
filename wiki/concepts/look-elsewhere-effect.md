---
title: Look-elsewhere effect
type: concept
tags: [statistics, searches, multiple-testing]
created: 2026-08-30
updated: 2026-08-30
sources: [atlas-exotic-higgs-4b-6b-2025]
confidence: high
---

# Look-elsewhere effect

**Definition:** The inflation of apparent significance that arises when a search scans many hypotheses (typically many masses) and reports the most significant one — HEP's name for the multiple-comparisons problem.

## Why it matters

A search that tests eight mass points and quotes the best one has, in effect, taken eight draws. The **local** significance answers "how unlikely is this excess at *this* mass?"; the **global** significance answers "how unlikely is an excess this large *anywhere* in the scanned range?" — and only the second is the honest number. The correction is routinely worth 0.5–1σ, which is exactly the range that separates "worth a paper" from "worth nothing".

[[atlas-exotic-higgs-4b-6b-2025]] is a clean illustration:

| Model | Point | Local | Global | Cost |
|---|---|---|---|---|
| H → 2a → 4b (2ℓ) | m_a = 25 GeV | 2.83σ | 2.04σ | 0.79σ |
| H → a₁a₂ → 4b (2ℓ) | (50, 70) GeV | 3.28σ | 2.57σ | 0.71σ |

A 3.3σ local excess — the kind of number that generates conference talks — is a 2.6σ global one, which is noise.

## How it works

The standard treatment (Gross & Vitells) relates the global p-value to the local one via the expected number of upcrossings of the test statistic across the scanned parameter range: roughly, the trials factor scales with how many *independent* signal hypotheses the resolution actually supports. In [[atlas-exotic-higgs-4b-6b-2025]] the mass resolution is 10–50 GeV, which is why only a handful of mass points are simulated across 12–60 GeV — the scan is far less than eight independent trials, and the correction is correspondingly modest.

Note that the correction is applied **independently per signal model** in that source. Whether the three models should also have been treated as a joint trials factor is not discussed.

## The generalisation worth remembering

Multiplicity is not only in mass. Analysis categories, selection variants, and binning choices are all implicit trials, and none of them enter the standard trials factor. This is the statistical shadow of the "researcher degrees of freedom" problem, and HEP's defence against it is procedural rather than statistical: **blinding** — fixing the selection and the fit on simulation and control regions before looking at the signal region.

That defence is directly relevant to any agent proposed for analysis design *(inference)*. An agent that searches the analysis-configuration space against a metric computed on data is running an uncontrolled multiple-comparisons procedure with no trials factor available. Whatever else agentic analysis needs, it needs a blinding protocol. See [[ml-in-hep-analysis]] and [[benchmarking-agent-memory-in-hep]].

## Where it shows up

- [[atlas-exotic-higgs-4b-6b-2025]] — global significances quoted for both excesses
- [[cls-limit-setting]] — the exclusion-side companion; a limit scan has the same multiplicity but does not need a trials factor
- [[profile-likelihood-ratio]] — supplies the local significance being corrected

## Related
[[cls-limit-setting]] · [[profile-likelihood-ratio]] · [[significance-improvement-characteristic]] · [[ml-in-hep-analysis]]
