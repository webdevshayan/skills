# ambiguity-taxonomy

**Category:** `intent` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Requirement language contains unfalsifiable adjectives: fast, robust, scalable, nice, clean.

## Instructions
1. Convert each adjective to a measurable threshold or a test.
2. 'Robust' = passes all six tough-moments scenarios (agents-db/scripts/resilience).
3. 'Fast' = named percentile under a named workload.
4. If no threshold exists, the requirement is not yet a requirement; say so.

## Source
Authored in-repo at `intent/ambiguity-taxonomy/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
["'Robust' specifically means tough-moments green; that mapping is fleet-wide vocabulary."]
