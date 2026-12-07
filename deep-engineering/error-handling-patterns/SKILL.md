# error-handling-patterns

**Category:** `deep-engineering` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Writing any failure path: checks, catches, error returns.

## Instructions
1. Wrap errors with context as they cross boundaries; bare re-raises lose the trail.
2. Never swallow: no empty catch, no `_ = err`, no logging-without-handling.
3. Use sentinel or typed errors where callers need to branch on failure kind.
4. Fail fast on programmer errors, retry only transient external failures.

## Source
Authored in-repo at `deep-engineering/error-handling-patterns/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['Banned constructs: empty catch blocks, `_ = err`, `except: pass`. check-go and reviewers both enforce.']
