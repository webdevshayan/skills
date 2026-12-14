# Motion

## Trigger
When a React, Vue, or vanilla JS project needs animation: micro-interactions, springs, gestures, layout transitions, scroll-linked effects, timelines, or enter/exit presence.

## Instructions

Motion = open-source animation library, successor to Framer Motion. Import from `motion/react` instead of `framer-motion`. Hybrid engine: JavaScript + native browser APIs for 120fps GPU-accelerated output. TypeScript, tree-shakable.

Install:
```bash
npm install motion      # React + vanilla JS
npm install motion-v    # Vue
```
CDN (pin a version, not `latest`): `https://cdn.jsdelivr.net/npm/motion@11.11.13/+esm`. Legacy global build `dist/motion.js` exposes `Motion.animate`.

React component (upstream README):
```jsx
import { motion } from "motion/react";

<motion.div animate={{ x: 100 }} />
```

Vanilla JS first animation:
```js
import { animate } from "motion";

animate(".box", { rotate: 360 });

// or element refs
const boxes = document.querySelectorAll(".box");
animate(boxes, { rotate: 360 });
```

Animatable: CSS properties, SVG attributes/paths, independent transforms (`x`, `y`, `rotateY`), JS objects. Hardware-accelerated when animating `x`, `y`, `opacity`, `filter`, `transform`.

Options + keyframes + easing:
```js
animate(
  element,
  { scale: [0.4, 1] },          // array = from -> to keyframes
  { ease: "circInOut", duration: 1.2 }
);
```

Springs:
```js
animate(element, { rotate: 90 }, { type: "spring", stiffness: 300 });
```

Stagger:
```js
import { animate, stagger } from "motion";

animate("li", { y: 0, opacity: 1 }, { delay: stagger(0.1) });
```

Animating JS objects (e.g. Three.js camera/rotation):
```js
animate(
  cube.rotation,
  { y: rad(360), z: rad(360) },
  { duration: 10, repeat: Infinity, ease: "linear" },
);
```

Vue equivalent:
```jsx
import { motion } from "motion-v";

<motion.div :animate={{ x: 100 }} />
```

Named API surface (docs at motion.dev): `animate`, `scroll` (scroll-linked), `inView` (scroll-triggered), gestures (drag/hover/press), layout transitions, timelines. Upstream docs pages: `/docs/scroll`, `/docs/inview`, `/docs/animate`.

AI tooling: `npx motion-ai` installs the motion skill + MCP for Claude Code, Cursor, Amp, OpenCode, Gemini CLI, Copilot (kit MIT; bezier editing + CSS spring generation need paid Motion+). MCP server: mcp.motion.dev. Fleet agents must NOT fetch external docs - use this file + the named-API list above; ask agent-m if an API beyond this list is needed.

Fleet rules: durations 150-300ms for UI transitions; animate transform/opacity first; `prefers-reduced-motion` = reduced, not zero.

## Source (attribution only - fully inlined; no external fetch required)
https://github.com/motiondivision/motion - MIT, 36.4k stars, docs at motion.dev.

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse. React/Vue only - NEVER in t3code (Rust-only); vanilla `animate` from `motion` is allowed in plain-JS builds.
