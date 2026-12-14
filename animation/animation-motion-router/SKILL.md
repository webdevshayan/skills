# Animation & Motion Router

## Trigger
When any task needs animation, motion, canvas/2D/3D graphics, programmatic video, GIF encoding, or agent UI components, pick the right library from the 15 animation skills in this category before writing code.

## Instructions

Decision table - one pass, no guessing. All 15 skills live in `animation/` next to this file; read the chosen SKILL.md before writing code.

| Task | Use | Why |
| --- | --- | --- |
| React UI micro-interactions, gestures, layout transitions, scroll-linked effects | `animation/motion` | Hybrid engine, springs, `motion/react`; Framer Motion successor |
| Timeline-orchestrated DOM/SVG/WebGL/Canvas2D/WebGPU animations, staggers | `animation/animejs` | v5 engine, one `animate()` call for any target type |
| Minimal real-time value smoothing (numbers that ease instead of jump) | `animation/ola` | 300ms default interpolation, no tick loop, mid-transition updates stay smooth |
| Classic tween chains with CreateJS (EaselJS scenes, games) | `animation/tweenjs` | `.get().to().wait().call()` chains, shared Ticker |
| Keyframe engine with a custom renderer target | `animation/rekapi` | Renderer-agnostic core, DOM + canvas renderers included |
| Programmatic video from React code | `animation/remotion` | Video = function of frames; real React components, real render CLI |
| Mathematical/explanatory animations rendered to MP4 | `animation/manim` | Python, `Scene.construct`, `self.play` |
| Code-driven vector animations synced to voice-overs (TypeScript) | `animation/motion-canvas` | Generator-based scenes + live editor at localhost:9000 |
| After Effects JSON animations on web/mobile | `animation/lottie` | Bodymovin export + `lottie-web` player (SVG/canvas/HTML) |
| Interactive canvas scenes: editors, whiteboards, diagrams, annotations | `animation/konva` | Scene graph with per-shape events, drag, transformers, export |
| Renderer-agnostic 2D drawing (SVG/Canvas2D/WebGL same API) | `animation/twojs` | `makeRectangle` + `bind('update')` |
| GPU 3D via HTML elements (2D/3D scenes in markup) | `animation/lume` | `<lume-scene>`/`<lume-box>` custom elements, CSS3D/WebGL |
| Fast pure-JS GIF encoding (flat vector frames, not photos) | `animation/gifenc` | quantize -> applyPalette -> writeFrame, ~2x faster than GIF.js |
| UI for AI agents: tool calls, decisions, traces, approvals | `animation/affectui` | shadcn-style copy-paste React components, agent-specific set |
| Undecided between two | default `animation/motion` (React projects) or `animation/animejs` (vanilla) | Biggest surface, best docs |

Hard rules:

1. Read the chosen SKILL.md fully before the first line of code. Never invent API names.
2. One animation library per project unless two are explicitly needed for different layers (e.g. konva canvas + motion UI).
3. Every animation respects `prefers-reduced-motion`; reduced means reduced, not zero.
4. Animate transform and opacity first; layout properties (width, top, margin) cause jank.
5. `animation/remotion` has a SPECIAL license: non-commercial use approved by Shayan 2026-12-14; commercial or monetized use is blocked without a company license plus Shayan approval. All other 14 are MIT.

## Source (attribution only - fully inlined; no external fetch required)
Decision table distilled from the 14 upstream READMEs listed in each skill's Source section.

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse. t3code is Rust-only (zero React): for t3code UI use vanilla libs (animejs, ola, twojs, gifenc), never React-based skills (motion/react, remotion, affectui).
