# semver-discipline

**Category:** `shipping` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Any version bump or public interface change.

## Instructions
1. Breaking change to a public API -> major; new backwards-compatible feature -> minor; fix -> patch.
2. Decide breaking-ness by diffing the public surface, not by intention.
3. Deprecations announce in minor releases; removals only in majors.
4. Document every breaking change with a migration snippet.

## Source
Authored in-repo at `shipping/semver-discipline/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['Pre-1.0 projects treat breaking changes as minor bumps, recorded in the changelog.']
