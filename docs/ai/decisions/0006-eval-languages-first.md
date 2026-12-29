# 0006. Languages the evals cover first

- Status: Accepted
- Date: 2026-12-29

## Context

All 18 languages of `VALID_LANGS` are in scope. Building golden sets for all of them at once is costly;
models fail most often on scripts other than Latin.

## Options considered

- The languages most learned in France: en-GB, es-ES, de-DE, it-IT.
- A mix of scripts: en-GB, es-ES, de-DE, ja-JP, zh-CN, ru-RU.
- All 18 at once.

## Decision

Golden sets cover en-GB, es-ES, de-DE, ja-JP, zh-CN and ru-RU first: Latin script, Chinese characters
and kana, Cyrillic.

## Consequences

- Quality numbers are known for six languages first; the other twelve are added later, starting with
  the scripts not yet covered (Korean, Devanagari for hi-IN).
