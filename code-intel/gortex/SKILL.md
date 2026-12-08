# Gortex

## Trigger
Before editing an unfamiliar Go repository, or answering 'where is X handled?'.

## Instructions

- Map the repo: modules, entrypoints (main/cmd), public API surface, data models.
- Trace the data flow of the feature in question end to end before changing anything.
- Identify generated code, vendored code, and dead code — do not edit generated files by hand.
- Summarize the map in 10 lines max; attach it to the PR when the repo was large.
- Use this to avoid shotgun edits in repos the agent has never seen.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/zzet/gortex

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
