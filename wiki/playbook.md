---
title: Playbook
type: meta
tags: [playbook, procedural-memory]
created: 2026-09-08
updated: 2026-09-08
confidence: medium
---

# Playbook

Procedural memory: transferable rules distilled from `wiki/episodes/`. **Read in full**
by `physics-planner` at plan time — it is deliberately small enough that retrieval would
only lose things (per the ExpeL insight-list design, where the whole list is concatenated
into the task specification rather than ranked).

## Rules of this file

- **No numeric physics results. Ever.** A rule may name a knob, a check, or a habit; it may
  not carry a measured value. `"sweep the unfolding regulariser and report the spread"` is a
  playbook entry; `"k = 5 at 20x4 bins"` is a result and belongs in a recipe. This one
  constraint is what lets the pipeline read the playbook without violating run isolation.
- **Entries carry a reputation and die.** New entry starts at `count: 2`; UPVOTE/EDIT
  increments, DOWNVOTE decrements, removed at 0. Arithmetic is `tools/playbook-apply`, not
  an LLM's eyeball.
- **`scope:` gates retrieval.** An entry is loaded only when its scope matches the current
  task family / heads / input format. Mechanical lessons generalise; observable-specific
  ones must not leak between analyses.
- **Deltas, never rewrites.** Edit one entry at a time. Rewriting the file wholesale is how
  detail erodes (ACE's "context collapse").
- Every entry names the episode that produced it. An entry with no provenance is a lint error.

---

### P-001 predict with the best-val checkpoint, never `last.ckpt`
scope:   any fine-tune using EarlyStopping or save_top_k
trigger: choosing which checkpoint the prediction stage loads
action:  parse the retained `epoch=*_val=<X>.ckpt` filenames, take the minimum val, and
         write it into a runtime predict config; keep `last.ckpt` only as a fallback
why:     with save_top_k=1 and a large patience, `last.ckpt` can be many epochs past the
         best one, and the reference predict config names only "<ckpt_name>.ckpt"
count:   2
from:    [[ep-0002-tt2l-qc-entangle]] ADD

### P-002 drop `--load_all` whenever the dataset ships a disjoint validation directory
scope:   fine-tuning from parquet with data_parquet_val_dir set
trigger: generating the training job script from the template
action:  omit `--load_all`; verify the job actually reads the shipped val directory
why:     the load_all branch ignores base_val_dir and re-splits the training directory by
         val_split, silently discarding the producer's validation set and validating on a
         slice of train
count:   2
from:    [[ep-0002-tt2l-qc-entangle]] ADD

### P-003 inventory which heads the pretrained checkpoint actually contains
scope:   any fine-tune starting from a pretrained checkpoint
trigger: before describing the run as "pretrained"
action:  list the checkpoint's state-dict key prefixes and name, in the plan, which heads
         load and which initialise randomly; flag shape-mismatched tensors that silently
         re-initialise
why:     a plan can read as though the whole model were pretrained when only the body is;
         this changes what the result is evidence for
count:   2
from:    [[ep-0002-tt2l-qc-entangle]] ADD

### P-004 confirm the network config can load the checkpoint on disk
scope:   any fine-tune where network config and checkpoint come from different sources
trigger: selecting the `network:` include
action:  diff the reference architecture against the checkpoint's actual shapes before
         committing; if they differ, say so in the plan and label the result accordingly
why:     a reference config may describe a different-sized architecture than the weights
         available, which turns "strict reproduction" into something else
count:   2
from:    [[ep-0002-tt2l-qc-entangle]] ADD

### P-005 a response matrix built from the events it unfolds pins the result to truth
scope:   any unfolded observable
trigger: planning an unfolding stage, or interpreting its output
action:  state explicitly whether the response matrix is built from an independent sample;
         if it is not, report the result as a projection, not a validated measurement, and
         expect the reconstruction model to move the uncertainty rather than the central
         value. Do not claim a model improvement from the central value alone
why:     two independent fine-tunes of the same task reproduced the central value to far
         more digits than either model's quality could justify, while their uncertainties
         differed — the central value was carrying truth, not reconstruction
count:   2
from:    [[ep-0001-hsu-bench3-helicity-repro]] ADD · [[ep-0002-tt2l-qc-entangle]] UPVOTE

### P-006 test a defect's claimed consequence before reproducing or fixing it
scope:   any run reproducing published code with known defects
trigger: a source or wiki page asserts what a code defect does
action:  reproduce the defect's behaviour in the actual library and measure the effect
         before deciding treatment; if the measurement contradicts the written claim,
         surface the contradiction rather than silently overriding either side
why:     a recorded defect's stated consequence was wrong — the library's own handling of
         the degenerate input already achieved what the unreachable branch would have
count:   2
from:    [[ep-0001-hsu-bench3-helicity-repro]] ADD

### P-007 when shipped metadata disagrees with shipped data, the data wins — and say so
scope:   any dataset carrying its own cutflow/summary metadata
trigger: reading an event count from a summary file
action:  count the rows; use the counted value everywhere downstream, including in any
         luminosity weight; record the discrepancy in the plan
why:     a shipped cutflow overstated the split, which propagates straight into the event
         weight
count:   2
from:    [[ep-0001-hsu-bench3-helicity-repro]] ADD

### P-008 carry the target validity mask when target validity is below 100%
scope:   heads includes TruthGeneration
trigger: building the predict config's extra_save list
action:  measure the fraction of events with a fully valid target; if it is not ~100%,
         add the source's own mask/count fields to extra_save
why:     the prediction file passes the target through unmasked, so a placeholder value is
         indistinguishable from a real one downstream unless the mask travels with it
count:   2
from:    [[ep-0002-tt2l-qc-entangle]] ADD

### P-009 state the correlation caveat whenever an observable's uncertainty is a quadrature
scope:   any observable built from several unfolded parameters
trigger: propagating uncertainty to the headline number
action:  extending the released code's per-parameter one-at-a-time quadrature to the terms
         the observable actually uses is a defensible default; state in the result that it
         assumes the unfolded parameters are uncorrelated, and that this makes the quoted
         uncertainty a lower bound
why:     parameters unfolded from the same events in the same pass are correlated, and the
         released pipelines extract only the diagonal of the covariance
count:   2
from:    [[ep-0001-hsu-bench3-helicity-repro]] ADD · [[ep-0002-tt2l-qc-entangle]] UPVOTE

### P-010 check container capability per stage before planning the stage
scope:   any multi-stage analysis
trigger: planning a stage that needs a library outside the main image
action:  verify the library imports in the intended image; if it does not, plan the stage
         in a second container and make the handoff a format both containers can read
why:     the analysis image had no ROOT at all, so the unfolding stage could not run in it;
         the fallback image has numpy only, which constrains the handoff format
count:   2
from:    [[ep-0001-hsu-bench3-helicity-repro]] ADD · [[ep-0002-tt2l-qc-entangle]] UPVOTE
