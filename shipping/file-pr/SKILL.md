# File Pr

## Trigger
When a change is complete and verified, or when partial work needs review early.

## Instructions

- Keep the diff small; if it grew past ~400 lines, split into stacked PRs.
- Write a problem-first description: what was broken, why, how this fixes it, how you proved it.
- Attach evidence: test output, benchmark numbers, or a screenshot of the live preview.
- Self-review your own diff before requesting review; fix the obvious stuff first.
- Run the pre-review scripts for your stack before opening. No exceptions.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/t3dotgg/tstack

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
