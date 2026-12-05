---
name: 3d-materials
description: Use when a three.js object needs to look like a real material (glass, chrome, brushed metal) instead of flat plastic, or when a physical material renders black, grey or washed out. Triggers - "make it glass", "real glass bottle", "transmission", "MeshPhysicalMaterial", "thickness / ior / attenuation", "chrome", "brushed metal", "anisotropy", "glass looks black", "metal looks black", "environment map", "RoomEnvironment", "PMREMGenerator", "HDRI", "Poly Haven HDR", "RGBELoader / HDRLoader", "tone mapping", "ACESFilmic / AgX", "colours look washed out", "glass is slow on mobile".
---

# 3D materials: real glass, real chrome

Part 3 of "Hey Claude, make me a 3D website" (comment MATERIAL). One skill: physically based materials in three.js.
Glass that transmits light, has thickness and can be frosted; chrome and brushed metal; and a room for them to
reflect.

## Quality bar
- Glass and metal **always have an environment** to reflect. No env map, no material.
- Glass **shows what is behind it**, bent slightly by its thickness, never a flat see-through cut-out.
- Metal is **metalness 1**, and its look comes from roughness (mirror chrome vs. satin vs. brushed), not from
  its base colour.
- Colour is managed: **sRGB output + one tone mapper**, set once on the renderer.
- It still runs on a phone. The transmission pass is a deliberate choice, with a fallback.

## Quick start (3 steps)
1. **Give it a room.** Set `scene.environment` from `RoomEnvironment` through `PMREMGenerator`, or from a CC0
   Poly Haven HDRI (§1 Environment).
2. **Set up the renderer.** sRGB output, ACESFilmic or AgX tone mapping, exposure around 1 (§2 Renderer).
3. **Swap the materials.** `MeshPhysicalMaterial` with `transmission` for glass (§3), `metalness: 1` plus
   `roughness` / `anisotropy` for chrome and brushed metal (§4). Then run the pitfalls list (§ Common mistakes).

## Recipe

### 1. Environment: something to reflect
Physical materials get most of their look from the environment. Pick one:

**A. RoomEnvironment (no download, good default)**
```js
import { RoomEnvironment } from 'three/addons/environments/RoomEnvironment.js';

const pmrem = new THREE.PMREMGenerator(renderer);
scene.environment = pmrem.fromScene(new RoomEnvironment(), 0.04).texture;  // 0.04 = slight blur
// scene.background stays your brand colour; the env only lights and reflects.
```

