# Poteto Mode

## Trigger
When working on critical paths: auth, money, data integrity, migrations, or anything irreversible.

## Instructions

- Write design notes before code: invariants, failure modes, what must never happen.
- Test the invariants directly — a test per invariant, not just happy paths.
- No drive-by edits in poteto-mode: out-of-scope changes get their own PR.
- Prefer boring, proven techniques over clever ones. Clever is a cost future-you pays.
- Get a second pair of eyes (R1/R2) before merging — this mode always justifies review.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/cursor/plugins/pstack

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
