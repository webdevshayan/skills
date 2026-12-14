# Manim

## Trigger
When a mathematical or explanatory animation must be rendered to video from Python: equation derivations, geometry, graphs, algorithm visualizations for blog/social explainers.

## Instructions

Manim (Manim Community Edition) = community-maintained Python framework for mathematical animations ("an animation engine for explanatory math videos"). Forked lineage from 3b1b/manim (Grant Sanderson, 3Blue1Brown). NOTE: project currently undergoing a major refactor - new-feature PRs mostly not accepted; build on the stable API below.

Install: system dependencies first (OS-specific; docs at docs.manim.community), then:
```bash
pip install manim
```
Docker alternative: `manimcommunity/manim` image on DockerHub. Jupyter: try.manim.community (or `%%manim` cell magic). Dev management commonly via `uv`.

First scene (verbatim from upstream README, save as example.py):
```python
from manim import *

class SquareToCircle(Scene):
    def construct(self):
        circle = Circle()
        square = Square()
        square.flip(RIGHT)
        square.rotate(-3 * TAU / 8)
        circle.set_fill(PINK, opacity=0.5)
        self.play(Create(square))
        self.play(Transform(square, circle))
        self.play(FadeOut(square))
```

Render:
```bash
manim -p -ql example.py SquareToCircle
```
Flags: `-p` preview (open player), `-ql` low quality, `-s` final frame only, `-n <number>` skip to nth animation, `-f` open file browser.

Core building blocks (confirmed on README): `Scene` with `construct()`, mobjects (`Circle`, `Square`), transform/creation animations passed to `self.play(...)` (`Create`, `Transform`, `FadeOut`), constants (`RIGHT`, `PINK`, `TAU`). Broader surface (Text, MathTex, axes, ValueTracker, updaters) is standard documented Manim API - scope additions to these stable classes only; escalate anything beyond to agent-m.

Gotchas: heavy system deps (Cairo/FFmpeg/Pango variants per OS) - prefer the Docker image in CI. LaTeX output needs a TeX distribution. Keep scenes deterministic (fixed seeds) so re-renders match.

## Source (attribution only - fully inlined; no external fetch required)
https://github.com/ManimCommunity/manim - dual MIT (3blue1brown LLC LICENSE + Manim Community LICENSE.community), 44k stars, docs at docs.manim.community.

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse. Use for blog/social math explainers (pairs with the article pipeline: render MP4, embed). Python-side only - never touches t3code.
