# Motion Canvas

## Trigger
When an informative vector animation must be CODE-driven and synced to a voice-over: technical explainers, algorithm walk-throughs, narrated diagrams - authored in TypeScript with a live editor.

## Instructions

Motion Canvas = TypeScript library using generators to program animations + a real-time preview editor. Designed for informative vector animations synchronized with voice-overs. Monorepo packages: `core`, `2d` (default 2D renderer), `create` (scaffolder), `player` (custom element for browser playback), `ui`, `vite-plugin`, `template`.

Create a project (Node.js >= 16):
```bash
npm init @motion-canvas@latest
# old npm fallback:
npm exec @motion-canvas/create@latest
```
Prompts: project name, TypeScript or JavaScript (docs recommend TS), exporters (built-in image sequence + optional FFmpeg video exporter). Then:
```bash
cd <project-path>
npm install
npm start    # editor at http://localhost:9000/
```
Scenes hot-reload on save. Press `0` in the editor to refocus the camera if the preview is lost.

Example scene (`src/scenes/example.tsx`, verbatim from upstream quickstart):
```ts
import {Circle, makeScene2D} from '@motion-canvas/2d';
import {all, createRef} from '@motion-canvas/core';

export default makeScene2D(function* (view) {
  const myCircle = createRef<Circle>();

  view.add(
    <Circle ref={myCircle} x={-300} width={140} height={140} fill="#e13238" />,
  );

  yield* all(
    myCircle().position.x(300, 1).to(-300, 1),
    myCircle().fill('#e6a700', 1).to('#e13238', 1),
  );
});
```

Mechanics (from upstream quickstart):
- `makeScene2D()` takes a generator function; `view.add()` adds nodes to the view.
- `createRef<Circle>()` + the `ref={...}` attribute wire the reference; read/write the node as `myCircle()`.
- Property read: `myCircle().fill()` -> `"#e13238"`. Immediate set: pass value only. Tween: second arg = duration in SECONDS (`fill('#e6a700', 1)`).
- `.to(value, duration)` chains sequential tweens on one property.
- `yield*` pauses the generator until the animation finishes - nothing plays unless yielded.
- `all(...)` runs tweens concurrently. `waitFor` (time events) lives in the Time Events docs - use for pauses between beats.

Project registration (`src/project.ts`):
```ts
import {makeProject} from '@motion-canvas/core';
import example from './scenes/example?scene';

export default makeProject({
  scenes: [example],
});
```
Scene imports REQUIRE the `?scene` suffix (transforms the module into a proper scene + enables preview refresh).

Rendering: image-sequence exporter built in; FFmpeg video exporter optional (select during scaffold) - rendering docs at motion-canvas.io/docs/rendering. Do not fetch external docs beyond this; escalate gaps to agent-m.

Gotchas: durations are SECONDS here (unlike ms-based tween libs). Editor port 9000. npm < 8.15.1 has a scaffold bug.

## Source (attribution only - fully inlined; no external fetch required)
https://github.com/motion-canvas/motion-canvas - MIT, 21k stars, docs at motion-canvas.io.

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse. Preferred for narrated technical explainers (Shayan's blog/social video lane). Node toolchain only - never touches t3code.
