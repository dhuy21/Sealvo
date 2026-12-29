# Roadmap

- Step: B6, wave 1, approved on 2026-12-29
- Planned wave by wave ([ADR 0004](decisions/0004-plan-wave-by-wave.md)); waves 2 to 5 are planned
  once the previous wave is built.

One checkbox is one pull request. A pull request is done when its exit criteria pass, its tests are
green, and the documents it touches (this file, specs, BUSINESS_RULES.md) are updated in the same
pull request.

## Wave 1: AI core, better examples, autofill

Specs: [S01](features/S01-explanation-language.md), [S02](features/S02-ai-suggestions.md),
[I07](features/I07-better-examples.md), [I03](features/I03-autofill-word.md). Decisions: ADR 0010 to
0019.

| # | Pull request | Depends on | Exit criteria |
| --- | --- | --- | --- |
| [ ] 1.0 | **Spike** (throwaway branch, not merged): AI SDK 7 with the Google provider inside the real NestJS build, a zod structured output from Gemini, a Vitest test with the SDK's mock model, one trace in Langfuse EU | — | `nest build`, lint and tests pass; the trace is visible; findings written into ADR 0010 |
| [ ] 1.1 | **AiModule**: AI SDK and Google provider, model per task from config, structured output with zod and one retry, prompt files with id and version, domain-check helpers. The current example generation moves onto it **with today's behaviour**; `@google/genai` removed | 1.0 | Existing tests pass; no change visible to users; checks unit-tested |
| [ ] 1.2 | **Tracing and quotas**: Langfuse telemetry from API and worker, pseudonymous user ids; daily quotas in Redis with French 429 messages; environment variables documented | 1.1 | A call shows feature, model, prompt version, tokens, latency and checks in Langfuse; quota tests pass |
| [ ] 1.3 | **Eval harness**: golden set format, extraction from kaikki.org dumps for the six languages, runner on `AiModule`, judge with one question per criterion, calibration against the owner's en-GB labels, results to Langfuse | 1.2 | A baseline run of today's prompts and model, with per-language numbers, recorded |
| [ ] 1.4 | **S01 explanation language**: user setting, `GET /auth/me`, `PATCH /account/profile`, dashboard field | — | S01 acceptance criteria |
| [ ] 1.5 | **S02 storage and API**: migration (`field_origins`, `example_translation`, `ai_suggestions`), suggestion lifecycle (create, accept, edit and accept, reject, discard on manual edit, accept all), owner-only endpoints, copy and clone carry origins | 1.1 | S02 acceptance criteria on the API side |
| [ ] 1.6 | **S02 interface**: words page badge, side-by-side review, banner with "Tout accepter"; "IA" tags on words page and flashcard; translation on the flashcard | 1.5 | S02 acceptance criteria on the web side |
| [ ] 1.7 | **I07 better examples**: suggestion job through the outbox and a new queue; add, bulk add, import and edited examples enqueue it; the import no longer calls the AI before saving; "Générer" and "Régénérer"; journal progress; models chosen by eval | 1.3, 1.4, 1.6 | I07 acceptance criteria; eval targets met (98 % checks, 90 % judge) |
| [ ] 1.8 | **I03 autofill**: synchronous endpoint with the sense picker; add-words form button, "IA" tags, "Proposition IA" with "Remplacer" and "Garder"; origins saved | 1.3, 1.4, 1.5 | I03 acceptance criteria; eval targets met (95 % types, 90 % judge, 95 % under 6 s) |

Notes:

- 1.4 has no dependency and can be done at any point before 1.7.
- 1.1 keeps today's behaviour on purpose: the behaviour change of I07 comes in 1.7, so a regression
  is easy to place.
- Before production: `/terms` names the model provider and Langfuse as processors
  ([ADR 0016](decisions/0016-tracing-with-langfuse-cloud-eu.md)).
