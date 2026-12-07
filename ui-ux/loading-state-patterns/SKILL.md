# loading-state-patterns

**Category:** `ui-ux` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Any asynchronous data or mutation in the UI.

## Instructions
1. Skeletons for expected loads over 300ms; spinners only for short in-place actions.
2. Optimistic UI for safe mutations with rollback on failure.
3. Error states are explicit, with a retry action; never a silent blank or console-only failure.
4. Never block the whole page on one slow panel; isolate loading regions.

## Source
Authored in-repo at `ui-ux/loading-state-patterns/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['Every async region has three designed states: loading, error, empty; missing any one is a [blocker].']
