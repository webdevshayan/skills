# Gifenc

## Trigger
When frames must be encoded to GIF fast in pure JS (browser or Node): chart/animation loops, agent-run previews, flat-style graphics exports.

## Instructions

gifenc = fast, lightweight pure-JS GIF encoder. 9KB pre-GZIP. Browser + Node, ESM + CJS. Low-level by design (vs GIF.js): NO dithering - best for simple flat-style vector graphics, NOT photos or video frames with gradients.

Install:
```bash
npm install gifenc
```

Core pipeline (verbatim from upstream README):
```js
import { GIFEncoder, quantize, applyPalette } from 'gifenc';

const palette = quantize(data, 256);          // RGBA flat array -> <=256-color palette
const index = applyPalette(data, palette);    // -> Uint8Array, 1 byte per pixel
const gif = GIFEncoder();
gif.writeFrame(index, width, height, { palette });
gif.finish();
const output = gif.bytes();
```

API reference:
- `quantize(rgba, maxColors, opts)` - formats `"rgb565"` (default), `"rgb444"`, `"rgba4444"` (alpha). Opts: `oneBitAlpha`, `clearAlpha`, `clearAlphaThreshold`, `clearAlphaColor`.
- `applyPalette(rgba, palette, format)` - nearest palette color (euclidean RGB(A)), returns index bytes 0..255.
- `GIFEncoder({ auto = true, initialCapacity = 4096 })` - auto mode writes header + global palette on first frame. `auto: false` = you call `writeHeader()` + pass `{ first: true }`.
- `writeFrame(index, width, height, opts)` - opts: `palette`, `first`, `transparent`, `transparentIndex`, `delay` (ms), `repeat` (`0` = forever, `-1` = once, positive = count), `dispose` (-1 default).
- `finish()` - REQUIRED end-of-stream.
- `bytes()` copies; `bytesView()` zero-copy. Also: `reset()`, `buffer`, stream helpers (`writeByte`/`writeBytes`), `nearestColorIndex(palette, pixel)`.

Performance (upstream measured): 150 frames of 1024x1024 in Chrome = ~2.1s with 4 workers vs ~5s main thread. "Often more than twice as fast [as GIF.js] with similar visual results." No built-in worker API - pool pattern lives in `test/encode_web_workers.js` + `worker.js` (clone repo to reuse).

Gotchas: quantize per frame vs global palette - reuse one palette across frames for smaller GIFs; transparent GIFs need `rgba4444` format + `transparent: true` opts. `data` must be a flat RGBA Uint8Array/Uint8ClampedArray (canvas `getImageData(...).data` works directly).

## Source (attribution only - fully inlined; no external fetch required)
https://github.com/mattdesl/gifenc - MIT.

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse. Pairs with konva/twojs/manim frame output for inline blog GIFs.
