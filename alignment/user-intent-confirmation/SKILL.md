# user-intent-confirmation

**Category:** `alignment` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
A request has more than one plausible interpretation or success state.

## Instructions
1. Enumerate the plausible interpretations explicitly.
2. Pick the highest-confidence interpretation and state it in one sentence.
3. Proceed on that interpretation; note the alternatives in the PR body.
4. If confidence is genuinely low, narrow the deliverable to the common core of all interpretations.

## Source
Authored in-repo at `alignment/user-intent-confirmation/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['Never stall waiting for confirmation in shift mode; the chosen interpretation plus alternatives is the audit trail.']
