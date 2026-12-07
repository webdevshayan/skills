# dependency-graph

**Category:** `code-intel` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Onboarding, refactor planning, or dependency upgrades.

## Instructions
1. Chart internal module dependencies before planning a refactor.
2. Cycles between modules are blockers: break them before building on top.
3. Track external dependency versions and their upgrade drift.
4. Regenerate the graph after any structural change.

## Source
Authored in-repo at `code-intel/dependency-graph/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['b-agents regenerate the internal graph weekly; the report lands in the weekly retro.']
