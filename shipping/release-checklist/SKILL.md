# release-checklist

**Category:** `shipping` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Cutting a release, tagging a build, or promoting a version to production.

## Instructions
1. CI green on the exact commit being released, no skipped jobs.
2. Changelog updated with user-visible changes, not commit dumps.
3. Version bumped per semver; artifact built from the tagged commit.
4. Rollback note written: previous version, command to restore, expected downtime.
5. Tag annotated with release notes, not lightweight.

## Source
Authored in-repo at `shipping/release-checklist/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['No releases after 16:00 UTC on Fridays; Shayan wants a full business day of bake time.']
