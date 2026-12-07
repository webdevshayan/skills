# changelog-automation

**Category:** `shipping` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Merges land on main and a release is being assembled.

## Instructions
1. Generate entries from PR titles carrying conventional-commit prefixes (feat:, fix:, perf:, docs:).
2. One human-readable sentence per PR; group by Added / Changed / Fixed.
3. PRs labeled 'Changelog: skip' are excluded (internal chores, CI tweaks).
4. Link every entry to its PR number.

## Source
Authored in-repo at `shipping/changelog-automation/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
["The 'Changelog: skip' label is the only exclusion path; agents must not edit generated entries by hand."]
