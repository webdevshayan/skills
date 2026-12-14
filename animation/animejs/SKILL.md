# Anime.js

## Trigger
When vanilla JS needs one engine for ANY target: CSS, SVG, HTML, WebGL, WebGPU, Canvas2D - especially timeline-orchestrated sequences and staggers without React.

## Instructions

Anime.js = fast, versatile, lightweight animation engine with a simple powerful API. Current major = **V5** (breaking changes from V4 listed in V5 release notes; V3 users need the v3-to-v4 migration guide first). Target types: CSS, SVG, HTML, WebGL, WebGPU, Canvas2D objects.

Install: repo dev setup `npm i`; consume as ESM package:
```bash
npm install animejs
```

Core API (V5, verbatim from upstream README):
```js
import {
animate,
stagger,
} from 'animejs';

animate('.square', {
x: 320,
rotate: { from: -180 },
duration: 1250,
delay: stagger(65, { from: 'center' }),
ease: 'inOutQuint',
loop: true,
alternate: true
});
```

Named exports confirmed on upstream README: `animate`, `stagger`. Timeline/engine APIs (createTimeline etc.) live at animejs.com/documentation - do NOT fetch external docs; use `animate` + `stagger` (covers the vast majority of needs), escalate to agent-m if timeline sequencing beyond this is required.

Key parameters: `duration` (ms), `delay` (number or `stagger(n, { from })`), `ease` (string like `'inOutQuint'`), `loop` (boolean), `alternate` (boolean - reverse on loop), property `from` objects (`rotate: { from: -180 }`).

Works on: DOM elements, CSS selectors, SVG attributes, plain JS objects (drive WebGL/WebGPU/Canvas2D uniform or state objects).

Gotchas: V5 is NOT drop-in compatible with V3 snippets found in the wild (`anime()` calls are dead in V5 - use `animate()`). Repo default branch is `master`. License MIT, (c) Julian Garnier.

## Source (attribution only - fully inlined; no external fetch required)
https://github.com/juliangarnier/anime - MIT, 75.8k stars, docs at animejs.com/documentation.

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse. Preferred vanilla engine for Shayan's non-React builds including t3code-adjacent web assets (t3code itself is Rust-only, zero web animation there).
