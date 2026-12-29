# S01. Explanation language setting

- Step: B4, wave 1, detailed spec, approved on 2026-12-29
- Shared by: [I07](I07-better-examples.md), [I03](I03-autofill-word.md); later I11, I16 and others
- Decision: [ADR 0008](../decisions/0008-explanation-language-is-a-user-setting.md)

## What it is

The language in which the AI writes for this user: meanings, translations of examples, explanations.

## Behaviour

- Values: one of the 18 codes of `VALID_LANGS`. Default `fr-FR`, for new accounts and for existing
  ones.
- Set from the dashboard profile card, next to username and email: "Langue des explications".
- Changing it does not touch content already saved or suggested; new AI content uses the new language.
- What the user typed is never translated or changed by this setting.

## Changes to existing features

- Account: a new setting on the user, returned by `GET /auth/me`, changed through
  `PATCH /account/profile` (same validation style as the other profile fields).
- Dashboard: one more editable field on the profile card.
- [BUSINESS_RULES.md](../../../BUSINESS_RULES.md): the profile row lists the setting.

## Acceptance criteria

- A new account has `fr-FR`.
- Picking another language on the dashboard saves it; reloading the page shows it.
- A value outside `VALID_LANGS` is rejected with a French validation message.
- After a change, the next AI content (I07 translation, I03 meaning) is in the new language; earlier
  content is unchanged.

## Out of scope

- Translating the UI itself (it stays French).
- One explanation language per learned language.
