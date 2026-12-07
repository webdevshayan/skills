# dry-enforcement

**Category:** `anti-slop` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
The same logic appears for the third time.

## Instructions
1. Extract on the third occurrence, not the first or second.
2. The extracted function gets a name that states intent, not mechanics.
3. Premature abstraction (extracting at duplication #1) is also slop; resist it.
4. Breaking DRY needs a written reason (different change rates, different owners).

## Source
Authored in-repo at `anti-slop/dry-enforcement/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['Rule of three is strict; reviewers cite the three call sites in the [blocker] comment.']
