# SDLC Overview

## Trigger
Starting any project or feature that will take more than one session.

## Instructions

- Run the full DEFINE to SHIP pipeline; do not skip phases silently.
- Every phase exit is an evidence gate: name the artifact and the evidence before moving on.
- If a phase gate fails, stop and fix the phase — do not carry ambiguity downstream.
- Record phase transitions in the PR or the feature doc so reviewers can audit.
- Small tasks (<1 session, low risk) may compress phases but still need the ship gate: evidence.

## Source (attribution only — fully inlined; no external fetch required)
https://skills.addy.ie/skills/ and https://github.com/addyosmani/agent-skills

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
