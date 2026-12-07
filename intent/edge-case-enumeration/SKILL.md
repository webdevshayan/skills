# edge-case-enumeration

**Category:** `intent` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Designing or reviewing a feature that accepts input or changes state.

## Instructions
1. Enumerate: empty, single item, maximum size, malformed, concurrent access, boundary values, repeated calls.
2. Write a test or explicit acceptance note for each case.
3. Decide and document behavior for each case; undefined behavior is a defect.
4. Reviewers ask for this list if the PR lacks it.

## Source
Authored in-repo at `intent/edge-case-enumeration/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
["r-agents demand the enumeration in the PR body; 'handles edge cases' without the list is not an answer."]
