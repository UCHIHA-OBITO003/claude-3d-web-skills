---
name: 3d-camera
description: Use when a three.js scene feels static, the product is badly framed or cropped on mobile, camera moves look robotic, or the camera clips through objects. Triggers - "make the camera cinematic", "camera move / dolly / orbit / fly-through", "camera path", "CatmullRomCurve3", "smooth camera", "easing camera", "FOV / focal length", "object cut off on mobile / portrait", "responsive three.js camera", "depth of field", "BokehPass", "camera clipping through model", "near plane".
---

# 3D camera: from static to cinematic

Episode 4 of "Hey Claude, make me a 3D website". Demo: the NOIR 09 bottle stops sitting dead centre at a 75° FOV.
A 50 mm-equivalent lens frames it on the right third, the camera arcs slowly from a low hero angle up to the cap,
the background falls into soft focus, and on a phone it's framed for portrait instead of cropped.

## Quality bar
- **A lens, not a default.** The FOV is chosen like a focal length: product shots sit at 35-85 mm equivalent, not
  three's default 50° vertical, which is about 39 mm.
- **Composed.** The hero sits on a third, with space for copy. In portrait it fills about 55-65% of the height and
  is never cut off.
- **Every move eases in and out.** Nothing starts or stops instantly, and nothing moves at constant linear speed.
  The camera has weight.
- **Never clips.** The camera stays outside every mesh's bounding sphere plus the near plane, at every progress
  value.
- **DOF supports the hero.** Use a subtle background fall-off. Don't blur the label into mush.

## Recipe

### 1. FOV as focal length
`PerspectiveCamera.fov` is the **vertical** FOV in degrees. Think in millimetres instead:
```js
const camera = new THREE.PerspectiveCamera(30, w / h, 0.05, 50);
camera.filmGauge = 35;          // full-frame equivalent (default)
camera.setFocalLength(65);      // sets fov from mm; 65 mm is a flattering product lens
```
| mm | Feel | Use |
|---|---|---|
| 18-24 | Wide, distorted, dramatic perspective | Interiors, fly-throughs, "epic" low angles |
| 35 | Natural documentary | Environment and hero together |
| 50-65 | Neutral, true proportions | Default product hero |
| 85-135 | Compressed, flattering, background enlarged | Macro details, label close-ups, DOF shots |

A longer lens means the camera sits further away for the same framing, so there's less perspective distortion on
the bottle and a calmer image. Animating the focal length while dollying the opposite way (a dolly zoom) is a
one-off effect, not a default move.

### 2. Fit the hero to the frame, both axes
```js
export function fitDistance(camera, radius, fill = 0.6) {
  const vFov = THREE.MathUtils.degToRad(camera.fov);
  const hFov = 2 * Math.atan(Math.tan(vFov / 2) * camera.aspect);
  const limiting = Math.min(vFov, hFov);           // portrait: horizontal is the limit
  return radius / fill / Math.sin(limiting / 2);   // fill = fraction of the frame the sphere spans
}
```
Recompute on every resize. In portrait the horizontal FOV gets narrow, and a desktop-tuned distance crops the
bottle.

### 3. Framing rules for portrait and landscape
```js
function frame() {
  const { clientWidth: w, clientHeight: h } = container;
  const portrait = h > w;
  camera.aspect = w / h;
  camera.setFocalLength(portrait ? 45 : 65);       // portrait: slightly wider lens
  camera.updateProjectionMatrix();
  baseDistance = fitDistance(camera, heroRadius, portrait ? 0.62 : 0.5);
  // Shift the image, not the object: keeps perspective true and leaves room for copy.
  // Landscape: hero on the right third. Portrait: hero in the upper-middle, copy below.
  if (portrait) camera.setViewOffset(w, h, 0, h * 0.08, w, h);
  else camera.setViewOffset(w, h, -w * 0.16, 0, w, h);
  renderer.setSize(w, h, false);
}
new ResizeObserver(frame).observe(container);
```
- **Landscape:** hero on the left or right third, copy in the other two thirds, and the horizon line low.
- **Portrait:** hero centred horizontally, in the top 55-60% of the screen, with copy in the lower 40%. Don't
  shrink a landscape composition. Re-compose it.
- `setViewOffset` is a lens shift, so verticals stay vertical. Moving the object or `lookAt` sideways instead
  makes the camera yaw and changes the perspective.
- Keep a low camera, slightly below the shoulder and looking up 3-8°, to make a small product feel monumental.

### 4. Eased paths: CatmullRomCurve3, never linear
```js
const path = new THREE.CatmullRomCurve3([
  new THREE.Vector3(2.6, 0.35, 3.2),    // low hero three-quarter
  new THREE.Vector3(0.4, 0.7, 3.6),     // frontal, label read
  new THREE.Vector3(-2.2, 1.3, 2.4),    // arc round
  new THREE.Vector3(-0.6, 1.9, 1.6),    // high, looking down at the cap
], false, 'centripetal');               // centripetal: no loops or overshoots between close points
const look = new THREE.CatmullRomCurve3([
  new THREE.Vector3(0, 0.45, 0), new THREE.Vector3(0, 0.5, 0),
  new THREE.Vector3(0, 0.6, 0), new THREE.Vector3(0, 0.85, 0),
], false, 'centripetal');

const ease = (t) => (t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2); // easeInOutCubic
const pos = new THREE.Vector3(), tgt = new THREE.Vector3(), lookNow = new THREE.Vector3();
let progress = 0;          // 0..1 from scroll (3d-scroll-motion) or a GSAP timeline
let last = performance.now();

renderer.setAnimationLoop((time) => {
  const dt = Math.min((time - last) / 1000, 0.05);  // seconds, clamped so a background tab can't jump
  last = time;
  const u = ease(progress);
  path.getPointAt(u, tgt);                         // getPointAt = arc-length, even speed along the curve
  pos.x = THREE.MathUtils.damp(pos.x, tgt.x, 4, dt);   // frame-rate-independent smoothing ("weight")
  pos.y = THREE.MathUtils.damp(pos.y, tgt.y, 4, dt);
  pos.z = THREE.MathUtils.damp(pos.z, tgt.z, 4, dt);
  camera.position.copy(pos);
  look.getPointAt(u, tgt);
  lookNow.lerp(tgt, 1 - Math.exp(-6 * dt));
  camera.lookAt(lookNow);
  renderer.render(scene, camera);
});
```
- Use **`getPointAt`** (even speed), not `getPoint` (bunches up where points are close).
- **Damp everything** the camera reads: position, look target and FOV. Use `MathUtils.damp(current, target,
  lambda, dt)` with lambda 3-6. Lerping with a fixed `0.1` per frame runs twice as fast at 120 Hz.
