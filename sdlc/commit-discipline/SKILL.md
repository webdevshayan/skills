# commit-discipline

**Category:** `sdlc` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Making any commit.

## Instructions
1. Imperative subject line, 50 chars or fewer: 'fix cart total rounding'.
2. Body explains why the change exists, not what the diff shows.
3. One logical change per commit; unrelated fixes get separate commits.
4. No merge commits from agents: rebase onto main before opening the PR.

## Source
Authored in-repo at `sdlc/commit-discipline/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['Agent history stays linear; rebase-only policy keeps revert-and-fix-forward clean.']
