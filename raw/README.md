# raw/

Immutable sources. The LLM reads from here and **never writes here**.

- One file per source. Markdown preferred (Obsidian Web Clipper works well).
- Name files descriptively: `2026-04-anthropic-agent-skills.md`, not `article1.md`.
- Images and attachments → `raw/assets/`.
- PDFs, transcripts, notes, data files are all fine.

To ingest: drop the file here and tell the agent `ingest raw/<file>`.
