# tech-debt-inventory

**Category:** `code-intel` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Encountering debt: workarounds, fragile code, missing tests in load-bearing paths.

## Instructions
1. Log location, cost (time/fragility), and payoff of fixing in the debt ledger.
2. Do not fix debt inline unbidden; that is scope creep.
3. Rank debt by cost of leaving it, not by aesthetic annoyance.
4. Review the ledger in retros; promote the top item to the backlog if justified.

## Source
Authored in-repo at `code-intel/tech-debt-inventory/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
["The debt ledger lives in retros/<week>.md under 'Debt'; unlogged debt resurfaces as surprise incidents."]
