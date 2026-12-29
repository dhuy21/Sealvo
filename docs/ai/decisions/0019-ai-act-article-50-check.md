# 0019. EU AI Act Article 50: what was checked for wave 1

- Status: Accepted
- Date: 2026-12-29
- Wave: 1 (D10); follows up [ADR 0005](0005-ai-transparency.md)

## Context

ADR 0005 made AI transparency a requirement and asked for a check of the official text in B5. This is
a product check, not legal advice.

## What was found (2026-12-29)

- The Commission's FAQ and guidelines on Article 50 say it applies from 2 August 2026; the guidelines
  were published in July 2026
  ([FAQ](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act),
  [guidelines](https://digital-strategy.ec.europa.eu/policies/guidelines-transparency-ai-generated-content)).
- Providers of AI systems that interact with people must tell them they are dealing with an AI.
  Providers of systems that generate text, images, audio or video must mark the outputs in a
  machine-readable way.
- Law-firm commentary says invisible machine-readable marks alone do not count as telling the user
  ([DLA Piper, August 2026](https://www.dlapiper.com/en-nl/insights/publications/2026/08/the-eus-new-guidelines-on-ai-transparency)).
- Sources disagree on paragraph numbering; the Regulation's text itself was not read.

## Decision

For wave 1, the visible "IA" labels and the stored field origins (ADR 0009, ADR 0014) are the
transparency measures; the API also returns each field's origin, so the marking is machine-readable.
Before wave 3 (chat) and before any generated image or audio (waves 3 and 4), the Regulation's text
and the Commission's guidelines are read in full and this ADR is superseded if needed.

## Consequences

- Wave 1 ships with labels and origins as specified.
- Waves 3 and 4 have a legal check as their first planning task.
