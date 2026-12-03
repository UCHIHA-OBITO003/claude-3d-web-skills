---
name: 3d-scene-models
description: Use when a three.js scene still shows a placeholder (grey box, sphere, torus) and needs a real hero model, or when loading, sizing, centring or cleaning up a GLB/glTF goes wrong. Triggers - "load my GLB", "add a 3D model", "replace the cube with a bottle", "model is tiny / huge / off-centre / invisible", "Draco / meshopt / KTX2 loader", "loading screen for three.js", "no model yet, make one procedurally", "LatheGeometry bottle", "memory leak when I change page", "dispose three.js scene", "where can I get free 3D models", "Sketchfab / Poly Haven / CC0 models".
---

# 3D scene models: from grey box to a real hero object

Part 2 of "Hey Claude, make me a 3D website" (comment MODEL). Demo: the NOIR 09 perfume site, where a grey `BoxGeometry`
becomes a glass bottle with a cap and a label, with a loader in front and clean teardown behind.

## Quality bar
- The hero object is a **real silhouette** (a GLB or a believable procedural shape), never a primitive.
- It sits at a **known origin and size**: its base is on y = 0, it is centred on x/z, and it has a known height.
  Camera, lights and shadows are tuned against that height.
- First paint shows a **branded loader**, not a blank canvas. The loader only leaves once the model is loaded
  **and its shaders are compiled**, so the first visible frame doesn't hitch.
- **No asset? Still ship.** A procedural fallback (LatheGeometry) looks intentional, not broken.
- Leaving the page frees GPU memory. You can confirm it: `renderer.info.memory` goes back to roughly zero.

## Quick start (3 steps)
1. **Real model, not a primitive.** Load a GLB with `GLTFLoader` + Draco/meshopt (§2 Loaders), or fall back to a
   procedural `LatheGeometry` bottle when there's no asset yet (§6 Procedural fallback).
2. **Fix scale and origin, then compress.** Run every import through `normalise()` so it's centred, floor-based
   and a known height (§4 Normalise), and compress the export with gltf-transform (§ Getting a GLB).
3. **Branded loader, clean dispose.** Show a loading screen that matches the canvas colour and waits for
   `renderer.compileAsync` before it hides (§3 Loading screen), then call `destroy()` on teardown so textures and
   geometries are freed (§7 Dispose).

## Recipe

### 1. Decide units once
glTF is authored in metres, so a real 12 cm bottle comes in at `0.12` units. For a product hero, normalise it to
**1 unit tall** and write the convention at the top of the scene file:
```js
// UNITS: hero normalised to 1.0 tall, base at y=0. Camera ~3-4 units away. Lights 2-5 units away.
```
Mixing a 0.12-unit model with lights placed 10 units away makes it hard to tune light decay, shadow bias and the
near plane. One convention avoids a whole family of bugs.

### 2. Loaders (r160+, ES modules)
```js
import * as THREE from 'three';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { DRACOLoader } from 'three/addons/loaders/DRACOLoader.js';
import { KTX2Loader } from 'three/addons/loaders/KTX2Loader.js';
import { MeshoptDecoder } from 'three/addons/libs/meshopt_decoder.module.js';

export function makeGLTFLoader(renderer, manager) {
  const draco = new DRACOLoader(manager).setDecoderPath('/draco/');      // copy from three/examples/jsm/libs/draco/
  const ktx2 = new KTX2Loader(manager).setTranscoderPath('/basis/').detectSupport(renderer); // libs/basis/
  return new GLTFLoader(manager)
    .setDRACOLoader(draco)
    .setKTX2Loader(ktx2)
    .setMeshoptDecoder(MeshoptDecoder);
}
```
- Self-host the decoder folders under `public/`. Hot-linking a CDN decoder is a common source of production 404s.
- Draco gives the smallest geometry but costs decode time. Meshopt decodes faster and also compresses
  animation. Either is fine; pick one per asset.

### 3. Loading screen with LoadingManager
```js
const manager = new THREE.LoadingManager();
const bar = document.querySelector('.loader__bar');
manager.onProgress = (_url, loaded, total) => { bar.style.transform = `scaleX(${loaded / total})`; };
manager.onError = (url) => console.warn('failed:', url);

const loader = makeGLTFLoader(renderer, manager);
const gltf = await loader.loadAsync('/models/noir09.glb', (e) => {
  if (e.total) bar.style.transform = `scaleX(${e.loaded / e.total})`;   // byte progress if the server sends a length
});

await renderer.compileAsync(gltf.scene, camera, scene);  // compile shaders before reveal (avoids the first-frame hitch)
document.querySelector('.loader').classList.add('is-done'); // CSS fades it out; remove from DOM on transitionend
```
- With only one GLB, `manager.onProgress` jumps straight from 0 to 1. Byte progress from `loadAsync`'s callback
  is smoother, but `e.total` is 0 when the server gzips without a Content-Length header. Animate a fake minimum
  (ease toward 0.9 and finish at 1) so the bar never stalls.
