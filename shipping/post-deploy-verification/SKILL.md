# post-deploy-verification

**Category:** `shipping` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Immediately after any production deploy.

## Instructions
1. Smoke the top 5 user paths end to end within 10 minutes of deploy.
2. Watch error rate and latency dashboards for 30 minutes; compare to pre-deploy baseline.
3. Any regression beyond baseline triggers rollback first, debugging second.
4. Append the verification result line to metrics/daily/<date>.

## Source
Authored in-repo at `shipping/post-deploy-verification/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['f-agents run the smoke list; results land in metrics/daily as deploy_ok true/false.']
