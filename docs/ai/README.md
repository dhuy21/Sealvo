# AI in Sealvo: planning

This folder is the single source of truth for adding AI features to Sealvo: what we want, what we
decided and why, and in which order we build it. Nothing AI-related is built unless it is written here
first.

## Current step

**Wave 1 is planned; building starts with PR 1.0 (spike)** of the [roadmap](roadmap.md). Wave 1
technical decisions are ADR 0010 to 0019. The wave 1 specs are approved:
[S01](features/S01-explanation-language.md), [S02](features/S02-ai-suggestions.md),
[I07](features/I07-better-examples.md), [I03](features/I03-autofill-word.md). One-pagers of every
feature: [features/one-pagers.md](features/one-pagers.md).
B0 to B3 are done; the selected features and their waves are in
[ADR 0003](decisions/0003-first-feature-selection.md). From B4 on, planning goes one wave at a time
([ADR 0004](decisions/0004-plan-wave-by-wave.md)).

## Process

Features come before technology: learner problems → features → specs → technical decisions →
roadmap. Each step is reviewed and approved before the next one starts.

| Step | What | Output | Status |
| --- | --- | --- | --- |
| B0 | Documentation and working rules | this folder, [ADR 0001](decisions/0001-planning-process.md) | done |
| B1 | Context and goals: why AI, for whom, what success means | [context.md](context.md) | done |
| B2 | Broad brainstorm along the learner journey, no technology yet | `brainstorm/` | done |
| B3 | Score ideas (value, effort, risk) and pick the first set | `brainstorm/`, a decision | done |
| B4 | Spec each picked feature: flows, acceptance criteria, out of scope | `features/` | wave 1 done |
| B5 | Technical decisions, one ADR each, research only when a decision needs it | `decisions/` | wave 1 done |
| B6 | Roadmap: build order, one pull request per item | `roadmap.md` | wave 1 done |

## Folder map

| Path | Holds |
| --- | --- |
| [context.md](context.md) | Product, learners, constraints, what AI the code has today, goals |
| `brainstorm/` | One file per session, `YYYY-MM-DD-topic.md`: ideas, scores, open points |
| `features/` | [one-pagers.md](features/one-pagers.md) for every selected feature, then one detailed spec per feature, `Inn-name.md`, wave by wave; `Snn-name.md` for behaviour shared by several features |
| [decisions/](decisions/README.md) | Architecture decision records (ADR), one per decision, with an index |
| [open-questions.md](open-questions.md) | Questions not answered yet, and who must answer them |
| [roadmap.md](roadmap.md) | Build order with checkboxes, one pull request per item |

## Working rules

1. Read this file, [context.md](context.md) and the [decision index](decisions/README.md) before any
   AI-related work.
2. A decision is written as an ADR as soon as it is made, before work continues. A decision is changed
   only by a new ADR that supersedes the old one.
3. No feature is built without an approved spec in `features/`.
4. Anything unclear goes to [open-questions.md](open-questions.md) and is asked, not guessed.
5. Discussions happen in Vietnamese; these documents are written in English.

## References (not binding)

- [BUSINESS_RULES.md](../../BUSINESS_RULES.md): product rules as implemented.
- A research report on AI stacks and the French market (November 2026) is kept locally, outside the
  repository (`reports/`). It is background material only: its recommendations are not decisions.
