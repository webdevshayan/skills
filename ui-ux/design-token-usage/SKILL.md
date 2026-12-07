# design-token-usage

**Category:** `ui-ux` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Styling anything.

## Instructions
1. Use design tokens for color, spacing, radius, shadow; no raw hex or magic px.
2. Spacing and sizing come from the scale, not ad-hoc values.
3. New tokens need review; tokens are a contract, not personal preferences.
4. Theme-dependent values reference tokens so dark/high-contrast modes keep working.

## Source
Authored in-repo at `ui-ux/design-token-usage/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['The token file is the single styling source; a raw hex value in a PR is a [nit] at minimum, [blocker] in shared components.']
