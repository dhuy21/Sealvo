# 0017. Eval harness: golden sets from open dictionaries, run through the real module

- Status: Accepted
- Date: 2026-12-29
- Wave: 1 (D8)

## Context

The wave 1 targets (98 % of outputs pass the checks, 90 % pass the judge, 95 % correct word types)
need golden sets for en-GB, es-ES, de-DE, ja-JP, zh-CN and ru-RU
([ADR 0006](0006-eval-languages-first.md)), and a judge that can be trusted
([ADR 0011](0011-models-chosen-by-eval.md)). The owner can label English, and can read French, the
default explanation language; not the other four learned languages.

## Options considered

- Reference data from open dictionaries (Wiktionary, through the kaikki.org dumps), with the owner
  reviewing a sample in the languages they know.
- References drafted by the strongest model, reviewed by the owner where possible.
- References written by the owner or native speakers.

## Decision

- **Golden sets** are JSONL files in the repository, one per task and language. Word type,
  pronunciation and reference senses come from Wiktionary (kaikki.org dumps). The owner reviews a
  sample in en-GB. The files state their source and licence (CC BY-SA).
- **Runner**: a TypeScript script that calls `AiModule` itself, so the evals exercise the same prompts,
  schemas and domain checks as production. It runs on demand, not in CI, and pushes results to
  Langfuse ([ADR 0016](0016-tracing-with-langfuse-cloud-eu.md)) by prompt version and model.
- **Judge**: one narrow pass/fail question per criterion (grammar, naturalness, matches the meaning,
  faithful translation). It is calibrated on owner labels in en-GB, and on French translations for
  naturalness, by true-positive and true-negative rates, before its scores count.

## Consequences

- For es-ES, de-DE, ja-JP, zh-CN and ru-RU, judge scores rest on English calibration and on dictionary
  references: a known limit, written next to every result. A native-speaker review can be added later.
- Building the golden sets needs a small extraction step from the dumps (tens of words per language).
- The deterministic checks also run as unit tests in CI, with mock models.
