---
name: 3d-scroll-motion
description: Use when a three.js page needs to tell a story on scroll instead of auto-spinning, or when scroll-driven 3D is janky, out of sync, broken on mobile or ignores accessibility settings. Triggers - "scroll-driven 3D", "scroll animation three.js", "camera moves on scroll", "GSAP ScrollTrigger", "Lenis smooth scroll", "scrub timeline", "pin section", "section reveal / text reveal on scroll", "SplitText", "scroll jank / stutter", "prefers-reduced-motion", "scroll broken on iPhone", "address bar resize jump".
---

# 3D scroll motion: from auto-spin to scroll story

Episode 5 of "Hey Claude, make me a 3D website". Demo: the NOIR 09 bottle stops spinning on a `rotation.y += 0.01`
loop. Scrolling now drives a story: hero, then the notes (top, heart, base) as the camera orbits, then a pinned
label close-up, then a "Discover" CTA. Text lines rise in on cue, it stays smooth on a trackpad and an iPhone, and
it calms down for users who prefer reduced motion.

## Quality bar
- **Scroll is the timeline.** Every 3D change maps to scroll progress, and scrolling back plays it in reverse
  exactly. No time-based animation plays at a random moment.
- **Smooth but honest.** There's inertia on wheel and trackpad, native momentum on touch, and no scroll-jacking that
  fights the user.
- **3D and DOM stay in sync.** When a section's copy says "Heart notes", the camera is already on the heart shot.
- **Each beat breathes.** Key shots hold (pinned) long enough to read, and transitions are eased.
- **Accessible.** `prefers-reduced-motion` gets a calm version with the same content and order.
- **Mobile is first-class.** There's no jump when the address bar hides, and touch scrolling never gets trapped by
  the canvas.

## Architecture
```
<canvas class="webgl">  position: fixed; inset: 0; pointer-events: none; z-index: 0
<main class="story">    the DOM sections scroll normally above the canvas (z-index: 1)
  <section data-beat="hero"> <section data-beat="notes"> <section data-beat="label"> <section data-beat="cta">
```
A single GSAP timeline, scrubbed by one ScrollTrigger over `.story`, tweens a **plain state object**. The render
loop reads that state and damps toward it. GSAP never touches three.js objects directly, so the camera stays
smooth even when scroll input is jumpy.

## Recipe

### 1. Wire Lenis to GSAP's ticker (do this before creating any ScrollTrigger)
```js
import gsap from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';
import { SplitText } from 'gsap/SplitText';          // free since GSAP 3.13
import Lenis from 'lenis';
import 'lenis/dist/lenis.css';
gsap.registerPlugin(ScrollTrigger, SplitText);

const lenis = new Lenis({ lerp: 0.1, wheelMultiplier: 1, anchors: true }); // touch stays native by default
lenis.on('scroll', ScrollTrigger.update);
gsap.ticker.add((t) => lenis.raf(t * 1000));
gsap.ticker.lagSmoothing(0);
```
One RAF owner: Lenis runs on GSAP's ticker. Don't also call `lenis.raf` from your own `requestAnimationFrame`.

### 2. Map scroll progress to a state object
```js
export const state = { orbit: 0, camT: 0, exposure: 1.0, liquidGlow: 0, labelFocus: 0 };

const tl = gsap.timeline({
  defaults: { ease: 'none' },             // linear here: easing comes from damping and per-beat eases below
  scrollTrigger: { trigger: '.story', start: 'top top', end: 'bottom bottom', scrub: true },
});
// Positions are in "timeline seconds". Make them match the section lengths so DOM and 3D line up.
tl.to(state, { camT: 0.33, orbit: Math.PI * 0.5, ease: 'power2.inOut', duration: 1 }, 0)      // hero -> notes
  .to(state, { liquidGlow: 1, duration: 0.5 }, 0.5)
  .to(state, { camT: 0.66, orbit: Math.PI, ease: 'power2.inOut', duration: 1 }, 1)            // notes -> label
  .to(state, { labelFocus: 1, duration: 0.6 }, 1.4)
  .to(state, { camT: 1, exposure: 1.15, ease: 'power2.inOut', duration: 1 }, 2);              // label -> CTA
```
In the render loop (see **3d-camera** for `damp` and the path):
```js
const k = 1 - Math.exp(-5 * dt);
view.camT  += (state.camT  - view.camT)  * k;    // `view` = smoothed copy actually rendered
view.orbit += (state.orbit - view.orbit) * k;
bottle.rotation.y = view.orbit;
path.getPointAt(view.camT, camera.position);
renderer.toneMappingExposure = THREE.MathUtils.lerp(renderer.toneMappingExposure, state.exposure, k);
```
- `scrub: true` plus your own damping gives a single smoothing layer. `scrub: 1` plus Lenis plus damping stacks
  three layers and feels like moving through syrup. Choose one or two.
- To keep DOM and 3D aligned, label beats and convert them with `tl.addLabel('notes', 1)`. Calibrate by making
  each beat's timeline duration proportional to its section's height.
- Swap the old auto-spin for a scroll-linked orbit plus a tiny idle drift, so the bottle never fully freezes.

### 3. Section reveals (DOM copy)
```js
gsap.utils.toArray('[data-reveal]').forEach((el) => {
  const split = SplitText.create(el, { type: 'lines', mask: 'lines' });   // mask = overflow-hidden line wrappers
  gsap.from(split.lines, {
    yPercent: 110, duration: 0.9, ease: 'expo.out', stagger: 0.07,
    scrollTrigger: { trigger: el, start: 'top 80%', toggleActions: 'play none none reverse' },
  });
});
```
- A line-mask rise reads as premium. A whole-block fade-up reads as a template. Use line masks for headlines and a
  plain short fade for body copy.
