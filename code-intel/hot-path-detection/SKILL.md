# hot-path-detection

**Category:** `code-intel` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Any optimization effort, before choosing what to optimize.

## Instructions
1. Measure first; identify the top time consumers under realistic load.
2. Confirm the hot path with data, not intuition; re-check after changes.
3. Document confirmed hot paths next to their latency measurements.
4. Optimizing cold paths is rejected in review as unmeasured work.

## Source
Authored in-repo at `code-intel/hot-path-detection/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['Hot paths are documented beside latency-script output; an optimization PR without a measured target is rejected.']
