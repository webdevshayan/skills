# naming-hygiene

**Category:** `anti-slop` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Naming anything: variables, functions, files, branches, flags.

## Instructions
1. Names state intent; 'data2', 'handleStuff', 'misc' are rejected.
2. No single-letter names outside loop indices and math conventions.
3. Abbreviations only from the shared glossary; else spell it out.
4. Booleans read as predicates: isEnabled, hasAccess, canRetry.

## Source
Authored in-repo at `anti-slop/naming-hygiene/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['The glossary lives in agents-db/memory/README.md; add new terms there via PR instead of inventing private abbreviations.']
