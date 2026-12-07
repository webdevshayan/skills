# test-pyramid

**Category:** `sdlc` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Adding tests for any change.

## Instructions
1. Many fast unit tests, some integration tests, few end-to-end tests.
2. No new e2e test without a failing lower-level path that justifies it.
3. Tests are deterministic: no sleeps, no ordering dependence, no shared mutable fixtures.
4. A bug fix ships with the test that would have caught it.

## Source
Authored in-repo at `sdlc/test-pyramid/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['Flaky or chatty tests are an anti-pattern (memory/anti-patterns/chatty-tests.md); quarantine and fix, never delete silently.']
