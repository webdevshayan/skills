# Modernize

## Trigger
When a PR or branch is stale: conflicts with main, failing CI from drift, or old dependencies.

## Instructions

- Fetch latest main and rebase onto it.
- Resolve conflicts conservatively: preserve main's intent, then re-apply the branch's change.
- Re-run the full test suite and stack check scripts after the rebase.
- Force-push only with --force-with-lease and a note that the branch was rebased.
- Summarize what changed in the rebase in the PR.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/t3dotgg/tstack

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
