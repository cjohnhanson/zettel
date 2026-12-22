---
title: note show reports not found when two notes share a slug
status: todo
priority: '3'
assignee: null
due_date: null
labels:
- bug
depends_on: []
created: 2026-12-22T19:51:40Z
updated: 2026-12-22T19:51:40Z
---

`zettel note show` reports that a note is not found when two note files share the requested slug. Both notes exist, but the error hides the ambiguity and gives the caller no matching ids to choose from.

This minor defect waits because the current fixes cover only defects that destroy text.

## Cause

`resolve_id` (src/repo.rs:242) collects slug matches and returns a note only when exactly one matches. Two matches fall through to `NoteNotFound`. The 4-character prefix branch in the same function already returns `AmbiguousPrefix` for ambiguous matches.

## Reproduction

At main commit `4902e28`, put note files `aa11-s.md` and `bb22-s.md` in one store. Run `zettel note show s`. The command reports that the note is not found instead of reporting that the slug matches both notes.

## Acceptance

- Add a failing test first: with `aa11-s.md` and `bb22-s.md` in one store, `zettel note show s` returns an ambiguity error naming `aa11-s` and `bb22-s`.
- An ambiguous slug error names every matching id, including when more than two notes share the slug.
- A slug with one match still resolves to that note; a slug with no matches still returns `NoteNotFound`. The existing ambiguity behavior for 4-character prefixes remains intact.
