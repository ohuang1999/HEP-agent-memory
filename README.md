# agentic_AI — an LLM-maintained wiki

A personal knowledge base built on the [LLM Wiki](./llm-wiki.md) pattern: you curate sources
and ask questions; the agent reads, files, cross-references, and keeps everything consistent.

> **Clone this as `.claude/`.** The schema in `CLAUDE.md` is only picked up when this repo sits
> at `<your-project>/.claude/`, so clone with an explicit target:
> `git clone <url> your-project/.claude`

## Layout

```
raw/          your sources — immutable, the agent never writes here
wiki/         the agent's output: sources, entities, concepts, questions
  index.md      catalog of every page (read first)
  log.md        append-only history of every operation
  overview.md   map of the domain
  synthesis.md  current thesis + confidence
CLAUDE.md     the schema — how the agent must behave. The important file.
tools/        wiki-search, wiki-lint, wiki-new
```

## Using it

| Say | The agent does |
|---|---|
| `ingest raw/foo.md` | reads it, discusses takeaways, writes a source page, propagates to 5–15 pages, updates index + log |
| any domain question | reads index → pages → answers with citations; offers to file the answer under `wiki/questions/` |
| `lint the wiki` | runs `tools/wiki-lint`, then reports contradictions, stale claims, orphans, and gaps worth reading next |

## Tools

```bash
tools/wiki-search "agent" "eval"        # pages containing ANY term (OR), best match first
tools/wiki-lint                         # broken links, orphans, stale pages, un-ingested sources
tools/wiki-new concept tool-use "Tool Use"   # new page from template, dates prefilled
```

## Getting started

1. Drop a source into `raw/` (Obsidian Web Clipper is a good way to get web articles in as markdown).
2. Tell the agent to ingest it.
3. Open this folder as an Obsidian vault to browse — `[[links]]` and graph view work out of the box.

Edit `CLAUDE.md` as conventions evolve; it is the contract the agent follows.
