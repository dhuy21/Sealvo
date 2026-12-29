# 0014. Storage of field origins and AI suggestions

- Status: Accepted
- Date: 2026-12-29
- Wave: 1 (D5)

## Context

[S02](../features/S02-ai-suggestions.md) needs, for each word in a package, the origin of each field
and at most one pending suggestion per field; [I07](../features/I07-better-examples.md) adds a
translation of the example. In the schema, `words` (word, subject, language) is shared by every
package, `word_details` (meaning, example, pronunciation…) belongs to one package's view of a word,
and `learning` links a detail to a package with the key `(detail_id, package_id)`. Copying a package
and editing a shared detail both clone `word_details` rows.

## Options considered

- Origins: a JSON column on `word_details`; one `*_origin` column per field; a separate table with one
  row per field.
- Suggestions: a table keyed by `(detail_id, package_id, field)`; `*_suggestion` columns on
  `word_details`.

## Decision

- `word_details.field_origins`: JSON, one entry per AI-touched field, for example
  `{"example": {"origin": "ai", "prompt": "example", "version": 1, "model": "…"}}` with `origin` one of
  `ai` or `ai_edited`. A field without an entry was typed by the user.
- `word_details.example_translation`: nullable text.
- Table `ai_suggestions`: one row per pending suggestion, unique on `(detail_id, package_id, field)`,
  holding the proposed value (JSON, so an example and its translation travel together), whether it
  changes text the user wrote, and the prompt id, version and model. Accepted and rejected suggestions
  are deleted; no history is kept.

## Consequences

- One migration for wave 1; later fields need no schema change.
- Copying a package and cloning a detail carry origins and translation with the row; the copy code
  must list the new columns. Pending suggestions are not copied (S02).
- Deleting a word or a package deletes its suggestions (foreign keys on `learning`).
