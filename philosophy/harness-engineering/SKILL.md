# Harness Engineering

## Trigger
When designing agent workflows, harnesses, or evaluating agent output.

## Instructions

- Core idea: capability = model + harness. The loop, tools, checks and memory around the model decide output quality as much as the model does.
- Give agents deterministic verification (scripts, tests, benchmarks) — taste cannot be prompted, but checks can.
- Keep context small and structured; feed evidence, not raw dumps.
- Design the loop to stop: bounded iterations, explicit exit conditions.
- Write the resulting principles into agents-db/memory/lessons/ after watching.
- Watch the video and extract principles; do not paraphrase from memory.

## Source
https://youtu.be/2dT6H0qyCk4

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
