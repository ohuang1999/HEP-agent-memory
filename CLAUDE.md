# Wiki Schema — operating manual for this repo

This repo is an **LLM-maintained wiki** (pattern: `llm-wiki.md`, Karpathy).
You (the LLM) own the `wiki/` layer entirely. The human owns `raw/` and the questions.

**Domain:** **agentic AI for high-energy physics (HEP).**
Two interlocking halves — the physics (colliders, detectors, analyses, results) and the
methods (ML, automation, agents) applied to it. A source may sit squarely in one half; the
most valuable pages are the ones that bridge them. See [[ml-in-hep-analysis]] for the bridge.

---

## Layers

| Layer | Path | Who writes it | Rule |
|---|---|---|---|
| Raw sources | `raw/` | human | **Immutable.** Read, never edit, never delete. |
| Wiki | `wiki/` | LLM | You create, update, cross-link, and prune. |
| Schema | `CLAUDE.md` | both | Co-evolved. Update when a convention changes. |

## Directory map

```
raw/                  sources, one file per source; raw/assets/ for images
wiki/
  index.md            catalog of every page (content-oriented)
  log.md              append-only chronological record
  overview.md         the 1-page map of the whole domain — start here
  synthesis.md        the evolving thesis: what I currently believe and why
  sources/            one page per ingested source
  entities/           people, orgs, products, papers, models, frameworks
  concepts/           ideas, techniques, patterns, debates
  questions/          filed answers to queries; open questions
  _templates/         page skeletons — copy these
tools/                wiki-search, wiki-lint, wiki-new (see below)
```

## Page conventions

- **Filenames**: `kebab-case.md`. Stable — renaming breaks links; if you must rename, fix every inbound link in the same pass.
- **Links**: wiki-style `[[page-name]]` (Obsidian-compatible, resolves by basename across folders). Link liberally; a link to a page that doesn't exist yet is a valid TODO marker.
- **Frontmatter** on every wiki page:

```yaml
---
title: Human Readable Title
type: source | entity | concept | question | meta
tags: [agents, evals]
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [source-page-slug, ...]   # provenance; omit for type: source
confidence: high | medium | low     # for claims-bearing pages
---
```

- **Citations**: every non-obvious claim carries its provenance inline — `(per [[source-slug]])`. If a claim has no source, mark it `(unsourced — inference)`.
- **Contradictions**: never silently overwrite. Add a `## Contradictions` section naming both sides and their sources, and flag it in `log.md`.
- **Voice**: terse, factual, high signal-per-token. No filler, no restating the question. Tables and bullets over prose where they fit.
- **Length**: entity/concept pages stay skimmable (< ~200 lines). When one outgrows that, split and link.

## Domain convention: automation surface

Physics sources rarely talk about agents, but they describe workflows that are full of
automatable steps. Every `type: source` page in the physics half carries an
**`## Automation surface`** section recording:

- what the source says is already automated (ML classifiers, triggers, fitting frameworks)
- what is described as laborious, manual, or bottlenecked
- what artefacts are machine-accessible (HEPData records, Zenodo code, open datasets)

Mark your own extrapolations `(inference)` — the paper's authors did not make the claim.
This section is what makes the physics half feed the methods half instead of sitting inert.

## Operations

### Ingest
Trigger: "ingest raw/foo.md" or a new file appears in `raw/`.

1. Read the source in full. If it references local images in `raw/assets/`, read the text first, then view images that matter.
2. **Discuss takeaways with the human before writing** (default: one short paragraph of key points + what you plan to touch). Skip the check-in only if told to batch-ingest.
3. Write `wiki/sources/<slug>.md` from `_templates/source.md`.
4. Propagate: update every entity/concept page the source touches; create missing ones. A real source typically touches 5–15 pages.
5. Update `wiki/index.md`, and `wiki/synthesis.md` if the thesis moved.
6. Append to `wiki/log.md`.

### Query
Trigger: any question about the domain.

1. Read `wiki/index.md` (and `overview.md` if broad) → pick candidate pages. Use `tools/wiki-search` when the index is not enough.

   `wiki-search` is **OR**: a page matches on any term, and results are ranked by how many distinct terms hit, then by total hits. So pass every term you can think of in one call — extra terms cost nothing and only improve the ranking. (It ANDed until 2026-09-01, which meant a multi-term call could return `no matches` while the answer sat in a page matching four of the five terms.)

   **Cover every axis of the question, not just the one you find interesting.** A query about a measurement has at least: the observable, the method, *the event selection*, and the source. Searching four synonyms for the method and none for the selection returns pages that look responsive and silently omits the rest. `no matches` on a well-formed OR query is real evidence of absence; `no matches` on a narrow one is not.
2. Read those pages; drill to `raw/` only when the wiki is thin or the claim is load-bearing.
3. Answer with citations to `[[pages]]`.
4. **If the answer is durable, file it** as `wiki/questions/<slug>.md` and index it. Ask first if it's borderline. Good answers should not evaporate into chat history.
5. Log it.

### Lint
Trigger: "lint the wiki", or every ~10 ingests.

Run `tools/wiki-lint`, then reason over what it can't see:
- broken `[[links]]` and orphan pages (no inbound links)
- contradictions between pages; claims superseded by newer sources
- concepts mentioned repeatedly but with no page of their own
- stale `updated:` dates on pages whose sources have moved on
- **gaps**: what should we read next? propose 3–5 concrete sources/questions.

Report findings; fix the mechanical ones directly, ask before restructuring.

## Logging

`wiki/log.md` is append-only. One entry per operation, newest at the bottom:

```
## [YYYY-MM-DD] ingest | Title of Source
- pages: created `a`, `b`; updated `c`, `d`
- notable: contradicts [[x]] on <point>
```

Verb is one of `ingest | query | lint | refactor`. Keep the `## [date] verb | title` prefix exact — it is grepped:
`grep "^## \[" wiki/log.md | tail -5`

## Hard rules

1. Never modify or delete anything in `raw/`.
2. Never invent a fact or a citation. Unknown is a valid wiki entry — write `TODO` or `(gap)`.
3. Never leave `index.md` or `log.md` stale after a write — same pass, not later.
4. Prefer updating an existing page over creating a near-duplicate; check `index.md` first.
5. Every new page gets at least one inbound link from an existing page. No orphans at birth.
6. Dates are absolute (`2026-08-19`), never relative.
