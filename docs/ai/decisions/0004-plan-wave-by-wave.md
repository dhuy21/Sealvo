# 0004. Plan wave by wave

- Status: Accepted
- Date: 2026-12-29
- Refines: [0001](0001-planning-process.md)

## Context

[ADR 0003](0003-first-feature-selection.md) selected 16 features in five waves. Detailed specs written
now for waves 4 and 5 would likely be rewritten after building waves 1 to 3.

## Options considered

- Detailed specs for all 16 features before anything is built.
- Only wave 1, nothing written for the others.
- A one-page summary for every feature now, detailed specs wave by wave.

## Decision

- B4 starts with a one-page summary of every selected feature
  ([features/one-pagers.md](../features/one-pagers.md)), so the whole picture is fixed.
- Detailed specs, technical decisions (B5) and the roadmap (B6) are then done for one wave at a time,
  starting with wave 1. The next wave is planned once the previous one is built.

## Consequences

- Building can start after wave 1 is planned, without waiting for 16 specs.
- A one-pager can change when its wave is planned in detail; the change is recorded there.
