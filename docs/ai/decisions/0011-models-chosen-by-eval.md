# 0011. Models are chosen per task by eval

- Status: Accepted
- Date: 2026-12-29
- Wave: 1 (D2)

## Context

The code uses `gemini-2.5-flash` and `gemini-2.5-flash-lite`, two generations old. On 2026-12-29 the
official model page gave conflicting answers on the newest Flash model (3.7 or 3.8) and listed 3.x
Flash-Lite models. The wave 1 specs set targets: 98 % of outputs pass the checks, 90 % pass the judge,
95 % correct word types, 95 % of autofills under 6 seconds.

## Options considered

- Pick the newest Flash model for every task now.
- Compare a few candidates per task on the golden sets and pick by result.

## Decision

- Each task (example suggestion, autofill, judge) names its model in configuration.
- Before a task ships, candidates run on the golden sets: the newest Flash, the newest Flash-Lite,
  and the current `gemini-2.5-flash` as a baseline. The smallest model that meets the targets wins.
  Model IDs are read from the official model page when the comparison runs.
- The judge is the strongest Gemini model available. Since generator and judge share a provider, the
  judge is checked against a sample labelled by the owner, by its true-positive and true-negative
  rates, before its scores are trusted.

## Consequences

- The eval harness (D8) exists before the first model is chosen.
- A model change is a config change plus an eval run, recorded in tracing.
