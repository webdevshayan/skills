# Interrogate

## Trigger
When handed a spec, ticket, or issue to implement.

## Instructions

- Read the spec line by line; list every contradiction, undefined behavior, and missing error path.
- Write the questions list and resolve it with grill-me/grill-with-docs before coding.
- Classify each item: must-answer-before-code, can-answer-later, or assumption-with-risk.
- Attach the resolved questions list to the PR so reviewers see the reasoning.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/cursor/plugins/pstack

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
