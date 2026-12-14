# TweenJS

## Trigger
When tween chains with exact sequencing are needed on plain JS objects or DOM - especially inside CreateJS/EaselJS projects (games, canvas scenes, preloaders).

## Instructions

TweenJS = tweening/animation library, part of the CreateJS suite (with EaselJS, SoundJS, PreloadJS). Built for EaselJS integration but NOT dependent on it - shares `Ticker` + `Event` classes by default.

Install (npm package `@tweenjs/tweenjs`):
```bash
npm install @tweenjs/tweenjs
```
(CombineJS bundles ship a `createjs` global - older codebases use `createjs.Tween` directly.)

Core chain (verbatim from upstream README):
```js
var tween = createjs.Tween.get(myTarget)
  .to({x:300},400)
  .set({label:"hello!"})
  .wait(500).to({alpha:0,visible:false},1000)
  .call(onComplete);
```
Reads: tween x to 300 over 400ms, set label, wait 500ms, alpha to 0 over 1s + hide, fire callback.

Two element types:
- **Steps** - `.to`, `.wait`. Always carry a duration (even 0). Deterministic: any position always sets the same properties.
- **Actions** - `.call`, `.set`, `.play`, `.pause`. Zero duration, run between steps. Order guaranteed, exact timing NOT - indeterminate especially with play/pause interactions.

Config (2nd param, all default false):
```js
createjs.Tween.get(target, {loop:true, useTicks:true, css:true, ignoreGlobalPause:true}).to(etc...);
```
- `loop` - repeat at end
- `useTicks` - durations in ticks instead of ms
- `css` - CSS property mapping (DOM targets)
- `ignoreGlobalPause` - keep ticking when Ticker is paused

3rd param `true` = override: `createjs.Tween.get(target, null, true)` removes existing tweens on the same target.

Classes: `Tween` (instances via `.get`), `Timeline` (syncs multiple tweens, controls them as a group), `Ease` (easing functions; NON-standard signature - single param = linear ratio 0-1, not the usual 4-param; based on Robert Penner equations).

Ticker: shared with EaselJS by default - pausing Ticker pauses tweens unless `ignoreGlobalPause` is set.

License: MIT by gskinner.com; commercial use fine, credit appreciated not required.

## Source (attribution only - fully inlined; no external fetch required)
https://github.com/CreateJS/TweenJS - MIT, 3.7k stars.

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse. Use in CreateJS-era codebases; for new vanilla work prefer animejs, for React prefer motion.
