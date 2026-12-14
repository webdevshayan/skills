# Ola

## Trigger
When a number must glide to new values in real time - cursors, joystick targets, camera positions, drag smoothing - without running an animation loop or timeline.

## Instructions

Ola = smooth animation library for interpolating numbers in real time. Values ease over time instead of jumping; driven by math functions, so NO tick loop needed. Mid-transition updates stay smooth (no harsh corners when you change the target while moving). Client-side, tiny.

Install:
```bash
npm install ola
```
CDN: `<script src="https://cdn.jsdelivr.net/npm/ola"></script>`

Create (factory style, no `new`):
```js
import Ola from "ola";
const pos = Ola({ x: 0 });
```

Multi-value + set on events (verbatim from upstream README):
```js
const pos = Ola({ x: 0, y: 0 });

window.addEventListener('click', e => {
  pos.set({ x: e.pageX, y: e.pageY });
});
```

Read - property access or getter:
```js
console.log(pos.x);      // property
log(position.get("x"));  // getter form
```

Update - async by design (300 ms default transition):
```js
position.set({ x: 100, y: 100 });
motor.angle = 90;        // property write ALSO triggers the transition
```

Duration option - second constructor arg, milliseconds:
```js
const motor = Ola({ angle: 180 }, 1000);   // 1s transitions
const position = Ola({ x: 0, y: 0 }, 100); // 100ms
```

Per-set override (and it sticks for later sets):
```js
const pos = Ola({ x: 0 }, 1000);
pos.set({ x: 100 }, 3000);
```

Extras: single-number alias (`Ola(20)` -> read/write `.value`), arrays work (`Ola([0,0,0,0])` with index writes), ~1000 independent instances fine, internals readable at `_value` / `$value`.

Mental model: read the value every frame (rAF, Three.js render loop, konva update) and write it to whatever you animate - the library owns the easing. Pairs naturally with konva/twojs/three render loops and with rekapi-style custom renderers.

License: MIT.

## Source (attribution only - fully inlined; no external fetch required)
https://github.com/franciscop/ola - MIT, docs at francisco.io/docs/ola (attribution only).

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse. Vanilla-only: safe everywhere including t3code-adjacent web assets.
