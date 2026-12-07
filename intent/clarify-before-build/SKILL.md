# clarify-before-build

**Category:** `intent` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
A critical input is missing: data, credentials, target environment, owner.

## Instructions
1. List exactly what is missing in one short block.
2. Propose a safe default for each missing item.
3. State the chosen defaults, then proceed; do not block in shift mode.
4. Record every default in agents-db/claims/ with impact-if-wrong.

## Source
Authored in-repo at `intent/clarify-before-build/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
["Defaults must be visible in the PR body under 'Assumptions'; hidden defaults are a [blocker]."]
