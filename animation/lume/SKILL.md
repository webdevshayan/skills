# LUME

## Trigger
When 2D/3D scenes should be built from HTML elements and CSS - GPU-powered 3D in markup, no imperative scene-graph code.

## Instructions

LUME = toolkit for rich interactive 2D/3D experiences: GPU-powered 3D HTML. Custom HTML elements (`<lume-scene>`, `<lume-node>`, `<lume-box size="1 2 3">`) rendered with CSS3D, WebGL, or both. Tagline element shows the pattern: `<lume-box size="1 2 3">`.

Package map:
- `lume` - main package: HTML elements for rich 2D/3D graphics; re-exports all packages below
- `@lume/element` - web-component system for defining new HTML elements
- `element-behaviors` - behaviors mix features onto elements (custom-element-style lifecycle; unlimited behaviors per element)
- `glas` - WebGL engine written in AssemblyScript (WASM perf), WIP
- LUMECraft - forkable demo apps (e.g. first-person-shooter with LUME + Solid.js + Meteor)

Install:
```bash
npm install lume
```

Canonical usage shape (custom-element + CSS pattern, standard documented usage - full examples at docs.lume.io):
```html
<script type="module">
  import 'lume'
</script>

<lume-scene>
  <lume-node size="100 100" position="40 60 0" rotation="0 0 45">
    <lume-box size="1 2 3"></lume-box>
  </lume-node>
</lume-scene>
```
Declarative attributes carry transform state (`position`/`rotation`/`size` take space-separated numbers); style/layout stays CSS; scene renders via CSS3D (DOM-backed) or WebGL (via glas) depending on scene settings.

Gotchas: WebGL engine `glas` is WIP - prefer CSS3D mode for production surfaces today; custom elements need the module import side-effect before markup works; browsers only (custom elements + WebGL). For imperative canvas control prefer konva/twojs; for code-driven 3D math prefer Three.js (outside this skill set).

## Source (attribution only - fully inlined; no external fetch required)
https://github.com/lume/lume - MIT, 1.7k stars, docs at lume.io / docs.lume.io.

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse. HTML-element approach works in any stack (including non-React); verify glas maturity before production WebGL use.
