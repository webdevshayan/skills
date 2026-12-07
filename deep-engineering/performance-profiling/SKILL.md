# performance-profiling

**Category:** `deep-engineering` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Any latency, throughput, or memory complaint; any 'make it faster' request.

## Instructions
1. Profile before optimizing; no speculative rewrites.
2. Report p50/p95/p99 before and after in a small table.
3. Optimize the measured hotspot, then re-measure the same way.
4. State the workload used for measurement so results are reproducible.

## Source
Authored in-repo at `deep-engineering/performance-profiling/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['agents-db/scripts/performance/latency produces the standard before/after table; eyeballing is not measurement.']
