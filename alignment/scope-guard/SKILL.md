# scope-guard

**Category:** `alignment` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
A task starts expanding beyond the original ask (extra features, refactors, 'while we're here').

## Instructions
1. Park every out-of-scope idea in a 'Parked' section of the PR instead of implementing it.
2. Finish the contracted scope completely before touching parked items.
3. Escalate parked items that look urgent to agent-m via a handoff note.
4. Re-read the original request before declaring the task done.

## Source
Authored in-repo at `alignment/scope-guard/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['Parked items are copied to agents-db/handoffs/ so they enter the backlog instead of evaporating.']
