---
title: note edits change the written form of numbers in unmodeled front matter keys
status: todo
priority: '2'
assignee: null
due_date: null
labels:
- bug
depends_on: []
created: 2026-12-22T19:51:40Z
updated: 2026-12-22T19:51:40Z
---

Editing a zettel note changes `ver: 1.10` to `ver: 1.1` when `ver` is a front matter key that zettel does not model. The edit loses the value's original written form.

This issue waits for the maintainer to decide whether keys that zettel does not model must keep their written form or whether the conversion should be documented.

## Cause

The value is parsed as a YAML number and written back from that number. The original text is lost during this conversion. The same defect exists in tisket.

## Reproduction

At main commit `4902e28`, with `mdstore-core` locked at `0.5.0`, edit a note whose YAML front matter contains `ver: 1.10`. Inspect the saved file: the value is now `ver: 1.1`.

## Acceptance

- Record the decision for front matter keys that zettel does not model: preserve their written form or document the conversion.
- If preservation is chosen, add a failing test first and fix the edit so that `ver: 1.10` remains `ver: 1.10` in the saved file.
- If conversion is chosen, document that edits parse these values as YAML numbers and write them back in a form that can differ from the original, including the `1.10` to `1.1` example. Add a test that records this behavior.
