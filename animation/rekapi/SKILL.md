# Rekapi

## Trigger
When keyframe animation must target a CUSTOM renderer - not just DOM: canvas actors, diagram steps, programmatic timelines you control (play/pause/seek).

## Instructions

Rekapi = a keyframe animation library for JavaScript. Two jobs: defining keyframe-based animations, controlling playback. Core is RENDERER-AGNOSTIC - it defines a renderer API and ships renderers for HTML DOM and HTML5 2D `<canvas>`. Evergreen browsers only.

Install:
```bash
npm install --save rekapi
```

Module loading (verbatim from upstream README):
```js
// ES6
import { Rekapi, Actor } from 'rekapi';

// CommonJS
const rekapi = require('rekapi');
```
Named exports: `Rekapi`, `Actor`.

Canonical API shape (documented standard usage, docs at jeremyckahn.github.io/rekapi/doc):
```js
import { Rekapi, Actor } from 'rekapi';

const rekapi = new Rekapi(canvasContext);       // or new Rekapi() for DOM
const actor = new Actor({
  render(ctx, state) { /* draw using state */ }
});
rekapi.addActor(actor);

actor.keyframe(0,    { x: 0 });
actor.keyframe(1000, { x: 100 }, 'easeOutQuad');

rekapi.play();                                  // or playFrom(ms), pause(), stop()
rekapi.update(ms);                              // manual scrub for custom loops
```
Keyframes = (millisecond, state object, optional easing); positions interpolate between keyframes; renderers receive interpolated `state` per frame.

Dev loop (upstream README): `npm install` -> `npm run build` (dist/rekapi.js) -> `npm test` -> `npm run doc` -> `npm start` (tests at localhost:9010/test/, docs at localhost:9010/dist/doc/).

Gotchas: old-school lib (1,099 commits, low-activity) - solid for its niche, check canvas renderer context ownership (it draws on the context you hand it; clear frames yourself or let its DOM renderer handle CSS). For plain DOM tweening prefer tweenjs/motion; for heavy canvas scenes konva + its own animation may fit better. Rekapi wins when you need exact seek/playback control over a custom draw function.

## Source (attribution only - fully inlined; no external fetch required)
https://github.com/jeremyckahn/rekapi - MIT, API docs at jeremyckahn.github.io/rekapi/doc.

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse. Niche pick: default to konva (canvas scenes) or motion (DOM) unless playback scrubbing of a custom renderer is required.
