---
title: ROOT / RooFit / RooStats
type: entity
kind: software
tags: [hep, statistics, software, automation]
created: 2026-08-19
updated: 2026-08-30
sources: [atlas-higgs-run2-combination-2022, severi-quantum-tops-entanglement-2022, atlas-exotic-higgs-4b-6b-2025]
confidence: medium
---

# ROOT / RooFit / RooStats

**What it is:** The C++ analysis framework (ROOT) and its statistical-modelling modules (RooFit, RooStats) that HEP runs on. Archived at Zenodo record 3895852.

## Role in the ATLAS combination
The combined likelihood of [[atlas-higgs-run2-combination-2022]] — ~20 input analyses, >2,600 nuisance parameters, [[profile-likelihood-ratio]] scans, Asimov datasets — is built and fitted in this stack.

## RooUnfold: the same ecosystem, outside the collaboration
The detector-correction module **RooUnfold** belongs to this stack and is used by outside phenomenologists who touch none of the rest of it. [[severi-quantum-tops-entanglement-2022]] drives it for both iterative Bayesian and SVD [[unfolding]], including propagation of the bin-to-bin correlations unfolding induces. Worth noting for the automation question: RooUnfold is the part of the ROOT statistics surface that is **publicly reachable and cheap to iterate on**, unlike the workspace-construction layer below.

## Why it matters for agents
This is the concrete tool surface an agentic system for HEP would have to drive: constructing workspaces, wiring correlated nuisance parameters, running scans, extracting intervals. The paper notes that the *configuration* code around these tools is not public, which is precisely the layer an agent would need to learn from *(inference)*.

## The layer above: TRExFitter

[[atlas-exotic-higgs-4b-6b-2025]] names the actual driver — **[[trexfitter]]**, a configuration-driven framework over RooFit and RooStats that builds the template fit, prunes and smooths systematics, and emits limits. That matters for the automation question on this page: the workspace-construction layer an agent would have to "learn to drive" is, in current practice, **already declarative**. What is not public is the configuration itself, not the means of writing it.

## Related
[[hepdata]] · [[trexfitter]] · [[cls-limit-setting]] · [[atlas-exotic-higgs-4b-6b-2025]] · [[profile-likelihood-ratio]] · [[ml-in-hep-analysis]] · [[systematic-uncertainty-dominance]] · [[unfolding]] · [[monte-carlo-generator-stack]]
