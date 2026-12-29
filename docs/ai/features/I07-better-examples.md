# I07. Better examples

- Step: B4, wave 1, detailed spec, approved on 2026-12-29
- One-pager: [one-pagers.md](one-pagers.md#i07-better-examples)
- Builds on: [S01 explanation language](S01-explanation-language.md),
  [S02 AI suggestions](S02-ai-suggestions.md)

## Problem

Sealvo already asks Gemini for examples, but:

- the output is not checked: an example can lack the `**…**` blank that Phrase Completion needs;
- examples are saved without review, and an example the user wrote is rewritten by the AI on add,
  import and **every inline edit** (the edit form always sends the example, and the API rewrites any
  example it receives);
- there is no translation, so a learner may not understand the sentence.

## Story

As a learner, each word I add gets a suggested example in the word's language, with the target word
marked, and its translation in my explanation language. I accept, edit, regenerate or reject it. An
example I wrote is never changed without my approval.

## Behaviour

When a word is saved (add form, bulk add, Excel import, inline edit):

| The saved example | What the AI does |
| --- | --- |
| empty | suggests an example with a `**…**` blank, and its translation |
| written by the user, with a blank | suggests a translation only |
| written by the user, without a blank | suggests the same sentence with the target word marked, and its translation; if it also corrects the sentence, the suggestion says so (S02) |
| unchanged by an inline edit | nothing (no more rewrite on every edit) |

On request, from the words page: **Générer un exemple** for a word without one, **Régénérer** on a
pending suggestion.

An example suggestion is valid only if:

- it contains at least one `**…**` blank, each blank holding a form of the target word;
- it is one sentence in the word's language, at most 30 words;
- its translation is in the user's explanation language and contains no `**`.

An invalid output is retried once, then dropped: the word stays without a suggestion, and the failure
is recorded for tracing. A failure never blocks or slows saving the words.

Excel import and bulk add: words are saved first and usable at once; suggestions arrive afterwards,
and the activity journal shows their progress.

Labels: accepted AI examples and translations carry the "IA" tag (S02).

## Changes to existing features

- The current Gemini enrichment no longer writes into the word: it creates suggestions, after the
  words are saved.
- Inline edit no longer triggers a rewrite.
- The flashcard back shows the translation under the example, with its tag.
- Phrase Completion is unchanged in code: it reads the saved example, which only ever holds accepted
  content.
- [BUSINESS_RULES.md](../../../BUSINESS_RULES.md): the Gemini paragraph of "Words" is rewritten.

## Measures (targets agreed on 2026-12-29, to revisit after the first eval run)

- Share of outputs that pass the checks above, on the golden sets of the six eval languages
  ([ADR 0006](../decisions/0006-eval-languages-first.md)): at least 98 %.
- LLM-judge pass rate (correct grammar, natural, matches the given meaning and type, faithful
  translation), per language: at least 90 %.
- In daily use: share of suggestions accepted as is, edited, rejected, regenerated.

## Acceptance criteria

- Adding a word without an example creates a pending example suggestion with a translation; the
  saved word has no example until I accept.
- Adding a word with my own example containing a blank leaves the example untouched and suggests only
  a translation.
- Adding a word with my own example without a blank leaves the example untouched and suggests a
  marked version.
- Editing only the meaning of a word does not create or change any example.
- Importing 500 words saves the words without waiting for the AI; the suggestions appear afterwards,
  with progress in the journal.
- If the AI provider is down, words are saved normally and no suggestion appears.
- Accepting the suggestion makes the word playable in Phrase Completion.

## Out of scope

- Adapting examples to a learner level (dropped on 2026-12-29).
- Grounding examples in real sentences (wave 2).
- Audio of the translation.
