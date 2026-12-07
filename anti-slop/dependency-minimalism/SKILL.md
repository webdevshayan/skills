# dependency-minimalism

**Category:** `anti-slop` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Adding any third-party library or dependency.

## Instructions
1. Standard library first; add a dependency only when stdlib truly cannot.
2. Justify each new dependency: size, license, maintenance activity, exit cost.
3. No copy-pasted vendored snippets masquerading as dependencies.
4. Pin versions; floating ranges are not reproducible builds.

## Source
Authored in-repo at `anti-slop/dependency-minimalism/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['New dependencies need the justification table in the PR body; reviewers veto on exit-cost alone.']
