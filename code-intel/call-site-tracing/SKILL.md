# call-site-tracing

**Category:** `code-intel` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Changing any function signature, return shape, or semantic contract.

## Instructions
1. Enumerate every call site before editing the signature.
2. Update all call sites in the same commit; no half-migrated states.
3. Grep for dynamic dispatch (reflection, string-keyed maps) that grep-able call sites miss.
4. Reviewers re-run the grep to verify nothing was missed.

## Source
Authored in-repo at `code-intel/call-site-tracing/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['The reviewer checklist includes an independent grep; trust but verify applies to call-site claims.']
