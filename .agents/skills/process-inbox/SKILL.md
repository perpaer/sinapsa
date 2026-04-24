---
name: process-inbox
description: Process all files in inbox/ by routing each item to the right destination — notes, tasks, journal, resources, or discard.
---

Process all files in `inbox/` (excluding `inbox/archive/` if it exists).

## Step 1 — Classify each item

Read the full contents and determine what kind of content it is:

| Type | Signal | Action |
|------|--------|--------|
| **Idea / knowledge** | Concepts, learnings, questions worth exploring, opinions | Create atomic note(s) in `notes/` |
| **Task / action** | Something to do, fix, buy, set up, follow up on | Add to `TODO.md` |
| **Journal** | Personal reflection, diary entry, "today I...", mood | Append to today's journal note in `journal/` (create it if it doesn't exist, following the daily note template) |
| **Resource** | URL, article, book, paper, external reference to keep | Save in `resources/` as a markdown file |
| **Discard** | Junk, already handled, clearly ephemeral with no lasting value | Ask the user before deleting |

A single inbox file can produce output in multiple categories (e.g. a note that also contains a task).

## Step 2 — Execute per type

**Atomic note** (`notes/`):
- File name: `kebab-slug.md` — named after the idea, no date prefix
- YAML frontmatter: `title`, `tags`, `created`
- Sections: Main idea, optional body sections, References
- Scan existing `notes/` to find related notes; add `[[wiki-links]]` where they fit naturally in the note
- Check existing tags before inventing new ones

**Task** (`TODO.md`):
- Append a `- [ ] <task description>` line under the existing task list
- Keep the description concise and actionable

**Journal entry** (`journal/YYYY-MM-DD.md`):
- Append content under an appropriate heading in today's note
- If today's journal note doesn't exist, create it using the daily note template in `templates/`

**Resource** (`resources/`):
- File name: `kebab-slug.md`
- YAML frontmatter: `title`, `url` (if applicable), `tags`, `created`
- Include a brief summary of why it's worth keeping

## Step 3 — Archive

Move each processed inbox file to `inbox/archive/` (create the directory if it doesn't exist).

## Step 4 — Report

Summarize what was created or updated for each inbox file processed.
