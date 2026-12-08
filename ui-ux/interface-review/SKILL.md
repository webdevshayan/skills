# Interface Review

## Trigger
Before shipping any UI change, and when asked to review an interface.

## Instructions

- Check hierarchy: does the eye land on the right thing first? Fix via size, weight, contrast, spacing.
- Check states: empty, loading, error, success, disabled. Missing states are bugs.
- Check consistency: spacing scale, radius scale, color tokens — no one-off values.
- Test at 360px, 768px, 1440px. Nothing may overflow or clip at any of them.
- Report findings with screenshots, ranked by user impact.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/jakubkrehel/skills

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