- **Idle life:** add a tiny breathing drift so a held frame is never fully frozen, e.g.
  `pos.y += Math.sin(time * 0.0006) * 0.01`.
- For user orbit, use `OrbitControls` with `enableDamping = true`, `dampingFactor = 0.05`,
  `enablePan = false`, clamped `minPolarAngle`/`maxPolarAngle`, `minDistance`/`maxDistance`, and
  `controls.update()` every frame.
- Debug the path by drawing it: `new THREE.Line(new THREE.BufferGeometry().setFromPoints(path.getSpacedPoints(100)), ...)`.

### 5. Depth of field (BokehPass)
```js
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { BokehPass } from 'three/addons/postprocessing/BokehPass.js';
import { OutputPass } from 'three/addons/postprocessing/OutputPass.js';

const composer = new EffectComposer(renderer);
composer.addPass(new RenderPass(scene, camera));
const bokeh = new BokehPass(scene, camera, { focus: 3.4, aperture: 0.0025, maxblur: 0.008 });
composer.addPass(bokeh);
composer.addPass(new OutputPass());              // tone mapping and sRGB at the end of the chain
// each frame: keep focus on the hero
bokeh.uniforms.focus.value = camera.position.distanceTo(heroFocusPoint);
```
- `focus` is the distance to the sharp plane in world units. Update it from the hero every frame, or it drifts as
  the camera moves.
- At a 1-unit hero scale, start `aperture` at 0.001-0.004 and `maxblur` at 0.005-0.01. More than that smears the
  hero's own edges.
- BokehPass renders a depth pass, so it costs a full extra scene render. Turn it **off on mobile tiers**, or fake
  it with a pre-blurred background plane.
- A cheap alternative is to put the background on a separate plane with a blurred texture (or CSS blur behind a
  transparent canvas) and keep only the hero in 3D.

### 6. Avoid near-plane clipping and intersections
- Use **near 0.05-0.1 and far 20-50** at a 1-unit hero scale. Too small a near value (0.0001) with a huge far value
  causes z-fighting. Too large a near value slices into close-ups.
- **Guard every path point:** the camera must stay outside the hero's bounding sphere plus a margin.
```js
const minDist = heroSphere.radius + camera.near + 0.15;
for (const p of path.getSpacedPoints(200)) {
  if (p.distanceTo(heroSphere.center) < minDist) console.warn('camera path clips hero at', p);
}
```
- At runtime, clamp `camera.position` onto the sphere surface if a damped overshoot pushes it inside.
- A camera **inside** a transmissive mesh renders garbage. For macro shots, use a longer lens from further away
  rather than moving the camera close.

## Common mistakes and fixes
- **Default 75° FOV.** Fisheye product, stretched edges. Fix: `setFocalLength(50-85)`.
- **Bottle cropped on phones.** The distance only fits the vertical FOV. Fix: `fitDistance` using
  min(vFov, hFov), and re-compose for portrait.
- **Object moved sideways to make room for text, so the perspective skews.** Fix: lens shift with `setViewOffset`.
- **Robotic camera.** Linear tween, constant speed, abrupt stop. Fix: easeInOut progress plus `damp` on position
  and target.
- **Jerky speed along the path.** `getPoint` with uneven control points. Fix: `getPointAt`, and centripetal
  Catmull-Rom.
- **Camera snaps its look direction.** `lookAt` jumps to a new target. Fix: damp the look target too.
- **Smoothing differs at 60 Hz vs 120 Hz.** Fixed-factor lerp per frame. Fix: `MathUtils.damp(..., dt)`.
- **The label blurs out.** DOF focus is static while the camera moves. Fix: update `focus` from the hero distance
  each frame.
- **DOF tanks mobile fps.** Fix: disable BokehPass on the low tier and use a blurred backdrop plane.
- **The camera passes through the cap.** The path ignores bounding spheres. Fix: run the path guard script, and
  clamp at runtime.
- **Stretched render after resize.** `aspect` or `updateProjectionMatrix` was missed. Fix: a ResizeObserver calling
  `frame()`.

## Checklist
- [ ] Focal length is chosen deliberately (35-85 mm equivalent) and differs for portrait vs landscape
- [ ] The hero fits both axes at all aspect ratios (test 390x844, 768x1024, 1440x900, 2560x1080)
- [ ] Composition uses lens shift (`setViewOffset`), with the hero on a third and room for copy
- [ ] Camera path is a centripetal CatmullRomCurve3 sampled with `getPointAt` and eased progress
- [ ] Position, look target and FOV are all damped with `dt`; idle drift so frames never freeze
- [ ] The path guard passes; the camera never enters a bounding sphere; near/far are sane
- [ ] DOF focus tracks the hero; DOF is disabled on the mobile tier
- [ ] ResizeObserver re-frames, re-fits and updates the projection matrix
