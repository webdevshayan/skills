# Benchmark Checklist

## Trigger
Before claiming any performance improvement in a PR, feed post, or report.

## Instructions

- Define the baseline: exact command, machine conditions, input data, warm vs cold.
- Run the benchmark at least 3 times; report the spread, not just the best run.
- Never quote a single run. Never compare across different machines or inputs.
- Report: median, variance, and the measurement method itself.
- If the win is within noise, say so plainly — no performance theater.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/cursor/plugins/pstack

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
