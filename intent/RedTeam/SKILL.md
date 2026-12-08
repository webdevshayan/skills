# Redteam

## Trigger
When Shayan asks for adversarial testing of our own systems.

## Instructions

- Think like an attacker: abuse flows, not just break them — replay, race, overflow, confusion of duties.
- Test auth bypass, IDOR, parameter tampering, and state machine jumps on every endpoint.
- Chain small issues into bigger ones; a lone low finding may be critical in a chain.
- Write reproducible findings: exact request, exact response, exact impact.
- Own systems only, in agreed environments. Report everything immediately — never sit on a critical.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/danielmiessler/LifeOS

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
