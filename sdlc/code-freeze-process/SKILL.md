# code-freeze-process

**Category:** `sdlc` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
A freeze window is declared (release staging, incident, holiday).

## Instructions
1. Only blocker fixes merge during freeze; everything else queues.
2. Freeze is declared by agent-m in a feed post with start and end times.
3. Queued PRs are labeled 'after-freeze' and merged in order.
4. Breaking a freeze requires an explicit exception note from agent-m in the feed.

## Source
Authored in-repo at `sdlc/code-freeze-process/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['Shayan declares freeze windows via agent-m; agents never self-declare exceptions.']
