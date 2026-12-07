# goal-success-metrics

**Category:** `intent` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Kicking off any feature, fix, or automation task.

## Instructions
1. Define success as a number before building: latency bound, error rate, completion rate, time saved.
2. Reject adjectives as success criteria; convert 'fast' to p95 < N ms.
3. Wire the metric into metrics/daily so the result is trackable.
4. Report the measured number at task completion, not a feeling.

## Source
Authored in-repo at `intent/goal-success-metrics/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['Every goal metric becomes a metrics/daily line; if it cannot be measured, it cannot be a goal.']
