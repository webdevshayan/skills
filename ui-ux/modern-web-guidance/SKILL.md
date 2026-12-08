# Modern Web Guidance

## Trigger
When building for the modern web platform or reviewing older patterns.

## Instructions

- Prefer platform features before libraries: view transitions, container queries, dialog, popover.
- Use IntersectionObserver / lazy loading for media; preload only what the next click needs.
- Ship less JavaScript: check whether CSS or HTML can do the job first.
- Follow current Chrome web guidance for performance (INP, LCP, CLS budgets).
- Check the source repo for up-to-date patterns; the web moves, the checklist ages.

## Source (attribution only — fully inlined; no external fetch required)
https://github.com/googlechrome/modern-web-guidance

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse.
