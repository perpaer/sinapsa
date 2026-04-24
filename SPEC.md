# SPEC.md — Agentic Note-Taking System

> Source of truth for the agentic personal knowledge management system. This document specifies the system's structure, data formats, and workflows.

---

## 1. System Overview

This is an **agentic personal knowledge management (PKM)** system. It extends a traditional note vault by utilizing AI agents to give the system "super powers".

Inspired by zettelkasten, built with agents in mind.

---

## 2. Core Principles

| Principle | Description |
|-----------|-------------|
| **Atomic notes** | One idea per file. If a note covers two distinct ideas, split it into two files. |
| **Dense and precise** | No filler. Every sentence carries information. |
| **Neutral voice** | Write in second-person or neutral voice — not first-person. |
| **Reuse before invent** | Prefer existing tags and wiki-links before creating new ones. Scan `notes/` to find established conventions. |
| **Human-in-the-loop** | Agents propose; humans approve. No destructive or unreviewable changes happen without explicit instruction. |
| **Least privilege** | Agents receive minimal permissions with time-limited scopes. Changes are transparent and reversible. |
| **Markdown-native** | All content is plain Markdown. No proprietary formats. Everything is human-readable and version-control friendly. |

---

## 3. Directory Structure

```
.
├── .agents/                  Agent configurations
│   └── skills/               Agent skills (SKILL.md files)
├── inbox/                    Raw capture — unprocessed, ephemeral
│   └── archive/              Processed inbox files moved here
├── notes/                    Atomic notes — one idea per file
├── journal/                  Daily notes named YYYY-MM-DD.md
├── SPEC.md                   This document — source of truth
├── AGENTS.md                 AI agent instructions and conventions
├── TODO.md                   Task list
└── README.md                 Human-facing project overview
```

### Directory Specifications

| Directory | Purpose | Lifetime |
|-----------|---------|----------|
| `inbox/` | Raw, unprocessed thoughts, links, pasted text, voice memos. Anything goes. | Ephemeral — processed and archived |
| `notes/` | Atomic notes covering one idea each. Well-formed frontmatter, linked to related notes. | Permanent — the knowledge graph |
| `journal/` | Daily journal entries. Created from template. | Permanent but append-only |
| `.agents/skills/` | Agent workflow definitions. Each skill is a Markdown file with frontmatter. | Version-controlled |

---

## 4. Note Format Specification

### 4.1 Frontmatter

All notes use **YAML frontmatter** at the top of the file, delimited by `---`.

**Standard note frontmatter:**
```yaml
---
title: Human Readable Title
tags: [tag-one, tag-two]
created: YYYY-MM-DD
---
```

**Daily note frontmatter:**
```yaml
---
date: YYYY-MM-DD
tags: [journal]
---
```

**Field specifications:**

| Field | Required | Format | Description |
|-------|----------|--------|-------------|
| `title` | Yes | String | Human-readable title of the note |
| `tags` | Yes | Array of strings | Lowercase kebab-case tags |
| `created` | Yes (notes) | `YYYY-MM-DD` | Date the note was created |
| `date` | Yes (daily notes) | `YYYY-MM-DD` | Date of the journal entry |

### 4.2 File Naming

| Note Type | Naming Convention | Example |
|-----------|-------------------|---------|
| Atomic note | `kebab-case-idea-name.md` | `flow-state.md` |
| Daily note | `YYYY-MM-DD.md` | `2026-04-23.md` |
| Inbox file | `YYYYMMDD-slug.md` or `YYYYMMDD-HHMMSS.md` | `20260423-idea-for-project.md` |

**Rules:**
- No date prefix on atomic notes — name the file after the idea
- Daily notes are the only exception to the kebab-case rule
- Inbox files use a date prefix for chronological ordering

### 4.3 Link Format

- Use **Obsidian wiki-link format**: `[[note-title]]`
- Link to the note's **file name without the `.md` extension**
- Always add links to related notes when creating or editing any note
- Place links in the **Links** section of the note

### 4.4 Tag Format

- Stored in frontmatter as an array: `tags: [foo, bar]`
- Lowercase kebab-case: `ai-agents`, `knowledge-management`
- Use existing tags before inventing new ones — scan `notes/` first
- Tags are the primary mechanism for thematic grouping

---

## 5. Inbox Processing Workflow

Files in `inbox/` (excluding `inbox/archive/`) are classified and routed to their proper destination.

### Classification

| Type | Signal | Destination |
|------|--------|-------------|
| **Idea / knowledge** | Concepts, learnings, questions, opinions | Atomic note(s) in `notes/` |
| **Task / action** | Something to do, fix, buy, set up, follow up | `TODO.md` |
| **Journal** | Personal reflection, diary entry, "today I...", mood | Today's journal in `journal/` |
| **Discard** | Junk, already handled, clearly ephemeral | Delete after confirmation |

A single inbox file can produce output in multiple categories (e.g., a note that also contains a task).

### Routing rules

**Atomic note (`notes/`):**
- Filename: `kebab-slug.md` — named after the idea, no date prefix
- YAML frontmatter: `title`, `tags`, `created`
 - Sections: Main idea, (optional body sections), References
 - Links to related notes via `[[wiki-links]]` wherever they fit naturally in the note

Body sections are flexible — add H2/H3 headings between `Main idea` and `References` as needed (e.g. `## Components`, `## Why it matters`, `## Limitations`). Keep the standard skeleton lightweight; expand only when the idea warrants it.

**Task (`TODO.md`):**
- Task list item: `- [ ] <task description>`
- Concise and actionable descriptions

**Journal entry (`journal/YYYY-MM-DD.md`):**
- Appended under an appropriate heading

### Archival

After processing, files are moved to `inbox/archive/`.

---

## 6. Agent Skills

Agent workflows are defined as Markdown files in `.agents/skills/<skill-name>/SKILL.md`. Each skill has YAML frontmatter (`name`, `description`, `argument-hint`).

Available skills:
- `/capture` — Save raw content to `inbox/`
- `/process-inbox` — Classify and route inbox items
- `/research` — Research a topic and save findings to `notes/`

See `AGENTS.md` for agent invocation details, constraints, and behavior rules.
