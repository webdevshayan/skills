# root-cause-analysis

**Category:** `deep-engineering` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Fixing any bug, especially under time pressure.

## Instructions
1. Reproduce the failure deterministically before changing code.
2. Trace to the why (the broken invariant), not just the where (the crashing line).
3. Add a regression test at the cause, not at the symptom.
4. Write the causal chain (5-Whys summary) into the PR body.

## Source
Authored in-repo at `deep-engineering/root-cause-analysis/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
["The 5-Whys chain is required in the PR body; 'fixed by adding a null check' without the chain is a [blocker]."]
