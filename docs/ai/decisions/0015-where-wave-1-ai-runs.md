# 0015. Where wave 1 AI runs

- Status: Accepted
- Date: 2026-12-29
- Wave: 1 (D6)

## Context

[I03](../features/I03-autofill-word.md) fills one card and must answer within 6 seconds for 95 % of
requests. [I07](../features/I07-better-examples.md) must never block or slow saving, including an
import of 500 words. Today the import job calls Gemini before it saves the words. Sealvo already has a
durable pipeline: MySQL outbox, RabbitMQ with retry and failed queues, a worker, job progress in Redis,
SSE, and the activity journal.

## Options considered

- Autofill as a synchronous API call, or as a queued job followed over SSE.
- Example suggestions as a queued job written to the outbox with the words, as in-process work after
  the response, or as a periodic sweep.

## Decision

- **Synchronous in the API:** I03 autofill, and the words page actions "Générer un exemple" and
  "Régénérer" for one word.
- **Worker job:** I07 suggestions after a save. Saving words (add, bulk add, import, inline edit with
  a changed example) writes a suggestion job to the outbox in the same transaction; the worker
  creates the suggestions, with progress in the activity journal. The import job no longer calls the
  AI before saving.

## Consequences

- Imports finish faster and an AI failure no longer fails an import.
- A new queue with the existing retry and failed-queue pattern.
- Words are usable at once; suggestions arrive within the job's time.
- The synchronous endpoints get the per-user AI quota (D9) and a timeout.
