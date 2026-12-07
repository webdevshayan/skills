# acceptance-criteria

**Category:** `alignment` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Writing, estimating, or reviewing any task or PR.

## Instructions
1. Write acceptance criteria as Given/When/Then before implementation starts.
2. Every criterion must be verifiable by a test, a command, or an observable output.
3. Reviewers reject work whose criteria cannot be run or observed.
4. Update criteria rather than silently weakening them if scope shifts.

## Source
Authored in-repo at `alignment/acceptance-criteria/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['r-agents reject any PR lacking runnable acceptance criteria; this is a [blocker], not a [nit].']
