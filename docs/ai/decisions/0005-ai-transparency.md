# 0005. AI transparency is a requirement

- Status: Accepted
- Date: 2026-12-29

## Context

Learners are in the EU. Article 50 of the EU AI Act appears to require telling people when they
interact with an AI system and marking AI-generated content. This understanding comes from secondary
sources and still needs checking against the official text.

## Options considered

- Treat transparency as a requirement of every feature now.
- Do only what the law strictly requires, once the text is checked.

## Decision

Every feature labels what the AI produced (examples, meanings, packages, pictures, audio, answers),
and every chat states that the learner is talking to an AI. The official text is checked in B5; if it
asks for more, the specs are updated.

## Consequences

- Every spec has a transparency line.
- Stored AI content keeps a marker that it was generated, even after the user accepts it.
