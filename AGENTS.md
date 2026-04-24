# AGENTS.md

Guide for OpenCode sessions in this repo. For system structure, data formats, and conventions, read `SPEC.md`.

## What this repo is

A **markdown-based (Obsidian-compatible) agentic PKM vault** — not a software project. There are no build, test, lint, or typecheck commands. All content is plain Markdown notes, templates, and skill definitions.

## Directory boundaries

| Directory | Purpose | Agent writes? |
|-----------|---------|---------------|
| `inbox/` | Raw, unprocessed captures. Files are ephemeral. | Yes (via `capture` skill only) |
| `notes/` | Atomic notes — one idea per file, permanent. | Yes (via skills), but never bulk-edit without confirmation |
| `journal/` | Daily notes (`YYYY-MM-DD.md`). | Yes (append only) |
| `.agents/skills/` | Skill definitions (Markdown with YAML frontmatter). | **No** — human admin only |
| `TODO.md` | Running task list. | Yes (append `- [ ]` items during `process-inbox` only) |

## Note format reminders

- **Frontmatter** required on all notes except inbox captures (`SPEC.md §4.1` for exact schema).
- **Filenames:** atomic notes are `kebab-case-idea.md` (no date prefix); daily notes are `YYYY-MM-DD.md`; inbox files are `YYYYMMDD-slug.md`.
- **Links:** Obsidian wiki-links `[[note-file-name]]` (no `.md` extension) placed where they fit naturally in the note.
- **Tags:** Lowercase kebab-case in frontmatter array. Reuse existing tags — scan `notes/` first.
- **Voice:** Neutral or second-person. Dense, no filler. **Never first-person** (no "I think...").

## Agent constraints

- **Do not** rename, delete, or move existing notes without explicit confirmation.
- **Do not** reorganize directories, modify `templates/`, or create git commits without explicit instruction.
- **Do not** make unreviewable bulk changes to `notes/`.
- Proposed edits to existing notes should be presented as diffs/summaries before applying.
- Err on the side of asking rather than assuming.

## Skill system

Agent workflows are defined as Markdown files in `.agents/skills/<skill-name>/SKILL.md`. Each has YAML frontmatter (`name`, `description`, `argument-hint`).

When a user invokes a skill (e.g. `/capture`, `/process-inbox`), read the matching `SKILL.md` and follow it exactly. Do not improvise steps.

### `/capture [content or slug]`

Save raw content to `inbox/` without processing.

1. If the argument looks like a short slug (one or two words, no spaces), use it as the filename: `YYYYMMDD-$ARGUMENTS.md`.
2. Otherwise, generate a short kebab-case slug from the content and name the file `YYYYMMDD-slug.md`.
3. Write the raw content as-is — do not reformat, process, or add anything beyond a minimal timestamp comment.
4. Report the file path.

### `/process-inbox`

Process all files in `inbox/` (excluding `inbox/archive/`) by classifying and routing each item. See `SPEC.md §5` for classification and routing rules.

Key steps:
1. Classify each item (idea, task, journal, discard).
2. Execute per type (create atomic note, append task, append journal entry).
3. Move processed files to `inbox/archive/` (create directory if missing).
4. Report what was created or updated.

When creating notes during processing:
- Scan existing `notes/` for related notes; add `[[wiki-links]]` where they fit naturally in the note.
- Check existing tags before inventing new ones.

### `/research [topic or question]`

Research a topic online and save findings as an atomic note in `notes/`.

1. Search the web for relevant, reliable information.
2. Synthesize into one or more atomic notes (one core idea per note; split if research covers two distinct ideas).
3. Scan `notes/` for related notes to link (`[[wiki-links]]`) and existing tags to reuse.
4. Create the note with a kebab-case filename named after the idea (not the query).
5. Use today's date for `created`. List source URLs in References.
6. Report the created file path(s).

Writing style: second-person or neutral voice, dense and precise, no filler, no first person.

## Key files

- `SPEC.md` — System structure, data formats, and workflows.
- `TODO.md` — Append tasks here; do not add tasks outside of `process-inbox` unless explicitly instructed.
