# 0001. Planning process and documentation

- Status: Accepted
- Date: 2026-12-29

## Context

A first AI plan (November 2026) started from technologies (RAG, agents, generative AI, an MCP server)
and looked for features to give them. The owner restarted the planning from scratch so that features
come first, and asked for a written record that keeps the work from drifting across sessions.

## Options considered

- Plan in conversation only: fast, but decisions are lost between sessions.
- Documents outside the repository (online docs): editable anywhere, but separate from the code.
- Documents in the repository: versioned with the code, reviewed as diffs.

## Decision

- Planning follows the steps B0 to B6 of the [README](../README.md): context and goals, brainstorm,
  selection, specs, technical decisions, roadmap. Each step is approved before the next one starts.
- Everything is recorded in `docs/ai/`, committed, written in English. Discussions stay in Vietnamese.
- Each decision is an ADR in this folder.
- A local, uncommitted `CLAUDE.md` at the repository root tells Claude Code to read `docs/ai/` before
  any AI-related work and to follow the working rules.
- The decisions of the November 2026 plan are void. Its research report stays local as background
  material only. The product context gathered then (learners in France, no users yet, one developer,
  cost not a constraint, only the AI area changes) is kept.

## Consequences

- Every session starts from the same written state; a forgotten detail is a missing line here, fixed
  by writing it down.
- Writing ADRs and specs slows the start a little; it replaces re-discussing settled points.
