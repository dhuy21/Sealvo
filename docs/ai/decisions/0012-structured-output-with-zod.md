# 0012. Structured output with zod, then domain checks

- Status: Accepted
- Date: 2026-12-29
- Wave: 1 (D3)

## Context

Today Gemini's JSON is parsed by hand (code fences stripped) and never checked. I07 and I03 need
outputs that follow a shape and pass domain rules: a `**…**` blank holding the target word, one
sentence of at most 30 words, a translation without `**`, the right script.

## Options considered

- zod 4 schemas given to the AI SDK's structured output, validated again on return.
- class-validator classes like the API's HTTP DTOs, plus a hand-written JSON Schema for the model.
- The provider's own schema format, with hand checks.

## Decision

- Each AI task has a zod 4 schema, passed to the AI SDK's structured output and used to validate the
  answer. zod is already used by the web app (4.6.x).
- After the schema, deterministic domain checks run in code. For wave 1: blank present and non-empty,
  word count, no `**` in translations, and a script check for ja-JP, zh-CN and ru-RU. Checks that code
  cannot make (grammar, naturalness, meaning) belong to the evals.
- An output that fails is retried once, then dropped (as the specs say).

## Consequences

- zod is used inside `AiModule` only; HTTP DTOs keep class-validator.
- Every check is unit-tested and reported in tracing, so the "98 % pass the checks" target is measured
  by the same code that enforces it.
