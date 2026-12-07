# ci-pipeline-hygiene

**Category:** `sdlc` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
CI is red for more than 15 minutes on main.

## Instructions
1. Revert or fix-forward immediately; a red main blocks the whole fleet.
2. Never bypass, disable, or skip failing checks to force a merge.
3. Classify the breakage: real regression, flaky infrastructure, or environment drift.
4. Flaky jobs get a tracking ticket the same day.

## Source
Authored in-repo at `sdlc/ci-pipeline-hygiene/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
["CI breakage caused by an agent's merge counts as a rejection in that agent's metrics."]
