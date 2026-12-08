# Sol Loop

## Trigger
When a well-defined task must be driven to completion autonomously.

## Instructions

- Plan first: break the task into verifiable steps with pass/fail criteria.
- Loop: implement one step, run its check, fix failures, repeat. Bounded iterations (max 5 per step).
- At every gate, record evidence (test output, command exit codes) — 'it should work' does not count.
- If a step fails twice, stop looping, document the blocker, and escalate.
- End with a full report: what was done, evidence per step, known gaps.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/t3dotgg/tstack

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
