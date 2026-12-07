# memory-budgeting

**Category:** `deep-engineering` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Handling large payloads, streaming workloads, or memory-sensitive services.

## Instructions
1. Prefer streaming over buffering whole inputs in memory.
2. Measure peak RSS before and after memory-touching changes.
3. Set an explicit memory budget for the component and state it in the PR.
4. Watch for unbounded growth: caches without eviction, slices that only append.

## Source
Authored in-repo at `deep-engineering/memory-budgeting/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['agents-db/scripts/memory/peak-rss is the standard measuring tool; its JSON output is attached to the PR.']
