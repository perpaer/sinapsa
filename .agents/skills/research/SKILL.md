---
name: research
description: Research a topic online and save findings as an atomic note in notes/
argument-hint: [topic or question]
allowed-tools: Read Grep Fetch
---

Research the topic: $ARGUMENTS

Steps:
1. Search the web for relevant, reliable information on the topic.
2. Synthesize what you find into a single atomic note covering one core idea. If research naturally covers two distinct ideas, create two separate notes.
3. Scan all files in `notes/` to:
   - Find related notes to link (add as `[[wiki-links]]` in the Links section)
   - Reuse existing tags before inventing new ones
4. Create the note in `notes/` with a kebab-case filename named after the idea (not the query).
5. Use today's date for the `created` field.
6. List source URLs in the References section.
7. Report the created file path(s) to the user.

Note format:
---
title: ...
tags: [...]
created: YYYY-MM-DD
---

# Title

## Main idea

## Links
-

## References
-

Writing style: second-person or neutral voice, dense and precise, no filler. Do not write in first person.