- Run `SplitText` after fonts load (`await document.fonts.ready`), or the line breaks will be wrong.
- Small labels such as "TOP NOTES · BERGAMOT" can use a scramble/decode or counter. Use one signature move per
  element type, consistently.

### 4. Pinning a beat (hold the shot while copy changes)
```js
ScrollTrigger.create({
  trigger: '[data-beat="label"]',
  start: 'top top',
  end: '+=150%',          // hold for 1.5 screens of scroll
  pin: true,              // pins the DOM section; the fixed canvas is already "pinned"
  pinSpacing: true,
  anticipatePin: 1,
});
```
- The canvas is `position: fixed`, so **don't pin the canvas**. Pin the copy panel, and let the master timeline
  hold the camera (a flat stretch in the timeline) for the same span.
- After the GLB loads or fonts swap, call `ScrollTrigger.refresh()`. Layout heights changed, so the trigger
  positions are stale.
- Pinning inside a transformed ancestor breaks (fixed positioning becomes relative to that ancestor). Keep pinned
  sections out of transformed wrappers.

### 5. prefers-reduced-motion
```js
const mm = gsap.matchMedia();
mm.add({
  full: '(prefers-reduced-motion: no-preference)',
  reduced: '(prefers-reduced-motion: reduce)',
}, (ctx) => {
  const { reduced } = ctx.conditions;
  if (reduced) {
    lenis.destroy();                               // native scroll, no inertia
    // Discrete shots: snap state per section with a short cross-fade, no orbiting camera
    gsap.utils.toArray('[data-beat]').forEach((sec, i) => {
      ScrollTrigger.create({ trigger: sec, start: 'top center', end: 'bottom center',
        onToggle: (s) => s.isActive && gsap.to(state, { camT: i / 3, orbit: 0, duration: 0.01 }) });
    });
    gsap.set('[data-reveal]', { clearProps: 'all' }); // text is just visible
  } else {
    buildFullTimeline();                           // sections 2-4 above
  }
  return () => { /* matchMedia reverts its tweens and triggers automatically */ };
});
```
- Reduced motion isn't "no 3D". Keep the lit product and the shot changes, and remove continuous camera travel,
  parallax, inertia, idle spin and large zooms.
- Also honour it in the render loop: no idle drift and no particle drift.

### 6. Mobile touch
```js
ScrollTrigger.config({ ignoreMobileResize: true });   // address bar show/hide shouldn't recompute triggers
```
```css
.webgl { position: fixed; inset: 0; height: 100lvh; pointer-events: none; }  /* lvh: no resize jump */
section { min-height: 100svh; }
html, body { background: #0b0b0c; overscroll-behavior-y: none; } /* same colour as the clear colour */
```
- Keep `pointer-events: none` on the canvas. Otherwise iOS sends touches to the canvas and the page won't scroll.
  If you need drag-to-rotate, enable it only on a pinned beat, with `touch-action: pan-y` so vertical scroll still
  works.
- Leave Lenis's `syncTouch` off. Native touch momentum feels right on phones, and emulated touch inertia feels
  wrong.
- Resize the renderer from a ResizeObserver, but ignore height-only changes under about 120 px on mobile (the
  address bar). Otherwise the camera re-fits and jumps mid-scroll.
- Test with a real phone, or at least device emulation with touch. Wheel-only testing misses every touch bug.

## Common mistakes and fixes
- **Camera jitters while scrolling.** GSAP tweens `camera.position` directly, fighting the render loop. Fix: tween
  a state object and damp it in the loop.
- **Mushy, laggy scroll.** Lenis, `scrub: 2` and damping are all stacked. Fix: `scrub: true` plus one damping
  layer.
- **Scroll stutter.** Two RAF loops (Lenis's own plus GSAP's). Fix: drive Lenis from `gsap.ticker` and set
  `lagSmoothing(0)`.
- **Text says "Heart notes" but the camera is still on the hero.** The timeline isn't proportional to the
  sections. Fix: labels, and beat durations matched to section heights.
- **Triggers fire at the wrong place after load.** Layout changed after init. Fix: `ScrollTrigger.refresh()` after
  the model and fonts load.
- **Pinned section jumps.** It's pinned inside a transformed parent, or `anticipatePin` is missing. Fix: move it
  out and add `anticipatePin: 1`.
- **Page won't scroll on iPhone.** The canvas captures touch. Fix: `pointer-events: none` on the fixed canvas.
- **Jump when the address bar hides.** Triggers and camera re-fit on resize. Fix: `ignoreMobileResize`, `lvh`/`svh`,
  and ignore small height changes.
- **White flash at overscroll.** The body background differs from the scene. Fix: match `html`/`body` background to
  the clear colour.
- **SplitText lines break wrongly.** It was split before fonts loaded. Fix: `await document.fonts.ready`.
- **Reduced-motion users still get a spinning camera.** Fix: a `gsap.matchMedia` branch, and check the same flag in
  the render loop.

## Checklist
- [ ] Fixed canvas with `pointer-events: none`; DOM sections scroll above it
- [ ] Lenis runs on `gsap.ticker` with `lagSmoothing(0)`; only one RAF owner
- [ ] One scrubbed master timeline tweens a state object; the render loop damps it
- [ ] Beats are labelled; 3D shots land as their copy enters (check every section boundary)
- [ ] Line-mask reveals run after fonts load; one signature move per element type
- [ ] Key beats are pinned for enough scroll to read; `refresh()` runs after async loads
- [ ] Reduced-motion branch: native scroll, discrete shots, no idle spin
- [ ] Tested on a real phone: scrolls, no address-bar jump, no white overscroll
- [ ] Scrolling backwards reverses everything cleanly
