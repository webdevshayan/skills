# Impeccable

## Trigger
For all production code, before any PR.

## Instructions

- No speculative abstraction: extract only on the second real use.
- Small functions with honest names; the name is the documentation.
- Comments explain why, never what. Delete commented-out code.
- No magic numbers or strings — name them or make them config.
- Every function has one obvious job; if you need 'and' to describe it, split it.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/pbakaus/impeccable

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
