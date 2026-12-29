# 0008. The explanation language is a user setting

- Status: Accepted
- Date: 2026-12-29

## Context

The AI writes meanings (I03), translations of examples (I07) and explanations (I11, I16 and others).
Learners are in France and the UI is French, but some may prefer another language for explanations.

## Options considered

- Always French.
- A user setting, French by default.
- The language being learned (monolingual learning).

## Decision

Each user has an explanation language, French by default. The AI writes meanings, translations and
explanations in that language. A meaning the user typed stays as typed, in whatever language.

## Consequences

- A new account setting, editable from the dashboard profile.
- I07's "French translation" becomes a translation into the explanation language.
- Prompts and evals take the explanation language as an input.
- Which languages the setting offers is decided in the detailed spec of I03.
