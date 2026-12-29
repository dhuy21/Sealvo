# Open questions

A question leaves this list when it is answered; the answer goes into the document it affects (and an
ADR when it is a decision).

| # | Question | Step | Who answers |
| --- | --- | --- | --- |
| Q7 | All 18 languages are in scope. Which languages do the eval golden sets cover first? | B4 | owner |
| Q5 | The EU AI Act transparency duties (Art. 50: tell users they talk to an AI, mark generated content) likely apply to chat and generated content. Treat them as a requirement? To verify against the official text in B5. | B4 | owner, then check |

Answered:

- Q1–Q3 (why AI, success, what the AI never does): see [context.md](context.md#goals), 2026-12-29.
- Q4 (may AI features change games or learning data): yes, when the feature needs it, see
  [ADR 0002](decisions/0002-ai-features-may-change-existing-features.md), 2026-12-29.
- Q6 ("Gan AI"): generative AI in general, not GANs, 2026-12-29. The full list of techniques to cover
  is in [context.md](context.md#goals).
