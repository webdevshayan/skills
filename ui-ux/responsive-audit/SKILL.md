# responsive-audit

**Category:** `ui-ux` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Any UI change, before opening the PR.

## Instructions
1. Verify at 375px, 768px, and 1440px widths.
2. No horizontal page scroll at 375px; content reflows or scrolls inside its own container.
3. Tables and wide content sit in overflow-x containers, not raw on the page.
4. Attach screenshots from all three widths to the PR.

## Source
Authored in-repo at `ui-ux/responsive-audit/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['The 375px no-scroll rule is a hard gate; screenshots are required PR attachments for UI PRs.']
