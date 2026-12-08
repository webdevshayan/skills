# Better Accessibility

## Trigger
For every UI PR — this is a gate, not a nice-to-have.

## Instructions

- Keyboard: every action reachable and operable; visible focus; logical tab order.
- Semantics: real buttons/links/inputs; aria only when semantics cannot do the job.
- Labels: every input has a programmatic label; icon buttons have accessible names.
- Contrast per WCAG AA; test with a contrast checker, not by eye.
- Test with a screen reader on the critical path at least once per feature.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/jakubkrehel/skills

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
