# Context and goals

Step B1. Sections marked **to confirm** are proposed and wait for the owner's approval.

## Product

Sealvo is a vocabulary-learning web app ([README](../../README.md),
[BUSINESS_RULES.md](../../BUSINESS_RULES.md)):

- Users keep word **packages** (private, protected or public; public ones can be copied), add words by
  hand or by Excel import (up to 500 words).
- Words are reviewed with **flashcards** and **seven games**. A level system (`x`, `0`, `1`, `2`, `v`)
  with review intervals of 0, 2, 4, 10 and 20 days decides when a word is due. Completing every game of
  a level promotes all the due words of that level in the package at once.
- A daily **streak**, a **dashboard**, an activity journal and **reminder emails** (up to four a day).
- 18 languages (`VALID_LANGS`). Pronunciation audio from Google Cloud Text-to-Speech.

## Learners

- People living in France who learn a foreign language. The UI is in French.
- There are no real users yet: production holds no user data to preserve.

## Constraints

- One developer.
- Model and API cost is not a constraint.
- Only the AI area changes. The rest of the app (spaced repetition, levels, games, auth, pipeline) is
  considered done and stays as it is.
- Learners are in the EU: GDPR applies, and the EU AI Act applies to AI features offered to them.

## AI in the code today

One feature, `apps/api/src/gemini/gemini.service.ts` with `words/words-enrichment.service.ts`:

- On add, import and edit, Gemini (`gemini-2.5-flash`) writes a missing example sentence, and
  `gemini-2.5-flash-lite` rewrites an existing one, so the target word is wrapped in `**…**`. Phrase
  Completion needs that blank.
- Batches of 25 words; circuit breaker, timeout and retry; a failure never blocks saving.
- The JSON answer is parsed by hand and not checked: an example without a blank is saved as is.
- No tracing or cost tracking: failures are a log line.

## Reusable building blocks

The import pipeline already gives background jobs with progress: MySQL outbox → RabbitMQ (retry and
failed queues) → worker → job tracker in Redis → SSE to the browser → activity journal. Redis also
holds rate limits and caches.

## Goals (to confirm)

To be filled in B1:

- Why add AI to Sealvo: the learner problems it should solve.
- Who benefits first.
- What success looks like, and how we would notice it.
- What the AI must never do.
