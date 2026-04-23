# sinapsa

A markdown-based, Obsidian-compatible personal knowledge management (PKM) vault with AI agent support. All content is plain Markdown — no proprietary formats, no build steps, no dependencies.

For agent-specific conventions and behavior rules, see [`AGENTS.md`](AGENTS.md). For full system specifications, see [`SPEC.md`](SPEC.md).

---

## What this is

This system extends a traditional zettelkasten-style note vault by adding AI agents that help you capture, process, and research ideas. You write plain Markdown notes; agents assist with organization and discovery.

**Core principles:**
- **Atomic notes** — one idea per file
- **Dense and precise** — no filler
- **Neutral voice** — second-person or neutral, never first-person
- **Reuse before invent** — prefer existing tags and links before creating new ones
- **Human-in-the-loop** — agents propose; you approve

---

## Directory layout

| Directory | Purpose |
|-----------|---------|
| `inbox/` | Raw, unprocessed captures — thoughts, links, pasted text, voice memos. Anything goes. Files here are ephemeral and meant to be processed. |
| `notes/` | Atomic notes — one idea per file, permanent. Form the knowledge graph of your vault. |
| `journal/` | Daily notes named `YYYY-MM-DD.md`. Append-only. |
| `.agents/skills/` | Agent workflow definitions. Human admin only. |
| `TODO.md` | Running task list. |

---

## Note format

### Frontmatter

All notes (except raw inbox captures) use YAML frontmatter:

```yaml
---
title: Human Readable Title
tags: [tag-one, tag-two]
created: YYYY-MM-DD
---
```

### File naming

| Note type | Convention | Example |
|-----------|------------|---------|
| Atomic note | `kebab-case-idea.md` | `flow-state.md` |
| Daily note | `YYYY-MM-DD.md` | `2026-04-23.md` |
| Inbox file | `YYYYMMDD-slug.md` | `20260423-idea-for-project.md` |

### Links and tags

- **Links:** Use Obsidian wiki-links: `[[note-file-name]]` (no `.md` extension). Place them in a `## Links` section.
- **Tags:** Lowercase kebab-case in frontmatter array, e.g. `tags: [ai-agents, knowledge-management]`. Reuse existing tags from `notes/` before inventing new ones.

---

## Available commands

Invoke these to interact with the AI agent:

| Command | What it does |
|---------|--------------|
| `/capture [content or slug]` | Save raw content to `inbox/` without processing. Great for quick thoughts or pasted text. |
| `/process-inbox` | Classify and route everything in `inbox/` to the right place — ideas become atomic notes, tasks go to `TODO.md`, journal entries go to today's note. Processed files are moved to `inbox/archive/`. |
| `/research [topic or question]` | Research a topic online and save the findings as an atomic note in `notes/`. |

---

## Key files

- [`SPEC.md`](SPEC.md) — System structure, data formats, and workflows.
- [`AGENTS.md`](AGENTS.md) — Agent instructions and conventions.
- [`TODO.md`](TODO.md) — Running task list.
