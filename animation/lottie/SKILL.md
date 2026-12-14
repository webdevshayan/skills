# Lottie

## Trigger
When an After Effects animation (exported as JSON) must play on web, Android, iOS, or React Native - or when choosing a player/format for motion assets.

## Instructions

Lottie = Airbnb's animation ecosystem: After Effects animations exported to JSON via the Bodymovin plugin, rendered natively on every platform. `airbnb/lottie` itself is the DOCS HUB (airbnb.io/lottie), not a player - the players are separate repos.

Ecosystem map:
- Official players: `airbnb/lottie-web` (web), `airbnb/lottie-android`, `airbnb/lottie-ios`
- After Effects plugin ships under the lottie-web umbrella (Bodymovin export)
- Others: lottie-react-native, Lottie-Windows, QtLottie, Skottie (Skia), Xamarin, NativeScript, Titanium, Samsung/rlottie, python-lottie

Web player usage (`lottie-web`, verbatim from upstream README):
```bash
npm install lottie-web
```
```html
<script src="js/lottie.js" type="text/javascript"></script>
```
(CDN alternative: cdnjs.com/libraries/bodymovin)
```js
lottie.loadAnimation({
  container: element, // the dom element that will contain the animation
  renderer: 'svg',
  loop: true,
  autoplay: true,
  path: 'data.json' // the path to the animation json
});
```

Load options: `animationData` (object; mutually exclusive with `path`; deep-clone if it contains repeaters and you load it multiple times), `renderer` (`'svg'` / `'canvas'` / `'html'`), `loop` (true/false/number), `autoplay`, `name`, `container`. Canvas renderer reuse goes through `rendererSettings.context` (2d only) and YOU clear the canvas each frame.

Instance methods: `play()`, `stop()`, `pause()`, `setSpeed(speed)` (1 = normal), `goToAndStop(value, isFrame)` / `goToPlay` (`isFrame` true = frame number, false = time), `setDirection(1 | -1)`, `playSegments(segments, forceFlag)`, `setSubframe(useSubFrames)`, `getDuration(inFrames)`, `destroy()` (DOM element is emptied).

Global API: `lottie.play/stop/destroy(name)`, `loadAnimation()`, `searchAnimations()`, `setQuality()`, `freeze()/unfreeze()`, `resize()`, `setLocationHref()` (Safari mask fix).

Events: `complete`, `loopComplete`, `enterFrame`, `segmentStart`, `data_ready`, `DOMLoaded`.

Gotchas: pick ONE renderer per scene ('svg' = crisp + eventful; 'canvas' = fast for many layers). JSON assets are code too - keep them in-repo and versioned.

## Source (attribution only - fully inlined; no external fetch required)
https://github.com/airbnb/lottie (docs hub), https://github.com/airbnb/lottie-web (web player) - MIT.

## Shayan's Customization
Fleet rules: install only from `webdevshayan/skills` (this repo). After the first successful use, record what worked in `agents-db/memory/problems-solved/` and bump reuse_count on the next reuse. Use when Shayan supplies AE assets; for code-only motion prefer motion/animejs.
