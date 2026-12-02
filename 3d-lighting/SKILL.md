---
name: 3d-lighting
description: Use when a three.js scene looks flat, evenly lit, washed out, too dark, or "like a default viewer", or when shadows are missing, blocky, acne-striped or detached. Triggers - "studio lighting three.js", "make it look like a product shot", "key fill rim light", "three-point lighting", "HDRI too bright / too dim", "environmentIntensity", "shadows look bad", "shadow acne", "peter-panning", "PCFSoftShadowMap", "tone mapping", "ACES vs AgX", "exposure", "warm and cool light", "lighting is slow on mobile".
---

# 3D lighting: from flat to studio

Episode 3 of "Hey Claude, make me a 3D website". Demo: the NOIR 09 bottle goes from one `AmbientLight` (flat,
shapeless) to a dark studio: a warm key carving the shoulder, a cool rim tracing the glass edge, a soft contact
shadow grounding it, and highlights that roll off instead of clipping.

## Quality bar
- **Shape comes from contrast.** One side of the object is clearly brighter. If every face has the same
  brightness, the lighting has failed.
- **The silhouette separates from the background.** A rim or edge light draws the outline. A dark product on a
  dark background must never merge into it.
- **Grounded.** A soft contact shadow sits under the object. No floating, no hard-edged CG shadow.
- **No clipped whites.** Highlights roll off through tone mapping, and the label stays readable.
- **Warm against cool.** The key and rim differ in colour temperature, which creates depth with no extra geometry.
- The background never competes. The hero is the brightest, highest-contrast thing in the frame.

## Recipe

### 1. Tone mapping and exposure (set this first; it changes how every light value reads)
```js
renderer.outputColorSpace = THREE.SRGBColorSpace;
renderer.toneMapping = THREE.AgXToneMapping;      // r153+. Hue-preserving and filmic; great for dark scenes
// renderer.toneMapping = THREE.ACESFilmicToneMapping; // punchier contrast, but shifts saturated hues
// renderer.toneMapping = THREE.NeutralToneMapping;    // r162+, for brand-accurate colour (packshots)
renderer.toneMappingExposure = 1.0;               // tune 0.6-1.4 globally instead of scaling every light
```
- Choose **ACES** for drama: deep blacks and contrast. It desaturates and shifts bright saturated colours.
- Choose **AgX** for natural highlight roll-off with accurate hue. It's softer, so add contrast in grading.
- Choose **Neutral** when the brand colour must match a hex exactly.
- Pick one, and then tune all lights against it. Switching tone mappers late means re-lighting everything.

### 2. Environment as the base fill
```js
scene.environment = pmrem.fromScene(new RoomEnvironment(), 0.04).texture; // see 3d-materials
scene.environmentIntensity = 0.35;     // r163+. Low: the env gives reflections, the lights give shape
scene.environmentRotation.y = 1.2;     // r162+. Turn it until the window reflection lands on the shoulder
```
Most "flat" scenes have the environment too strong (1.0 or higher) and no directional contrast. Drop the env to
0.2-0.5, then add the key.

### 3. Key, fill and rim (physically based, r155+ units)
With the hero normalised to 1 unit tall (see 3d-scene-models), lights sit 2-5 units away.
```js
// KEY: warm, strong, 30-45 deg off camera axis, above. The only shadow caster.
const key = new THREE.SpotLight(0xffd2a1, 60, 0, Math.PI / 7, 0.6, 2); // color, intensity(cd), distance, angle, penumbra, decay
key.position.set(2.5, 3.0, 2.0);
key.target.position.set(0, 0.5, 0);
key.castShadow = true;
scene.add(key, key.target);

// FILL: neutral, soft, opposite side, 1/4 to 1/8 of the key. No shadows.
const fill = new THREE.DirectionalLight(0xf1f1f1, 0.4);
fill.position.set(-3, 1.5, 2);

// RIM: cool, behind and to the side, outlines the silhouette (key for glass edges).
const rim = new THREE.SpotLight(0xa9c8ff, 80, 0, Math.PI / 8, 0.8, 2);
rim.position.set(-1.5, 2.2, -2.8);
rim.target.position.set(0, 0.6, 0);
scene.add(fill, rim, rim.target);
```
- With `decay = 2` (physically correct), received light falls off as intensity / distance². A spot at 3 units
  needs roughly 9 times the intensity of one at 1 unit, so it's normal for SpotLight and PointLight values to be in
  the tens.
- **Ratio, not absolute value.** Aim for key : fill of roughly 4:1 to 8:1 for drama, or 2:1 for a soft beauty shot.
  Tune with exposure.
- **RectAreaLight** gives the best long softbox highlight on glass and metal. It has no shadows and only works with
  Standard/Physical materials. It needs a one-time
  `RectAreaLightUniformsLib.init()` from `three/addons/lights/RectAreaLightUniformsLib.js`.
- Glass is lit mostly by **what it reflects and refracts**. Put a bright strip (an emissive plane or RectAreaLight)
  behind and to the side of the bottle so the glass edges catch a clean vertical highlight.

### 4. Colour temperature contrast
| Kelvin (approx.) | Hex | Use |
|---|---|---|
| 2700-3200 K | `#ffb46b` / `#ffc58f` | Candle, tungsten, intimate warm key |
| 4000-4500 K | `#ffd2a1` / `#ffdcb4` | Premium warm key (the NOIR 09 default) |
| 5500-6500 K | `#fff4e8` / `#ffffff` | Neutral fill, packshot |
| 8000-10000 K | `#d4e2ff` / `#a9c8ff` | Cool rim, moonlight, "night" edge |

