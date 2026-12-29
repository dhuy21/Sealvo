# AI in Sealvo: planning

This folder is the single source of truth for adding AI features to Sealvo: what we want, what we
decided and why, and in which order we build it. Nothing AI-related is built unless it is written here
first.

## Current step

**B3: scoring and selection**. B0, B1 and B2 are done; the idea list is
[brainstorm/2026-12-29-feature-ideas.md](brainstorm/2026-12-29-feature-ideas.md).

## Process

Features come before technology: learner problems → features → specs → technical decisions →
roadmap. Each step is reviewed and approved before the next one starts.

| Step | What | Output | Status |
| --- | --- | --- | --- |
| B0 | Documentation and working rules | this folder, [ADR 0001](decisions/0001-planning-process.md) | done |
| B1 | Context and goals: why AI, for whom, what success means | [context.md](context.md) | done |
| B2 | Broad brainstorm along the learner journey, no technology yet | `brainstorm/` | done |
| B3 | Score ideas (value, effort, risk) and pick the first set | `brainstorm/`, a decision | in progress |
| B4 | Spec each picked feature: flows, acceptance criteria, out of scope | `features/` | — |
| B5 | Technical decisions, one ADR each, research only when a decision needs it | `decisions/` | — |
| B6 | Roadmap: build order, one pull request per item | `roadmap.md` | — |

## Folder map

| Path | Holds |
| --- | --- |
| [context.md](context.md) | Product, learners, constraints, what AI the code has today, goals |
| `brainstorm/` | One file per session, `YYYY-MM-DD-topic.md`: ideas, scores, open points |
| `features/` | One spec per picked feature, `Fnn-name.md` |
| [decisions/](decisions/README.md) | Architecture decision records (ADR), one per decision, with an index |
| [open-questions.md](open-questions.md) | Questions not answered yet, and who must answer them |
| `roadmap.md` | Build order with checkboxes (created at B6) |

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
