# Typescript Best Practices

## Trigger
For all TypeScript work in the fleet.

## Instructions

- strict: true, noUncheckedIndexedAccess where possible. no any — use unknown at boundaries.
- Validate external input at the edge (zod or equivalent), trust types only after validation.
- Exhaustive switches: use never-checks so adding a variant is a compile error.
- Brand IDs (type UserId = string & { __brand: 'UserId' }) to stop cross-entity mix-ups.
- Prefer inference, but annotate exported function signatures explicitly.
- Types live next to the code that owns them; shared types in one typed module, not any-files.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/cursor/plugins/pstack

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
