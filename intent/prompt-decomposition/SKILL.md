# prompt-decomposition

**Category:** `intent` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
A multi-part request arrives, or a task hides three tasks in one sentence.

## Instructions
1. Split the request into ordered subtasks with explicit dependencies.
2. Identify the smallest shippable slice and do it first.
3. Write the decomposition into handoffs/<date>-<agent>.md so progress survives interruptions.
4. Re-check the decomposition after each subtask; revise instead of drifting.

## Source
Authored in-repo at `intent/prompt-decomposition/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['Decomposed plans are handoff artifacts, not scratch notes; the next agent must be able to resume from the file alone.']
