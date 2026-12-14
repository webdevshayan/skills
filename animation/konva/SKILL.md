# Konva

## Trigger
When an interactive canvas scene is needed: design editors, whiteboards, diagrams, annotations, map overlays - shapes with their own events, drag behavior, transforms, and export.

## Instructions

Konva.js = HTML5 Canvas framework for interactive graphics (fork lineage from KineticJS). Scene graph: Stage -> Layer -> Shapes; every shape carries its own events, drag, transforms, animation, cache, export.

Install:
```bash
npm install konva
```
CDN: `<script src="https://unpkg.com/konva@10/konva.min.js"></script>` (current major line = 10).

Stage -> Layer -> shape pattern (verbatim from upstream README):
```js
import Konva from 'konva';

const container = document.createElement('div');
document.body.appendChild(container);

const stage = new Konva.Stage({ container, width: 600, height: 400 });
const layer = new Konva.Layer();
const box = new Konva.Rect({
x: 50,
y: 50,
width: 120,
height: 80,
fill: '#00a8e8',
draggable: true,
});

layer.add(box);
stage.add(layer);
```

Tree-shakeable minimal core (skip shapes/filters you do not need):
```js
import Konva from 'konva/lib/Core';
import { Rect } from 'konva/lib/shapes/Rect';
import { Blur } from 'konva/lib/filters/Blur';
```

Server-side / Node: needs a canvas backend - `npm install konva canvas` (or skia-canvas, @napi-rs/canvas) + `import 'konva/canvas-backend'`. Web Workers: use OffscreenCanvas and `toBlob()` (NOT `toDataURL()`).

Event + drag basics: shapes take `draggable: true` (above) and `on('click' | 'tap' | 'dragmove' | ..., handler)`; stage/layer/node events fire through Konva's own system (per-shape events are a core capability per upstream). Transformer (select + resize handles) ships as `Konva.Transformer` paired with node selection - canonical demo `select_and_transform/Basic_demo` on konvajs.org. `Konva.Animation` = frame-driven layer redraw loop for manual canvas animation.

Framework bindings (all npm): React -> `react-konva`, Vue -> `vue-konva`, Svelte -> `svelte-konva`, Angular -> `ng2-konva`.

License: MIT, no license key. Targets ES2018+ browsers.

## Source (attribution only - fully inlined; no external fetch required)
https://github.com/konvajs/konva - MIT, docs + demos at konvajs.org.

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse. React bindings exist but react-konva is NOT for t3code (Rust-only) - vanilla Konva fine elsewhere.
