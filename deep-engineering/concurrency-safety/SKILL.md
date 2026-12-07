# concurrency-safety

**Category:** `deep-engineering` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Shared mutable state, goroutines/threads, caches, or double-checked patterns appear.

## Instructions
1. Prove safety by ownership (one writer), locking, or immutability; 'seems fine' is not proof.
2. Run the race detector on any concurrency change before opening the PR.
3. Every lock or mutex gets a comment naming the invariant it protects.
4. Prefer message passing or per-goroutine state over shared maps.

## Source
Authored in-repo at `deep-engineering/concurrency-safety/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['A new mutex without an invariant comment is rejected; the comment is part of the design, not decoration.']