Warm key with a cool rim (or the reverse) is the cheapest way to get depth. Keep the background slightly cool or
neutral so the warm-lit hero comes forward. Avoid saturated RGB lights (pure `#ff0000`) unless it's a deliberate
club or neon look.

### 5. Shadows: soft, tight and acne-free
```js
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;   // if your release deprecates it: PCFShadowMap + shadow.radius, or VSMShadowMap

key.shadow.mapSize.set(2048, 2048);      // 1024 on mobile tiers
key.shadow.camera.near = 1;              // tight near/far = better depth precision
key.shadow.camera.far = 8;
key.shadow.bias = -0.0005;               // fixes striped "acne" on lit faces
key.shadow.normalBias = 0.02;            // fixes acne on curved surfaces; too high = shadow detaches ("peter-panning")
key.shadow.radius = 4;                   // softness (PCF/VSM)

// DirectionalLight: fit the ortho shadow camera to the hero's bounding sphere, not the whole world
const r = heroSphere.radius * 1.2;
Object.assign(sun.shadow.camera, { left: -r, right: r, top: r, bottom: -r });
sun.shadow.camera.updateProjectionMatrix();
// debug: scene.add(new THREE.CameraHelper(sun.shadow.camera));
```
**Contact shadow on a ShadowMaterial floor:**
```js
const floor = new THREE.Mesh(new THREE.PlaneGeometry(10, 10), new THREE.ShadowMaterial({ opacity: 0.35 }));
floor.rotation.x = -Math.PI / 2;
floor.receiveShadow = true;               // shows only the shadow, keeps your CSS/gradient background
scene.add(floor);
```
- If the hero is static, render the shadow once: `renderer.shadowMap.autoUpdate = false;` then set
  `renderer.shadowMap.needsUpdate = true` whenever something moves. For a scroll-only rotation, a baked
  blob texture under the bottle is cheaper still.
- Glass casts a solid black shadow by default, which looks wrong. Lower the floor's `opacity` and keep the
  shadow soft, or use a baked soft gradient shadow texture instead of a real shadow for transmissive heroes.
- Only the key casts shadows. Every shadow-casting light renders the scene again.

### 6. Performance cost (budget it)
| Item | Cost | Guidance |
|---|---|---|
| Environment (PMREM) | Built once, then near-free | Always on |
| Directional / Hemisphere light | Low | Fine |
| Spot / Point light | Low to medium per light, per fragment | 3-4 lights max on the hero |
| RectAreaLight | Medium (LTC lookup) | 1-2 max |
| Shadow-casting light | **An extra scene render each** (Point = 6 renders) | 1 caster. Never shadowing PointLights on mobile |
| `shadow.mapSize` 4096 | 64 MB-class memory, slow on mobile | 2048 desktop, 1024 mobile |
| Transmission | An extra opaque render target | See 3d-materials |

Changing the **number** of lights or toggling `castShadow` at runtime recompiles every material, which causes a
hitch. Create all lights up front and animate their `intensity` (0 is fine) instead.

## Common mistakes and fixes
- **Flat look.** AmbientLight or a strong env with no directional light. Fix: env at 0.2-0.5 plus a key with a
  4:1 or higher ratio.
- **The dark product disappears into the background.** There's no rim. Fix: a cool rim spot behind the object, or
  a bright strip for glass.
- **Blown highlights or an unreadable label.** No tone mapping, or exposure too high. Fix: AgX or ACES, and
  exposure down.
- **Lights from an old tutorial are far too bright or too dim.** That code predates physical units (pre-r155).
  Fix: re-tune with decay=2 and intensities in the tens for spots.
- **Striped shadow acne.** Fix: `bias` -0.0001 to -0.001 and `normalBias` 0.01-0.05.
- **The shadow detaches from the object.** The bias is too large. Fix: reduce `normalBias`.
- **Blocky shadow.** The shadow camera is huge. Fix: fit `left/right/top/bottom` to the hero sphere and check it
  with a CameraHelper.
- **Black shadow under glass.** Fix: a softer, lighter ShadowMaterial, or a baked gradient blob.
- **A hitch when a light toggles.** It's a shader recompile. Fix: keep the light count constant and animate
  intensity.
- **Every light is white.** Fix: a warm key (~4000 K) against a cool rim (~9000 K).
- **Shadows re-render every frame on a static scene.** Fix: `shadowMap.autoUpdate = false`, and update on change.

## Checklist
- [ ] A tone mapper was chosen first, and exposure is tuned globally
- [ ] Env intensity is 0.2-0.5, rotated so reflections land on the form
- [ ] Key, fill and rim are present, with key:fill ≥ 3:1, and the rim visibly outlines the silhouette
- [ ] Warm key and cool rim (or deliberate reverse)
- [ ] Exactly one shadow caster, with a fitted shadow camera, no acne and no peter-panning
- [ ] A contact shadow grounds the hero; glass doesn't drop a solid black shadow
- [ ] Light count is constant at runtime (animate intensity, don't add or remove lights)
- [ ] Mobile tier: mapSize 1024, rim and fill without shadows, frame time still under 16 ms
