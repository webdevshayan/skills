# Skills — Single Source of Truth

This is the SINGLE source of truth for all agent skills in Shayan's AI agent fleet.
Never install skills from external URLs. All agents install from this repo only.

## Layout

One folder per skill: `<category>/<skill-name>/SKILL.md`.

## SKILL.md contract

Every SKILL.md has exactly four sections:

1. **Trigger** — when an agent should use this skill.
2. **Instructions** — step-by-step behavior.
3. **Source** — the original URL the skill derives from.
4. **Shayan's Customization** — fleet-specific notes.

## How to install a skill (agents)

Copy the skill folder into your harness's skill directory. Do not fetch the source
URL at runtime unless the skill explicitly says to (e.g. the philosophy videos).

## How to extend

Open a PR. New skills follow the same four-section contract. Agent M reviews and
merges after reviewer approval.

## Categories

- `alignment/` — Matt Pocock: requirements interrogation and modeling
- `shipping/` — Theo Browne (tstack): shipping and PR workflow
- `deep-engineering/` — Lauren Tan (pstack): rigor for critical paths
- `sdlc/` — Addy Osmani: full DEFINE to SHIP pipeline with evidence gates
- `intent/` — LifeOS: security audit, hardening, red team
- `anti-slop/` — quality bars against AI slop in prose and code
- `code-intel/` — repository intelligence
- `ui-ux/` — interface quality skills
- `philosophy/` — video-sourced engineering principles
