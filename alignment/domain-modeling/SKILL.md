# Domain Modeling

## Trigger
Before designing schemas, APIs, or state machines.

## Instructions

- List the entities, their invariants, and their state transitions before writing any code.
- For each invariant, note where it is enforced (DB constraint, app check, both).
- Draw the relationships (1:1, 1:N, M:N) and check them against real usage examples.
- Write the model to a short doc and get confirmation before migrations are written.
- Reject models where the same fact can be stored in two places without a sync rule.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/mattpocock/skills

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
