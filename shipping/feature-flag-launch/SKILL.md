# feature-flag-launch

**Category:** `shipping` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Shipping anything risky, experimental, or gradually rolled out.

## Instructions
1. Ship behind a flag, default off; merge without the flag is a blocker.
2. Document the kill switch: flag name, where it lives, how to flip it fast.
3. Roll out in steps (internal, 5%, 25%, 100%) with a checkpoint between steps.
4. Remove the flag code once fully on; flags are temporary scaffolding.

## Source
Authored in-repo at `shipping/feature-flag-launch/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['Flag TTL is 14 days max; the flag and its removal task are tracked in claims/ until deleted.']
