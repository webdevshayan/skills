# Plannotator

## Trigger
Before starting multi-step implementation work from a plan.

## Instructions

- Annotate the plan with execution notes: file paths to touch, risks, verification method per step.
- Mark steps that are mechanical vs. judgment calls — judgment steps get extra scrutiny.
- Flag any step that cannot be verified automatically; propose how to verify it anyway.
- Keep the annotated plan in the PR or agents-db so reviewers can see the map.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/backnotprop/plannotator

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
