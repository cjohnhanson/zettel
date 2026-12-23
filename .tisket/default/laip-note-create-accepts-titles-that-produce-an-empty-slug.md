---
title: note create accepts titles that produce an empty slug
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

`zettel note create` accepts an empty title or a title with no ASCII letters or digits. These titles produce an empty slug, leaving the created note's id with an empty slug part.

This minor defect waits because the current fixes cover only defects that destroy text.

## Cause

`Batch::create` (src/batch.rs:211) calls `bounded_slug(title)` and checks only for a duplicate slug. `bounded_slug` (src/batch.rs:125) calls mdstore's `slugify`, which keeps ASCII letters and digits and trims `-`. A title with no ASCII letters or digits therefore yields an empty slug, which create does not reject.

## Reproduction

At main commit `4902e28`, use `zettel note create` with an empty title in a store where the duplicate-slug check does not reject it. Creation succeeds with an empty slug part in the note's id. Repeat with a title containing no ASCII letters or digits; it also yields an empty slug.

## Acceptance

- Add failing tests first for an empty title and a nonempty title with no ASCII letters or digits. Both must be refused without creating a note.
- The error explains that the title produces an empty slug and must contain an ASCII letter or digit.
- Titles that produce a nonempty slug continue to pass this validation, and the duplicate-slug check still applies.
