# Context and goals

Step B1, approved on 2026-12-29.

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
- Only the AI area is being developed. The rest of the app (spaced repetition, levels, games, auth,
  pipeline) is considered done; an AI feature may change it where the feature needs it
  ([ADR 0002](decisions/0002-ai-features-may-change-existing-features.md)).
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

## Goals

Answers of 2026-12-29.

- **Why:** both learner value and AI engineering skill. Every feature must be useful to a learner and
  built well enough to present to employers.
- **Who first:** the owner, as a learner using Sealvo every day.
- **Technology coverage:** the chosen set of features must, together, exercise generative AI (text,
  image, audio), a full RAG pipeline, AI agents, multi-agent, an MCP server, GraphRAG or a knowledge
  graph, guardrails, a recommender, a self-hosted open-weight model and the A2A protocol. Features
  still start from learner problems; coverage is a selection criterion in B3.
- **Success:**
  - the owner uses the AI features daily and finds learning faster or less tedious;
  - results are measurable with numbers (for example time to build a package, eval scores of AI
    content, recall rates);
  - the project is presentable as a portfolio: in production, documented, explainable in an interview.
- **The AI never:**
  - saves content the user has not reviewed (words, meanings, examples, packages);
  - changes or deletes the user's data without asking first.
