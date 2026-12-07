# code-ownership-map

**Category:** `code-intel` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Routing work, requesting review, or deciding who fixes a module.

## Instructions
1. Map modules to owning agents; every module has exactly one owner.
2. Route changes to owners; owners review, others comment.
3. Update the map when responsibilities move.
4. Unowned modules get an owner assigned or get flagged to agent-m.

## Source
Authored in-repo at `code-intel/code-ownership-map/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['The ownership table lives in agents-db/state/current.md; agent-m keeps it current via PR.']
