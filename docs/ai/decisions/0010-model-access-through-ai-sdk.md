# 0010. Model access through the Vercel AI SDK, behind a feature-level facade

- Status: Accepted
- Date: 2026-12-29
- Wave: 1 (D1)

## Context

Wave 1 (I07, I03) calls one provider, Gemini; the owner chose one provider first, with room to add
others later. Today `apps/api/src/gemini/gemini.service.ts` calls `@google/genai` 2.30.0 directly
(3.12.0 is out). Wave 3 will need streaming chat, tool calls and tool approval.

## Options considered

- The native SDK `@google/genai` (upgraded to 3.x) behind a facade: fewest dependencies, every Gemini
  feature on day one; streaming chat and multi-provider support would be built later.
- The Vercel AI SDK (`ai` 7.1.x, `@ai-sdk/google` 4.0.x) behind a facade: one API for structured
  output, streaming, tool calls and embeddings across providers, React hooks for chat; one more
  dependency, with a breaking major roughly every six to seven months.
- A gateway: solves routing and keys for many teams or services, not a need here.

## Decision

The Vercel AI SDK with the Google provider, behind a NestJS `AiModule` whose service is shaped by
features (for example "suggest an example", "autofill a word"), not by providers. Code outside the
module never imports the SDK.

## Consequences

- `@google/genai` is removed once the example generation moves to the module.
- AI SDK 7 is ESM-only and needs Node 22 or later: `apps/api` is already `"type": "module"` on Node 22.
- A first spike checks the SDK inside the real NestJS build and Vitest (with the SDK's mock models)
  before the first feature PR.
- Major upgrades of the SDK are planned work; they touch only the module. (Checked on 2026-12-29:
  since 7.1, Vercel announces monthly minor releases and one major release per year.)
- A second provider later is a config and adapter change inside the module.
