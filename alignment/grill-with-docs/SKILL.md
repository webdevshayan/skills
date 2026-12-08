# Grill With Docs

## Trigger
Same as grill-me, but reference documentation, ADRs or specs exist for the feature.

## Instructions

- Read the relevant docs first and cite section names when asking questions.
- Flag contradictions between docs and the current request explicitly.
- Mark every decision as: from-doc, from-asker, or assumption. Assumptions need confirmation.
- If docs are stale (code disagrees with docs), say so and ask which is the source of truth.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/mattpocock/skills

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
