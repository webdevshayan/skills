# requirement-traceability

**Category:** `alignment` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Before opening a PR that claims to fulfill a requirement set.

## Instructions
1. Build a traceability table: each requirement -> commit/file/test that satisfies it.
2. Any requirement with no mapping is either fixed now or explicitly flagged as not-done.
3. Any code change with no requirement is flagged as scope creep for review.
4. Include the table in the PR body.

## Source
Authored in-repo at `alignment/requirement-traceability/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['Traceability tables are mandatory in PR bodies for f1/f2/b1/b2; r-agents check them first.']
