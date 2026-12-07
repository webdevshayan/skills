# no-placeholder-code

**Category:** `anti-slop` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Writing or reviewing any production code path.

## Instructions
1. No TODO-stub bodies, no fake data in production paths, no empty implementations.
2. No placeholder text in UI that ships ('lorem', 'example.com', 'TBD').
3. A stub that ships behind a feature flag must say so at the call site.
4. Run the placeholder grep gate before opening the PR.

## Source
Authored in-repo at `anti-slop/no-placeholder-code/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
["check-go flags placeholder patterns; Shayan's bar: every path either works or loudly fails, never pretends."]
