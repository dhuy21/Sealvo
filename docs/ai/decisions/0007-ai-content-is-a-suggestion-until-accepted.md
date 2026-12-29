# 0007. AI content is a suggestion until the user accepts it

- Status: Accepted
- Date: 2026-12-29

## Context

The owner's rules say the AI never saves content the user has not reviewed and never changes data
without asking. The code today breaks both:

- on add and import (up to 500 words), Gemini writes missing examples and they are saved directly;
- on add, import and edit, Gemini rewrites an example the user wrote, and the rewrite replaces it.

Reviewing 500 examples before an import can be saved would make imports unusable.

## Options considered

- Save the words; AI content is stored as a suggestion until the user accepts it, one by one or all at
  once.
- Treat the whole import as a draft: nothing is saved until the whole file is reviewed on a preview
  screen.
- No AI content on import; the user asks for it later, word by word, with review.

## Decision

The user's own words and fields are saved as they were entered. Anything the AI writes (a missing
example, a correction of the user's example, later a meaning or any other field) is stored as a
suggestion attached to the word. The user accepts, edits or rejects each suggestion, or accepts all of
a package at once. A suggestion never replaces what the user wrote until it is accepted. Accepted
content keeps the marker that it was generated ([ADR 0005](0005-ai-transparency.md)).

## Consequences

- The current enrichment behaviour changes (allowed by
  [ADR 0002](0002-ai-features-may-change-existing-features.md)): it produces suggestions instead of
  writing into the word.
- A word without an accepted example has no `**…**` blank, so Phrase Completion skips it until its
  suggestion is accepted.
- Sealvo needs a place to see and accept pending suggestions, per word and per package.
- BUSINESS_RULES.md is updated when this ships.
