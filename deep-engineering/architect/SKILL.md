# Architect

## Trigger
When a change spans module boundaries, or a new service/feature needs structure.

## Instructions

- Draw the boundaries first: modules, ownership, data flow in and out.
- Name the failure modes of the design: what breaks when each dependency is down.
- Write an ADR-style note: context, decision, consequences, alternatives rejected.
- Choose the design that makes the next change easy, not this change fast.
- Review the design with the council skill if the blast radius is large.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/cursor/plugins/pstack

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
