# api-contract-design

**Category:** `deep-engineering` · **Owner:** Shayan · **Version:** 1.0 · **Applies to:** all fleet agents (agent-m, f1, f2, b1, b2, r1, r2)

## Trigger
Designing a new endpoint, RPC, library interface, or event schema.

## Instructions
1. Define error responses and codes before the happy path.
2. Decide versioning strategy and pagination up front, even for v1.
3. Make write operations idempotent or document why they cannot be.
4. Document the contract in code (types, doc comments), not in external wikis.

## Source
Authored in-repo at `deep-engineering/api-contract-design/SKILL.md` in the `webdevshayan/skills` registry. This registry is the **single source of skills** for the fleet: no external skill installs, no third-party marketplaces. Changes only via PR from an `agent-m/<slug>` branch with R1+R2 approval.

## Shayan's Customization
['Contracts live in code; Shayan rejects design docs that drift from the compiled types.']
