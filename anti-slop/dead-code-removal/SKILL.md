# dead-code-removal

**Category:** `anti-slop` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Touching a legacy file or noticing unreachable code.

## Instructions
1. Delete unreachable code outright; never comment it out; git remembers.
2. Remove unused parameters, flags, and exports in the same PR that orphans them.
3. Feature-flag remnants get deleted when the flag is fully on.
4. Suspected-dead but risky removals get a deprecation note first, deletion next release.

## Source
Authored in-repo at `anti-slop/dead-code-removal/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
["Dead code found in review is a [blocker]; 'we might need it later' is what git history is for."]
