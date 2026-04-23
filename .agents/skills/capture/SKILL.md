---
name: capture
description: Quickly save a raw thought or note to inbox/ without processing it.
argument-hint: [content or slug]
---

Capture the following to inbox/: $ARGUMENTS

1. If $ARGUMENTS looks like a short slug (one or two words, no spaces or punctuation), use it as the filename: `YYYYMMDD-$ARGUMENTS.md`.
2. Otherwise, generate a short kebab-case slug from the content and name the file `YYYYMMDD-HHMMSS.md` or `YYYYMMDD-slug.md`.
3. Write the raw content as-is — do not reformat, process, or add anything beyond a minimal timestamp comment at the top.
4. Report the file path.

Current timestamp: !`date +%Y%m%d-%H%M%S`
