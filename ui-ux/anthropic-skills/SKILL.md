# Anthropic Skills

## Trigger
When a task matches a skill domain published in Anthropic's official skills catalog.

## Instructions

- Consult the catalog first — do not reinvent a skill that exists there.
- Adapt the pattern to fleet rules (PR discipline, evidence gates) rather than copying wholesale.
- Note in the PR which Anthropic skill informed the approach.
- If adopted permanently, vendor the relevant SKILL.md into this repo with attribution.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/anthropics/skills

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
