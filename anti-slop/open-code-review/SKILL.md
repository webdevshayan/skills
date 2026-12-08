# Open Code Review

## Trigger
When performing or receiving a structured code review.

## Instructions

- Run the checklist: correctness, security, performance, tests, naming, error handling.
- Run the stack check scripts and paste their JSON output into the review.
- Every claim in the review needs evidence — line numbers, output, or a reproducing command.
- Review the diff in context: read surrounding code, not just the changed lines.
- End with severity-tagged findings and a clear verdict.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/alibaba/open-code-review

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
