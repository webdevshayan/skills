# Better Motion

## Trigger
When adding or reviewing animation and transitions.

## Instructions

- Durations 150-300ms for UI transitions; longer only for large surface changes or storytelling.
- Animate transform and opacity only; animating layout properties causes jank.
- Use consistent easing: ease-out for entrances, ease-in for exits.
- Motion must explain spatial relationships — where things come from and go to.
- Respect prefers-reduced-motion: reduced motion means reduced, not zero feedback.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/jakubkrehel/skills

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
