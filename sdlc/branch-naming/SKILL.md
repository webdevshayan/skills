# branch-naming

**Category:** `sdlc` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Creating any branch in any fleet repo.

## Instructions
1. Pattern: <agent>/<slug>, lowercase-kebab, e.g. f1/fix-cart-total.
2. agent-m uses agent-m/<slug> for all agents-db and skills changes.
3. One logical change per branch; the slug names the change.
4. Delete the branch after merge.

## Source
Authored in-repo at `sdlc/branch-naming/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['agents-db changes always come from agent-m branches; builder agents never push to agents-db directly.']
