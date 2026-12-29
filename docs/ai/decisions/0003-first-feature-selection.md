# 0003. First feature selection

- Status: Accepted
- Date: 2026-12-29

## Context

B2 listed 28 ideas ([feature ideas](../brainstorm/2026-12-29-feature-ideas.md)). B3 scored them on
learner value, portfolio value, effort and risk ([scoring](../brainstorm/2026-12-29-scoring.md)). The
selection must, together, cover every technique in the goals ([context](../context.md#goals)).

## Options considered

- Pick by score only: drops the techniques that bring little learner value (graph, A2A, self-hosted).
- Pick by score, then add the lowest-cost idea for each technique not yet covered.
- A smaller first scope, the rest later.

## Decision

Pick by score, then complete coverage. 16 features, grouped in five waves by dependency:

| Wave | Features |
| --- | --- |
| 1. AI core and quick wins | I07 better examples, I03 autofill a word |
| 2. RAG pipeline | I03 and I07 grounded in reference data, I04 words from a document (with I06 duplicate check), I24 guardrails |
| 3. Agents and practice | I16 Ask Sealvo tutor (with I08 explain this word), I11 write a sentence, I12 role-play chat, I27 listening drills |
| 4. Multi-agent, graph, speech | I21 package studio (with I01 package from a request), I22 word graph, I23 next words to learn, I09 memory hooks, I13 pronunciation feedback |
| 5. Open to other systems | I19 MCP server, I26 A2A agent, I25 self-hosted model |

Later, not selected now: I10, I14, I15, I17, I18, I20. Dropped: I02, I05, I28.

## Consequences

- Waves can stop after any one of them with a working product.
- I25 and I26 are kept for coverage only and come last.
- The exact build order inside and across waves is set in B6.