**B. A CC0 HDRI from Poly Haven**
```js
import { RGBELoader } from 'three/addons/loaders/RGBELoader.js';  // newer three.js: HDRLoader, same usage

const hdr = await new RGBELoader().loadAsync('/env/studio_small_09_1k.hdr');
hdr.mapping = THREE.EquirectangularReflectionMapping;
scene.environment = hdr;            // three.js prefilters it with PMREM for you
// scene.background = hdr;          // only if you want to see the HDRI itself
```
- Get HDRIs from [polyhaven.com/hdris](https://polyhaven.com/hdris) (CC0, no credit needed). Studio and indoor
  HDRIs suit products; outdoor ones tint everything with sky colour.
- Download the **1k or 2k** `.hdr` for the web. 4k+ is mostly wasted on reflections and slows first load.
- Self-host it under `public/env/`. Don't hot-link.
- Tune strength with `scene.environmentIntensity` (whole scene) or `material.envMapIntensity` (one material).
- Rotate the reflections with `scene.environmentRotation` (r162+) instead of rotating the model.

### 2. Renderer: colour space and tone mapping
```js
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.outputColorSpace = THREE.SRGBColorSpace;      // default since r152, set it anyway to be explicit
renderer.toneMapping = THREE.ACESFilmicToneMapping;    // or THREE.AgXToneMapping (r160+)
renderer.toneMappingExposure = 1.0;
```
- **ACESFilmic**: punchy contrast, but bright saturated colours shift (orange goes yellow). **AgX**: softer, keeps
  hues truer in highlights. Pick one per project and tune exposure, not material colours.
- Colour textures (`map`, `emissiveMap`) need `texture.colorSpace = THREE.SRGBColorSpace`. Data textures
  (`normalMap`, `roughnessMap`, `metalnessMap`) stay linear. GLTFLoader already does this for you.
- If you use EffectComposer, add an `OutputPass` last so tone mapping and sRGB are applied once, at the end.

### 3. Glass: MeshPhysicalMaterial with transmission
```js
const glass = new THREE.MeshPhysicalMaterial({
  color: 0xffffff,
  metalness: 0,
  roughness: 0.05,          // 0 = clear, 0.3-0.6 = frosted
  transmission: 1,          // light passes through (use this, not opacity)
  thickness: 0.3,           // in the mesh's units: how much it bends what's behind
  ior: 1.5,                 // glass ~1.5, water ~1.33, diamond ~2.4
  attenuationColor: new THREE.Color(0xffffff),  // tint picked up with depth
  attenuationDistance: Infinity,                // smaller = stronger tint
  specularIntensity: 1,     // edge/highlight strength; lower it if glass looks too "wet"
});
```
- **Transmission, not opacity.** `transparent: true, opacity: 0.3` just fades the object. `transmission`
  refracts and blurs what is behind it, and keeps highlights at full strength.
- **Thickness** is in the mesh's units. On a 1-unit-tall bottle, something like 0.2-0.5 reads as solid glass.
  `0` means a thin film: no bending.
- **Roughness** blurs what you see through it. That's frosted glass for free.
- **Tinted glass**: set `attenuationColor` (e.g. amber `0xffa040`) and an `attenuationDistance` around the
  object's size. Thicker parts get darker, like real tinted glass. Keep `color` white; tinting `color` makes it
  look painted.
- **Liquid inside glass**: give the liquid its own transmissive material with `ior: 1.33` and an attenuation
  colour. Note that transmissive objects don't see each other (see Common mistakes).
- Optional extras on the same material: `clearcoat` for a lacquer layer, `iridescence` for a soap-film sheen,
  `dispersion` (r163+) for rainbow edges. Use sparingly.

### 4. Chrome and brushed metal
```js
const chrome = new THREE.MeshPhysicalMaterial({
  color: 0xffffff,          // metal colour = reflection tint (gold ~0xffd27a, copper ~0xf0a07a)
  metalness: 1,
  roughness: 0.05,          // mirror
});

const brushed = new THREE.MeshPhysicalMaterial({
  color: 0xdddddd,
  metalness: 1,
  roughness: 0.35,          // satin
  anisotropy: 0.8,          // 0-1: stretches highlights along one direction (r153+)
  anisotropyRotation: 0,    // radians: turn the brush direction
});
```
- Metalness is basically **0 or 1**. In-between values look like dusty plastic.
- Anisotropy needs **UVs**; the brush direction follows the UV layout. On a lathe or cylinder the streaks wrap
  around it, which is what a brushed cap should do. For real brush lines, add a subtle `roughnessMap`.
- A metal reflects only the environment. A plain grey RoomEnvironment gives grey chrome. For more drama, use a
  studio HDRI with strong softboxes.

## Example: glass and chrome in a room
A single `index.html`; open it with any static server (`npx serve .`).
```html
<!doctype html>
<html><body style="margin:0;background:#111">
<script type="importmap">
{ "imports": {
  "three": "https://unpkg.com/three@0.170.0/build/three.module.js",
  "three/addons/": "https://unpkg.com/three@0.170.0/examples/jsm/"
} }
</script>
<script type="module">
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import { RoomEnvironment } from 'three/addons/environments/RoomEnvironment.js';

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.setSize(innerWidth, innerHeight);
renderer.toneMapping = THREE.AgXToneMapping;
renderer.outputColorSpace = THREE.SRGBColorSpace;
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x111111);
const pmrem = new THREE.PMREMGenerator(renderer);
scene.environment = pmrem.fromScene(new RoomEnvironment(), 0.04).texture;

const camera = new THREE.PerspectiveCamera(40, innerWidth / innerHeight, 0.1, 50);
camera.position.set(0, 1, 5);
new OrbitControls(camera, renderer.domElement);

// something behind the glass, so transmission has a scene to show
const stripes = new THREE.Mesh(
  new THREE.PlaneGeometry(6, 3),
  new THREE.MeshStandardMaterial({ color: 0xff5533 })
);
stripes.position.z = -1.5;
scene.add(stripes);

const glass = new THREE.Mesh(
  new THREE.SphereGeometry(0.8, 96, 64),
  new THREE.MeshPhysicalMaterial({ transmission: 1, thickness: 0.6, ior: 1.5, roughness: 0.05 })
);
glass.position.x = -1;

const chrome = new THREE.Mesh(
  new THREE.TorusKnotGeometry(0.5, 0.18, 200, 32),
  new THREE.MeshPhysicalMaterial({ metalness: 1, roughness: 0.05 })
);
chrome.position.x = 1.2;
scene.add(glass, chrome);

addEventListener('resize', () => {
  camera.aspect = innerWidth / innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight);
});
renderer.setAnimationLoop(() => {
  chrome.rotation.y += 0.01;
  renderer.render(scene, camera);
});
</script>
</body></html>
```
Try it: comment out the `scene.environment` line and both objects go dark. Move the orange plane away and the glass
loses most of its look.

## Common mistakes and fixes
- **Glass (or chrome) looks black or dull grey.** There's no environment. Lights alone give only small
  highlights. Fix: set `scene.environment` (§1).
- **Glass is invisible, or looks like a flat hole.** There's nothing behind it. Transmission shows the scene
  behind the object, so with an empty background there's nothing to bend. Fix: put a backdrop, floor, text or
  shapes behind it, and add a little `roughness` or attenuation so it has body.
- **Glass inside glass shows nothing.** Transmissive objects don't appear in each other's transmission. Fix:
  make the inner one (e.g. the liquid) a non-transmissive material, or accept it and fake it with colour.
- **Slow on phones.** Each frame with a transmissive object renders the scene an extra time to a texture. Fix:
  keep transmission to the hero only, cap pixel ratio at 2 (or lower on mobile), and on low-end devices fall back
  to `transparent: true, opacity` plus the env reflections. Measure on a real device.
- **Thin glass (window, screen, sheet) looks wrong.** It refracts like a solid block or loses its back face.
  Fix: set `thickness: 0`, and use `side: THREE.DoubleSide` only when you need to see both faces, because a
  double-sided transmissive mesh costs an extra pass. For closed solid shapes (bottle, sphere), keep `FrontSide`
  and set `thickness` to roughly the object's depth.
- **Colours look washed out or too dark.** Wrong colour space or tone mapping set twice. Fix: sRGB output, one
  tone mapper on the renderer (or OutputPass with a composer), colour textures marked sRGB.
- **Everything is too bright after adding an HDRI.** Fix: lower `scene.environmentIntensity` or
  `toneMappingExposure`, not every material.
- **Brushed metal shows no streaks.** The geometry has no UVs, or anisotropy is 0. Fix: check `geometry.attributes.uv`
  and set `anisotropy` above 0.5.
- **Metal looks like plastic.** Metalness is 0.5. Fix: metalness 1, and control the look with roughness.

## Checklist
- [ ] `scene.environment` is set (RoomEnvironment or a 1k-2k CC0 HDRI, self-hosted)
- [ ] Renderer uses sRGB output and exactly one tone mapper; exposure tuned
- [ ] Glass uses `transmission` (not opacity), with `thickness`, `ior` and `roughness` set on purpose
- [ ] Tint comes from `attenuationColor` / `attenuationDistance`, not from `color`
- [ ] There is something behind the glass for it to show
- [ ] Metals are `metalness: 1`; brushed metal has UVs and `anisotropy`
- [ ] Transmission is limited to the hero, with a cheaper fallback for low-end mobile
- [ ] Thin sheets use `thickness: 0`; `DoubleSide` only where needed
- [ ] Any HDRI is credited in `CREDITS.md` (optional for CC0, but handy)
