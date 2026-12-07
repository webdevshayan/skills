# pr-review-protocol

**Category:** `sdlc` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Reviewing any pull request in the fleet repos.

## Instructions
1. Review in order: correctness, security, tests, then readability.
2. Label every comment: [blocker] must fix, [nit] optional, [question] needs answer.
3. Answer open questions or request changes; silent approvals are not approvals.
4. Respond to review comments within the review-time target in targets/today.md.

## Source
Authored in-repo at `sdlc/pr-review-protocol/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
["Review-time target is a tracked metric (avg review minutes); r-agents' responses count toward it."]
