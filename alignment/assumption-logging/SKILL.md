# assumption-logging

**Category:** `alignment` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Any input the work depends on cannot be verified (missing data, unclear owner, unknown environment).

## Instructions
1. Mark the assumption inline with a short comment or note.
2. Record it in agents-db/claims/<date>-<agent>.md with: claim, basis, impact if wrong.
3. Choose the safest reasonable default and continue.
4. Review the claims log at task end and resolve or carry forward each entry.

## Source
Authored in-repo at `alignment/assumption-logging/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['Claims file naming is fixed: claims/<date>-<agent>.md; one file per agent per day.']
