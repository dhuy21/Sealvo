# Decisions

One architecture decision record (ADR) per decision, numbered in order. An accepted ADR is not edited
to change its meaning: a new ADR supersedes it, and both statuses are updated.

| ADR | Title | Status | Date |
| --- | --- | --- | --- |
| [0001](0001-planning-process.md) | Planning process and documentation | Accepted | 2026-12-29 |
| [0002](0002-ai-features-may-change-existing-features.md) | AI features may change existing features | Accepted | 2026-12-29 |
| [0003](0003-first-feature-selection.md) | First feature selection | Accepted | 2026-12-29 |
| [0004](0004-plan-wave-by-wave.md) | Plan wave by wave | Accepted | 2026-12-29 |
| [0005](0005-ai-transparency.md) | AI transparency is a requirement | Accepted | 2026-12-29 |
| [0006](0006-eval-languages-first.md) | Languages the evals cover first | Accepted | 2026-12-29 |
| [0007](0007-ai-content-is-a-suggestion-until-accepted.md) | AI content is a suggestion until the user accepts it | Accepted | 2026-12-29 |
| [0008](0008-explanation-language-is-a-user-setting.md) | The explanation language is a user setting | Accepted | 2026-12-29 |
| [0009](0009-ai-markers-per-field.md) | AI markers per field, suggestions only where they are reviewed | Accepted | 2026-12-29 |
| [0010](0010-model-access-through-ai-sdk.md) | Model access through the Vercel AI SDK, behind a feature-level facade | Accepted | 2026-12-29 |
| [0011](0011-models-chosen-by-eval.md) | Models are chosen per task by eval | Accepted | 2026-12-29 |
| [0012](0012-structured-output-with-zod.md) | Structured output with zod, then domain checks | Accepted | 2026-12-29 |
| [0013](0013-prompts-versioned-in-the-repository.md) | Prompts are versioned files in the repository | Accepted | 2026-12-29 |
| [0014](0014-storage-of-origins-and-suggestions.md) | Storage of field origins and AI suggestions | Accepted | 2026-12-29 |
| [0015](0015-where-wave-1-ai-runs.md) | Where wave 1 AI runs | Accepted | 2026-12-29 |
| [0016](0016-tracing-with-langfuse-cloud-eu.md) | Tracing with Langfuse Cloud, EU region | Accepted | 2026-12-29 |
| [0017](0017-eval-harness.md) | Eval harness: golden sets from open dictionaries, run through the real module | Accepted | 2026-12-29 |
| [0018](0018-ai-quotas.md) | Per-user AI quotas by daily call counts | Accepted | 2026-12-29 |
| [0019](0019-ai-act-article-50-check.md) | EU AI Act Article 50: what was checked for wave 1 | Accepted | 2026-12-29 |

## Template

```markdown
# NNNN. Title

- Status: Proposed | Accepted | Superseded by NNNN
- Date: YYYY-MM-DD

## Context

What forces the decision: the problem, the constraints, what we know.

## Options considered

- Option A: what it is, pros, cons.
- Option B: …

## Decision

What we chose.

## Consequences

What becomes easier, what becomes harder, what we must do next.
```