- Keep the loader's background colour the same as the scene's clear colour. Then the hand-off is a fade, not a
  flash.

### 4. Normalise: scale, centre and pivot with Box3
```js
export function normalise(object, targetHeight = 1) {
  const box = new THREE.Box3().setFromObject(object);
  const size = box.getSize(new THREE.Vector3());
  const s = targetHeight / size.y;
  object.scale.multiplyScalar(s);

  box.setFromObject(object);                          // recompute after scaling
  const center = box.getCenter(new THREE.Vector3());
  object.position.x -= center.x;
  object.position.z -= center.z;
  object.position.y -= box.min.y;                     // base on the floor

  const pivot = new THREE.Group();                    // rotate/animate the pivot, never the raw import
  pivot.add(object);
  return pivot;
}
const bottle = normalise(gltf.scene, 1);
scene.add(bottle);
```
- Animate the pivot. Exported models often carry baked transforms, and rotating the raw node spins it around the
  wrong axis.
- If the model is lying on its side, the export was Z-up. Fix it in the DCC tool and re-export rather than patching
  rotations at runtime.
- Use `box.getBoundingSphere(new THREE.Sphere())` to get the radius. The camera fit and the shadow camera both use
  it (see 3d-camera and 3d-lighting).

### 5. Tidy the imported tree
```js
bottle.traverse((o) => {
  if (!o.isMesh) return;
  o.castShadow = true;
  o.receiveShadow = true;
  if (o.material.map) o.material.map.anisotropy = renderer.capabilities.getMaxAnisotropy();
});
const cap = bottle.getObjectByName('Cap');   // name nodes in Blender; look them up by name, never by child index
```

### 6. Procedural fallback: a LatheGeometry bottle
Use this when there's no asset yet, or the GLB fails to load. Sweep a 2D profile around the Y axis:
```js
export function makeBottle() {
  const P = (x, y) => new THREE.Vector2(x, y);
  // half-profile, bottom to top. x = radius, y = height (total ~1.0)
  const body = [P(0, 0), P(0.30, 0), P(0.34, 0.02), P(0.35, 0.08), P(0.35, 0.62),
                P(0.33, 0.68), P(0.24, 0.73), P(0.12, 0.76), P(0.11, 0.80)];
  const glass = new THREE.Mesh(new THREE.LatheGeometry(body, 96), glassMaterial);

  const cap = new THREE.Mesh(new THREE.CylinderGeometry(0.13, 0.13, 0.2, 64), capMaterial);
  cap.position.y = 0.9;

  // inner liquid: same profile shrunk, stops below the shoulder
  const liquidPts = body.slice(0, 5).map((v) => P(Math.max(0, v.x - 0.03), v.y + 0.02));
  const liquid = new THREE.Mesh(new THREE.LatheGeometry(liquidPts, 96), liquidMaterial);

  const g = new THREE.Group();
  g.add(glass, liquid, cap);
  g.name = 'NOIR09-procedural';
  return g;
}

let hero;
try { hero = normalise((await loader.loadAsync('/models/noir09.glb')).scene, 1); }
catch { hero = normalise(makeBottle(), 1); }
```
- Use 64-128 radial segments for a hero object. 12 segments show facets in the reflections.
- Add a small rounded shoulder (the 0.34 and 0.33 points). Perfectly sharp corners read as CG.
- For a square bottle, use `RoundedBoxGeometry` (from `three/addons/geometries/RoundedBoxGeometry.js`) instead
  of a lathe.
- Materials for glass, liquid and cap are covered in **3d-materials**.

### 7. Dispose: free GPU memory on teardown
```js
export function disposeObject(root) {
  root.traverse((o) => {
    if (o.geometry) o.geometry.dispose();
    const mats = o.material ? (Array.isArray(o.material) ? o.material : [o.material]) : [];
    for (const m of mats) {
      for (const v of Object.values(m)) if (v && v.isTexture) v.dispose();
      m.dispose();
    }
  });
  root.removeFromParent();
}

export function destroy() {
  renderer.setAnimationLoop(null);
  disposeObject(scene);
  scene.environment?.dispose();
  pmrem?.dispose();
  composer?.dispose();
  dracoLoader.dispose();
  ktx2Loader.dispose();
  ro.disconnect();                       // ResizeObserver, scroll triggers, listeners...
  renderer.dispose();
  renderer.forceContextLoss();           // only when the canvas is going away for good
}
```
Call `destroy()` on SPA route change or component unmount. In dev, log `renderer.info.memory` (geometries,
textures) before and after. Both should drop.

## Getting a GLB
- Blender: File > Export > glTF 2.0 (.glb), with +Y Up, Apply Modifiers, and materials set to Export. Name the
  important nodes.
- Optimise offline with gltf-transform, e.g.
  `npx @gltf-transform/cli optimize in.glb out.glb --compress draco --texture-compress ktx2`.
  See **3d-polish-performance** for budgets.
