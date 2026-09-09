---
title: HEPData
type: entity
kind: infrastructure
tags: [hep, data, reproducibility, automation]
created: 2026-08-19
updated: 2026-09-02
sources: [atlas-higgs-run2-combination-2022, evenet-foundation-model-2026, atlas-exotic-higgs-4b-6b-2025, evenet-tt2l-qc-study-code-2026]
confidence: medium
---

# HEPData

**What it is:** The open repository where HEP collaborations deposit the numerical results behind published figures and tables, each with its own DOI.

## Why it matters here
It is the **machine-readable end of the physics literature** — the layer an agent can actually consume without parsing a PDF. [[atlas-higgs-run2-combination-2022]] deposits its results at doi:10.17182/hepdata.130266.

## The gap
The same paper's *code availability* statement splits three ways:
- data-reduction software → Zenodo record 4772550 (open)
- statistical machinery → [[root-roofit]], Zenodo record 3895852 (open)
- **configuration and post-processing code → "available upon request"** (closed)

So the published results are re-usable, but the path from data to results is not fully re-executable. Any agentic reproduction workflow hits this wall *(inference)*.


## Not the only openness axis

[[evenet-foundation-model-2026]] shows a different and more complete disclosure pattern than the one this page was built from: pretrained **model weights** and **training datasets** on HuggingFace, **source code** on GitHub, and **121 per-sample DOIs** for its [[cms-open-data]] inputs — with only the pretraining configurations held back "upon request."

Worth separating three distinct artefacts, because an automated reproduction needs different ones:

| Artefact | Where it lives | What it enables |
|---|---|---|
| Published numbers behind figures | HEPData | checking a result |
| Events (real and simulated) | [[cms-open-data]] | redoing an analysis |
| Model weights + training code | HuggingFace / GitHub | reusing a method |

The wall this page identified — configuration and post-processing "available upon request" — is a norm, not a technical limit; the 2026 methods community clears it routinely while the collaboration papers do not *(inference)*.

## A third data point, and it is a blank

[[atlas-exotic-higgs-4b-6b-2025]] mentions **no HEPData record, no Zenodo deposit, and no code repository** anywhere in its 49 pages of text and bibliography. This is absence of evidence rather than evidence of absence — ATLAS often posts HEPData records separately from the paper, and the wiki's extraction dropped figures — but it should be verified before this analysis is described as reproducible. *(gap)*

The disclosure ladder across the wiki's four sources:

| Source | Numbers | Events | Code / weights |
|---|---|---|---|
| [[evenet-foundation-model-2026]] | in paper | HuggingFace + 121 DOIs | GitHub + HuggingFace |
| [[atlas-higgs-run2-combination-2022]] | HEPData | no | "upon request" |
| [[atlas-exotic-higgs-4b-6b-2025]] | not stated *(gap)* | no | not stated |
| [[severi-quantum-tops-entanglement-2022]] | no | no | no |


## A fifth rung, and it breaks the ordering

[[evenet-tt2l-qc-study-code-2026]] releases analysis code, a task-specific dataset (HuggingFace, split train/val/test) and a **pinned container** (`avencast1994/evenet:1.5`) — strictly more re-executable than anything else in the table above. And it still fails an end-to-end reproduction, because the unfolding step needs RooUnfold from CERN GitLab over SSH plus a from-source ROOT build (see [[root-roofit]]).

| Source | Numbers | Events | Code / weights | Environment | Runs end-to-end for an outsider? |
|---|---|---|---|---|---|
| [[evenet-tt2l-qc-study-code-2026]] | in paper | HuggingFace | GitHub | **Docker, pinned** | **no** — CERN-gated statistics dep |
| [[evenet-foundation-model-2026]] | in paper | HuggingFace + 121 DOIs | GitHub + HuggingFace | not pinned | untested |
| [[atlas-higgs-run2-combination-2022]] | HEPData | no | "upon request" | no | no |
| [[atlas-exotic-higgs-4b-6b-2025]] | not stated *(gap)* | no | not stated | no | no |
| [[severi-quantum-tops-entanglement-2022]] | no | no | no | no | no |

The lesson for anyone treating "openness" as one number: **it is at least two independent axes** — the model/data axis, which the methods community has largely solved, and the statistics/environment axis, which it has not. A reproduction agent needs both, and the second one fails silently at install time rather than at result time. *(inference)*

## Related
[[root-roofit]] · [[atlas-exotic-higgs-4b-6b-2025]] · [[ml-in-hep-analysis]] · [[atlas-experiment]] · [[cern]] · [[cms-open-data]] · [[evenet-foundation-model-2026]] · [[evenet-tt2l-qc-study-code-2026]]
