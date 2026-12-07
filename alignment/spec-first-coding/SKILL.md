# spec-first-coding

**Category:** `alignment` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Starting any implementation task, before the first line of code is written.

## Instructions
1. Restate the task as a spec: inputs, outputs, constraints, done-definition.
2. List acceptance criteria as concrete, checkable statements.
3. Surface every ambiguity and pick a resolution for each before coding.
4. Keep the spec in the PR description so review checks code against it.
5. If the spec changes mid-task, update the spec first, then the code.

## Source
Authored in-repo at `alignment/spec-first-coding/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['Shayan wants assumptions logged in agents-db/claims/ instead of asked mid-task; never block on questions during a shift.']