- Image-to-3D AI meshes work as blockouts but rarely hold up in a hero close-up.

## Where to get free 3D models
Always check the licence on the model's own page before you download, and record every model in `CREDITS.md`
(name, author, link, licence). **CC0** = use freely, no credit needed. **CC-BY** = free, but credit the author.
Avoid **NC** (non-commercial) and **ND** (no derivatives) for client or commercial work.

| Source | What you'll find | Licence | Tip |
|---|---|---|---|
| [Sketchfab](https://sketchfab.com/search?features=downloadable&type=models) | The biggest library: props, products, characters, museum scans | Per model: CC0, CC-BY, or paid | Filter by "Downloadable" and by licence. Download the glTF/GLB format. Needs a free account. |
| [Poly Haven](https://polyhaven.com/models) | Photoscanned props with high-quality PBR textures | CC0 | Pick the glTF download at 1k or 2k textures for the web. |
| [Poly Pizza](https://poly.pizza) | Thousands of low-poly models | CC0 or CC-BY (shown per model) | Good for stylised, playful scenes. |
| [Quaternius](https://quaternius.com) | Low-poly packs, including rigged and animated characters | CC0 | Free packs are on the site and on itch.io (choose $0). |
| [Kenney](https://kenney.nl/assets) | Game-style asset kits (space, city, furniture, characters) | CC0 | Clean, consistent style across a whole kit. |
| [Smithsonian 3D](https://3d.si.edu) | Scans of real museum objects | CC0 on many items (check each) | Great for heritage, science and history scenes. |
| [NASA 3D Resources](https://science.nasa.gov/3d-resources/) | Spacecraft, planets and rovers | Free under NASA media guidelines (no endorsement implied) | Many are heavy; decimate them before shipping. |
| [Fab](https://www.fab.com) | Epic's marketplace, with a free section and monthly free assets | Fab Standard licence (check each) | Export to GLB in Blender if it ships as FBX. |
| [Mixamo](https://www.mixamo.com) | Rigged characters and thousands of animations | Free with an Adobe account; royalty-free in projects | Download FBX, then convert to GLB in Blender. |
| [Khronos glTF Sample Assets](https://github.com/KhronosGroup/glTF-Sample-Assets) | Reference models for testing loaders and materials | Per model (listed in the repo) | Use them to check your loader, not as a hero. |

**No good match?** Build it. Use the procedural fallback above (§6), or model it in [Blender](https://www.blender.org)
(free) and export a GLB.

**After downloading:**
1. Open it in Blender or the [glTF viewer](https://gltf-viewer.donmccurdy.com) and check the scale, the up-axis and
   the textures.
2. Convert FBX/OBJ to GLB in Blender: File > Import, then File > Export > glTF 2.0.
3. Compress with gltf-transform (above). Aim for under about 2-5 MB for a hero model on the web.
4. Run it through `normalise()` (§4) and add the credit line to `CREDITS.md`.

## Common mistakes and fixes
- **The model is invisible.** It's probably 0.001 or 1000 units, or inside the camera. Fix: `normalise()` it and
  log the `Box3` size.
- **It's black.** There are no lights or environment, and PBR needs light. Fix: add `scene.environment` (see
  3d-materials).
- **It spins around a corner.** You rotated the raw import. Fix: rotate the pivot Group from `normalise()`.
- **`DRACOLoader: decoder not found` in production.** Fix: self-host `/draco/` and check the path in the network
  tab.
- **The loader vanishes, then the page freezes for 300 ms.** That's shader compilation on the first frame. Fix:
  `await renderer.compileAsync(...)` before hiding the loader.
- **The progress bar sits at 0% then jumps to 100%.** There's a single item and no Content-Length. Fix: use byte
  progress plus a faked ease.
- **The loader flashes white.** Its background doesn't match the canvas clear colour. Fix: use one shared colour
  token.
- **Faceted procedural shape.** The segment count is too low. Fix: use 96 or more segments.
- **Children found by index break after a re-export.** Fix: use `getObjectByName`.
- **Memory climbs on every route change.** Nothing was disposed. Fix: call `destroy()` and compare
  `renderer.info.memory` before and after.
- **Textures look washed out on a GLB.** That's usually fine, because GLTFLoader sets colour spaces itself. Don't
  override them by hand (see 3d-materials).

## Checklist
- [ ] Unit convention is written at the top of the scene file; the hero is normalised (base y=0, centred, known height)
- [ ] Animations target a pivot Group, not the raw import
- [ ] Draco/meshopt/KTX2 decoders are self-hosted and load in a production build
- [ ] The loader shows real or eased progress and matches the canvas background colour
- [ ] `compileAsync` runs before the loader is hidden
- [ ] The procedural fallback renders if the GLB 404s (test it by renaming the file)
- [ ] Important nodes are named, and lookups use `getObjectByName`
- [ ] `destroy()` frees geometries and textures (check `renderer.info.memory`)
- [ ] Asset licences are recorded in `CREDITS.md`
