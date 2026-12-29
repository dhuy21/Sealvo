# I03. Autofill a word

- Step: B4, wave 1, detailed spec, approved on 2026-12-29
- One-pager: [one-pagers.md](one-pagers.md#i03-autofill-a-word)
- Builds on: [S01 explanation language](S01-explanation-language.md); field origins from
  [S02](S02-ai-suggestions.md)

## Problem

A word card in the add-words form has eleven fields: word, language, subject, type, pronunciation,
level, meaning, example, synonyms, antonyms, grammar. Most must be typed or looked up by hand.

## Story

In the add-words form, I type a word and choose its language, press **Remplir avec l'IA**, and the
card fills in. I check, change what I want, and save.

## Behaviour

- The button is on each card, enabled once the word and the language are set. A subject already typed
  is passed to the AI as a hint about the sense.
- **Several senses**: when the word has more than one common sense (or type), the AI lists up to five,
  each with a short gloss in my explanation language; I pick one before anything is filled.
- **Fields the AI proposes**: subject, type, pronunciation (IPA), meaning (in my explanation
  language), example with a `**…**` blank, the example's translation, synonyms, antonyms (in the
  word's language, comma-separated), grammar.
- **Not touched**: word, language, level.
- **Empty fields** are filled with the AI value and show an "IA" tag in the card.
- **Fields I had already filled** keep my value; the AI value is shown under the field as
  "Proposition IA : …" with **Remplacer** and **Garder**.
- Nothing is saved until I press the form's save button. Saving records each field's origin (S02):
  "AI" if the AI value is unchanged, "AI, edited" if I changed it, "user" otherwise. Since I reviewed
  the card, these values are saved directly, not as suggestions.
- A saved example that came from autofill already has its blank and translation, so I07 creates no
  suggestion for it.
- Errors: if the AI is unavailable or the quota is reached, a French message says so and the card is
  left as it was.

## Changes to existing features

- Add-words form: the button, the sense picker, the "IA" tags and the per-field proposals.
- Word saving: field origins (S02).

## Measures (targets agreed on 2026-12-29, to revisit after the first eval run)

- Accuracy on the golden sets of the six eval languages: type matches the reference in at least 95 %
  of cases; meaning, pronunciation and example pass the LLM judge in at least 90 %.
- Response time: 95 % of autofills under 6 seconds.
- In daily use: share of AI fields saved unchanged; time to add ten words with and without autofill
  (measured once by the owner as a baseline, then from usage).

## Acceptance criteria

- With only the word and the language set, pressing the button fills every proposed field, each with
  an "IA" tag.
- With the meaning already typed, the meaning stays mine and the AI meaning is offered under it;
  **Remplacer** swaps it, **Garder** dismisses it.
- A word with several senses shows the sense picker first; the chosen sense drives every field.
- The meaning is written in my explanation language (S01).
- Changing an AI value before saving stores the field as "AI, edited".
- With the AI down, a message appears and the card does not change.

## Out of scope

- Autofill in the Excel import and in the inline edit of the words page.
- One button that fills every card at once.
- Grounding in dictionary data (wave 2).
