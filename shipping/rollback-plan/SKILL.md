# rollback-plan

**Category:** `shipping` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Any deploy, migration, or irreversible configuration change is planned.

## Instructions
1. PR must state the rollback command or procedure before merge.
2. State the blast radius: which users, which data, which integrations.
3. Data migrations need a tested reversal path or an explicit 'forward-only' sign-off.
4. Verify the rollback path works in staging, not just on paper.

## Source
Authored in-repo at `shipping/rollback-plan/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['b-agents own weekly rollback drills; a failed drill freezes deploys until re-run green.']
