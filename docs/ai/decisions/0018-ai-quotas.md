# 0018. Per-user AI quotas by daily call counts

- Status: Accepted
- Date: 2026-12-29
- Wave: 1 (D9)

## Context

Model cost is not a constraint, but abuse is: anyone can sign up. The wave 1 synchronous calls are
autofill (I03) and "Générer / Régénérer" (I07). Suggestion jobs are already bounded by the 500-word
limit of imports and bulk adds.

## Options considered

- Daily call counts per feature.
- A daily token budget per user.

## Decision

Daily call counts per user and per feature, kept in Redis like the existing throttler: autofill 200
per day, "Générer / Régénérer" 100 per day. Beyond them the API answers 429 with a French message
that says when the quota resets. Tokens are tracked in tracing, not used to block.

## Consequences

- Limits are easy to explain to a learner and to test.
- If Redis is down, the quota falls back like the throttler does (in-memory per instance).
- Limits are revisited from real usage numbers.
