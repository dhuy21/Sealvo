# 0013. Prompts are versioned files in the repository

- Status: Accepted
- Date: 2026-12-29
- Wave: 1 (D4)

## Context

Today two prompts are template strings inside `gemini.service.ts`, with no version. Evals and tracing
must say which prompt produced which output.

## Options considered

- Prompt files in the repository, each with an id and a version.
- A prompt registry in an observability tool, editable without a deploy.

## Decision

Each prompt lives in a TypeScript file inside `AiModule` with an id and a version number. A wording
change that can alter outputs bumps the version. Every model call and every eval result records the
prompt id and version.

## Consequences

- Prompt changes go through review like code, and eval runs compare versions.
- A registry can come later if prompts need editing without a deploy.
