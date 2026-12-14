# Remotion

## Trigger
When a video must be built programmatically from React code: product demos, agent run explainers, social clips, rendered to MP4 from code.

## Instructions

Remotion = "Make videos programmatically with React". A video is a function of images over time: you get a frame number and a blank canvas, and React renders each frame. First frame = 0, last frame = `durationInFrames - 1`.

**LICENSE WARNING (read first):** Remotion has a special license and requires obtaining a company license in some cases. Not plain MIT. Shayan's decision (2026-12-14): fleet use is NON-COMMERCIAL ONLY - fine under that; commercial or monetized use still needs a company license plus Shayan approval.

Start a project (requires Node.js):
```bash
npx create-video@latest
```

Core mental model - 4 video properties: `width`, `height`, `durationInFrames`, `fps`.

Composition registration in `src/Root.tsx` (verbatim from upstream docs):
```tsx
import {Composition} from 'remotion';

export const RemotionRoot: React.FC = () => {
  return (
    <>
      <Composition
        id="MyComposition"
        durationInFrames={150}
        fps={30}
        width={1920}
        height={1080}
        component={MyComposition}
      />
      <Composition
        id="MyCompositionPortrait"
        durationInFrames={150}
        fps={30}
        width={1080}
        height={1920}
        component={MyComposition}
      />
    </>
  );
};
```
A Composition = React component + video metadata. Registered = renderable, shows in Studio list.

Frame access + full-bleed wrapper (verbatim from upstream docs):
```tsx
import { AbsoluteFill, useCurrentFrame } from "remotion";

export const MyComposition = () => {
  const frame = useCurrentFrame();

  return (
    <AbsoluteFill
      style={{
        justifyContent: "center",
        alignItems: "center",
        fontSize: 100,
        backgroundColor: "white",
      }}
    >
      The current frame is {frame}.
    </AbsoluteFill>
  );
};
```

Video config (verbatim from upstream docs):
```tsx
import {useVideoConfig} from 'remotion';

export const MyComposition = () => {
  const {fps, durationInFrames, width, height} = useVideoConfig();

  return (
    <div>
      This {width}x{height}px video is {durationInFrames / fps} seconds long.
    </div>
  );
};
```

interpolate (verbatim from upstream docs): signature = input value, inputRange, outputRange, options. `inputRange` and `outputRange` must have the same length and at least one value. Linear per segment.
```ts
const opacity = interpolate(frame, [0, 20], [0, 1]);

// fade in AND out, multi-point
const opacity = interpolate(
  frame,
  [0, 20, durationInFrames - 20, durationInFrames],
  [0, 1, 1, 0],
);
```

Extrapolation options `extrapolateLeft` / `extrapolateRight` (default `extend`):
- `extend` - keep interpolating beyond the range
- `clamp` - return the closest value inside the range
- `identity` - return the input value
- `wrap` - loops the value change (v4.0.539+ repeats whole input range with >2 keyframes)

Measured examples: `interpolate(1.5, [0, 1], [0, 2])` -> extend 3, clamp 2, identity 1.5, wrap 1.

Typical clamp (stop scale growth after last keyframe):
```ts
const scale = interpolate(frame, [0, 20], [0, 1], {
  extrapolateLeft: 'clamp',
  extrapolateRight: 'clamp',
});
```

spring (upstream docs): default animation drives 0 -> 1 over time; stretch it with interpolate:
```ts
const frame = useCurrentFrame();
const {fps} = useVideoConfig();
const driver = spring({ frame, fps });

const marginLeft = interpolate(driver, [0, 1], [0, 200]);
```

CLI (standard usage, stable public commands):
```bash
npx remotion studio                 # live preview editor
npx remotion render MyComposition out/video.mp4
```
CLI ships via `@remotion/cli` (installed by create-video). Rendering at scale: Node.js APIs, Lambda, Vercel - docs at remotion.dev/docs.

Gotchas: composition renders frame-by-frame in headless Chrome - keep components pure (no random without seed, no Date.now(); use `random()` and `useCurrentFrame`). Docs hub: remotion.dev/docs.

## Source (attribution only - fully inlined; no external fetch required)
https://github.com/remotion-dev/remotion - SPECIAL LICENSE (company license required in some cases; see LICENSE.md), 79.4k stars, docs at remotion.dev.

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse. React-only - NEVER in t3code. Shayan decision 2026-12-14: non-commercial use approved (evaluation, internal, blog/social explainer videos). Commercial or monetized Remotion use remains blocked without a company license plus Shayan approval.
