# Blast Radius

## Trigger
Before any risky change: schema migrations, dep bumps, API changes, deletes.

## Instructions

- Enumerate everything that can break: callers, downstream jobs, caches, other teams, deploys in flight.
- For each, state how you will know it broke (signal) and how you will undo it (rollback).
- Write tests for the top 3 risks before making the change.
- Stage the rollout: behind a flag, by percentage, or to one environment first.
- Never run a migration without a tested down-path or a backup.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/cursor/plugins/pstack

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
