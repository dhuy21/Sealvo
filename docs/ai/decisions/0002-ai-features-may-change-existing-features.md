# 0002. AI features may change existing features

- Status: Accepted
- Date: 2026-12-29

## Context

The non-AI part of Sealvo is considered done. Some AI ideas need to change it: plausible distractors
change Vocab Quiz (I10), server-side pronunciation scoring changes Test Pronun (I13), and a learning
coach needs per-word results that Sealvo does not store today (I15).

## Options considered

- AI only adds: no change to games, spaced repetition or learning data. Safe, but drops I10, I13, I15.
- AI may change existing features when a feature needs it.
- Decide case by case in B3.

## Decision

An AI feature may change an existing feature (a game, the learning data, a flow) when that AI feature
needs it. The change is part of the feature's spec and is reviewed with it.

## Consequences

- Ideas that touch games or learning data stay in the selection.
- Each such spec must state what changes for existing behaviour and how
  [BUSINESS_RULES.md](../../../BUSINESS_RULES.md) is updated.
