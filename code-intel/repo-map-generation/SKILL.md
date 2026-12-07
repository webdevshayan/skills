# repo-map-generation

**Category:** `code-intel` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Entering an unfamiliar repository for the first time.

## Instructions
1. Generate a map: directory tree, entry points, build/test commands, config locations.
2. Identify the test layout and how to run a single test.
3. Note anything unusual (generated code, vendored dirs, build workarounds).
4. Save the map to handoffs/ so the next agent starts warm.

## Source
Authored in-repo at `code-intel/repo-map-generation/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['Handoff maps follow the handoffs/<date>-<agent>.md naming; a map is the default handoff artifact for new repos.']
