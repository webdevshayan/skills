# Two.js

## Trigger
When the SAME 2D drawing code must render in SVG, Canvas2D, AND WebGL - or when a tiny renderer-agnostic drawing API beats a full scene graph.

## Instructions

Two.js = "a two-dimensional drawing api meant for modern browsers", renderer agnostic: the same API renders via webgl, canvas2d, and svg. Headless mode available (Node + canvas polyfill) for server-side rendering.

Install:
```bash
npm install --save two.js
```
Script tag (local build): `<script src="js/two.min.js"></script>`.

Boilerplate - fullscreen spinning rectangle (verbatim from upstream README):
```html
<script>
var two = new Two({
fullscreen: true,
autostart: true
}).appendTo(document.body);
var rect = two.makeRectangle(two.width / 2, two.height / 2, 50 ,50);
two.bind('update', function() {
rect.rotation += 0.001;
});
</script>
```

Headless / Node Canvas (verbatim from upstream README):
```js
var two = new Two({
width: width,
height: width,
domElement: canvas
});
two.render();
```

API surface confirmed on README: `new Two({...})`, `.appendTo()`, `makeRectangle`, `bind('update', fn)`, `two.render()`. Same-family constructors (`makeCircle`, `makeGroup`, `makePath`) are the documented standard API shape; events (`Two.Events`) and `two.play()` exist in the same API family. ES6 imports for internals: `import { Vector } from 'two.js/src/vector.js'`.

Animation model: mutate object properties (rotation, translation, scale) inside a `bind('update')` callback; `autostart: true` runs the loop, or call `two.play()`.

Renderer choice: pass `type` in the constructor options (`Two.Types` - svg, canvas, webgl); same scene code across all three. Minified build from `dev` branch: `build/two.min.js`.

Gotchas: legacy lib (v0.7.x line, ES6 imports since 0.7.5+) - fine for simple generative/interactive scenes; for heavy scene graphs prefer konva; for 3D prefer lume. No built-in tweening - pair with ola or tweenjs for property animation.

## Source (attribution only - fully inlined; no external fetch required)
https://github.com/jonobr1/two.js - MIT.

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse. Vanilla-only: safe for any Shayan web build including non-React stacks.
