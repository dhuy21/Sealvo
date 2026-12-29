# 0016. Tracing with Langfuse Cloud, EU region

- Status: Accepted
- Date: 2026-12-29
- Wave: 1 (D7)

## Context

Today an AI failure is a log line; nothing records tokens, cost, latency or which prompt produced an
output. The goals ask for measurable results. On 2026-12-29, Langfuse's integration for AI SDK 7
(`@langfuse/vercel-ai-sdk`, stable since 5.9.0, Node 22 or later) exports the SDK's telemetry, and the
default Langfuse Cloud endpoint is the EU region (`cloud.langfuse.com`).

## Options considered

- Langfuse Cloud, EU region.
- Records written to a MySQL table by Sealvo, read with SQL.
- Both.
- Self-hosted Langfuse (needs Postgres, ClickHouse, Redis and object storage).

## Decision

Langfuse Cloud in the EU region, fed by the AI SDK's telemetry from the API and the worker. Each call
records: feature, model, prompt id and version, tokens, cost, latency, the domain checks' results and
whether the output was kept, retried or dropped. User identifiers are pseudonymous ids, not emails.

## Consequences

- Word content sent to the model also reaches Langfuse: `/terms` names Langfuse as a processor, and
  Langfuse's data-residency terms are checked before production.
- Eval runs (D8) push their results to the same project.
- Langfuse is not on the request path: if it is down, AI calls still work.
