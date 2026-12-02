---
name: 3d-materials
description: Use when three.js objects look flat, grey, plastic, black or "CG", or when building glass, liquid, metal or printed labels. Triggers - "make it look real", "PBR materials", "glass material three.js", "transmission / thickness / ior", "MeshPhysicalMaterial vs MeshStandardMaterial", "metal looks black", "textures look washed out / too dark", "colorSpace", "environment map", "PMREM", "RoomEnvironment", "HDRI", "label on a bottle", "CanvasTexture".
---

# 3D materials: from flat grey to PBR

Episode 2 of "Hey Claude, make me a 3D website". Demo: the NOIR 09 bottle goes from `MeshBasicMaterial` grey to
real glass with amber liquid inside, a brushed-metal cap and a crisp printed label.

## Quality bar
- Every surface answers the question **"what is this made of?"** at a glance: glass refracts, metal reflects the
  room, and paper is matte.
- An environment map is **always** present. PBR with no environment looks dead, and metal renders black.
- Colour textures look the same as they do in Photoshop or Figma, not washed out or crushed.
- Glass shows the background **bent** through it, with a bright specular edge. A transparent grey with
  `opacity: 0.3` doesn't count.
- The label is sharp at retina scale and sits **on** the glass (no z-fighting, no floating).

## Recipe

### 1. Renderer defaults (r160+)
```js
const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: false });
renderer.outputColorSpace = THREE.SRGBColorSpace;   // default since r152, set it explicitly anyway
renderer.toneMapping = THREE.ACESFilmicToneMapping; // or AgXToneMapping; see 3d-lighting
renderer.toneMappingExposure = 1.0;
```

### 2. Environment first (the single biggest upgrade)
```js
import { RoomEnvironment } from 'three/addons/environments/RoomEnvironment.js';

const pmrem = new THREE.PMREMGenerator(renderer);
scene.environment = pmrem.fromScene(new RoomEnvironment(), 0.04).texture; // procedural studio, ~0 KB
scene.environmentIntensity = 1.0;   // r163+: global env strength without touching lights
```
For a real HDRI (a better studio look, with characteristic reflections):
```js
import { RGBELoader } from 'three/addons/loaders/RGBELoader.js'; // renamed HDRLoader in newer releases
const hdr = await new RGBELoader().loadAsync('/env/studio_small_09_1k.hdr');
hdr.mapping = THREE.EquirectangularReflectionMapping;
scene.environment = hdr;                // three PMREMs it internally
scene.environmentRotation.y = Math.PI * 0.3;   // r162+: rotate to place the key reflection
```
- 1k HDRIs are enough for reflections (2k at most). Studio HDRIs (softboxes) suit products. Outdoor HDRIs add
  blue and green casts.
- Use `scene.background` only if you want the HDRI visible. Product sites usually keep a flat or gradient
  background and use the HDRI just for lighting.

### 3. Pick the material class
| Need | Use | Why |
|---|---|---|
| Matte paper, plastic, stone, most metals | `MeshStandardMaterial` | Cheaper; metalness/roughness covers it |
| Glass, liquid, gems | `MeshPhysicalMaterial` + `transmission` | Real refraction via a transmission pass |
| Car paint, lacquer, varnished wood | `MeshPhysicalMaterial` + `clearcoat` | Second specular layer |
| Fabric, velvet | `MeshPhysicalMaterial` + `sheen` | Soft rim at grazing angles |
| Soap film, oil, holographic foil | `MeshPhysicalMaterial` + `iridescence` | Thin-film colour |
| UI overlay, unlit sprite | `MeshBasicMaterial` | No lighting cost |

Physical features cost extra. Enable only what the surface really has.

### 4. Glass (transmission, thickness, ior)
```js
const glassMaterial = new THREE.MeshPhysicalMaterial({
  color: 0xffffff,
  metalness: 0,
  roughness: 0.04,          // 0 = perfectly sharp; 0.05-0.15 = slightly frosted refraction
  transmission: 1,          // light passes through (do NOT use opacity for glass)
  thickness: 0.35,          // in world units, roughly the wall-to-wall depth; drives refraction strength
  ior: 1.5,                 // glass 1.5, water 1.33, crystal 1.6-1.7, diamond 2.42
  specularIntensity: 1,
  envMapIntensity: 1.2,
  side: THREE.FrontSide,
});
const liquidMaterial = new THREE.MeshPhysicalMaterial({
  color: 0xffffff, transmission: 1, roughness: 0.1, thickness: 0.6, ior: 1.36,
  attenuationColor: new THREE.Color('#c77a1e'),   // the perfume colour comes from absorption, not .color
  attenuationDistance: 0.45,                      // smaller = deeper tint
});
```
- Transmission only refracts what's **behind** the object: opaque meshes, the background, and the env. Put
  something behind the glass (a gradient plane, a backdrop, soft shapes). Glass in front of a flat colour looks
  like nothing.
- The tint comes from `attenuationColor` and `attenuationDistance`. Setting `color` to amber looks like painted
  plastic.
- Transmissive objects don't see each other. The liquid shows through the glass because three renders opaque
  objects first, then each transmissive mesh samples a buffer of the opaque objects. For nested glass,
  accept the approximation or give the inner liquid a slightly lower `transmission` and a real `color`.
- `side: DoubleSide` on glass doubles the cost and often looks muddy. FrontSide plus a good `thickness` is the
  standard look.

### 5. Metal and roughness
```js
const capMaterial = new THREE.MeshStandardMaterial({
  color: 0x1a1a1a, metalness: 1, roughness: 0.32,      // brushed black chrome
});
const goldMaterial = new THREE.MeshStandardMaterial({ color: 0xd4a64a, metalness: 1, roughness: 0.22 });
```
- Metalness is close to binary in reality: **0 or 1**. Values like 0.5 read as dirty plastic.
- For metal, `color` is the reflection tint (gold ≈ `#d4a64a`, copper ≈ `#b87333`, steel ≈ `#c8c8c8`).
- Roughness does the work. Mirror metal is 0.05-0.15, brushed is 0.25-0.4, satin is 0.4-0.6, and plastic is 0.4-0.7.
- Pure 0 roughness on a curved hero object gives harsh pinpoint highlights. 0.04 or more reads as premium.
- For brushed or anisotropic metal (r159+), use `MeshPhysicalMaterial({ anisotropy: 0.6, anisotropyRotation })`.

### 6. Texture colour space (the washed-out bug)
Only textures that hold **colour you see** are sRGB. Everything else is data and stays linear.
```js
const tl = new THREE.TextureLoader();
const albedo   = tl.load('/tex/paper_albedo.jpg');   albedo.colorSpace = THREE.SRGBColorSpace;
const emissive = tl.load('/tex/glow.jpg');           emissive.colorSpace = THREE.SRGBColorSpace;
const normal   = tl.load('/tex/paper_normal.png');   // leave as NoColorSpace (default)
const orm      = tl.load('/tex/paper_orm.png');      // roughness/metalness/AO: linear data
for (const t of [albedo, emissive, normal, orm]) t.flipY = false; // only if the map was authored for glTF UVs
```
- SRGB applies to `map`, `emissiveMap`, `sheenColorMap`, `specularColorMap`, `CanvasTexture` labels and video
  textures.
- Linear applies to `normalMap`, `roughnessMap`, `metalnessMap`, `aoMap`, `displacementMap`, `alphaMap` and
  `transmissionMap`.
- GLTFLoader already does this correctly. Only hand-loaded textures need it.

### 7. Labels via CanvasTexture
Draw the label in 2D and wrap it on a slightly larger lathe band (or a curved plane) just outside the glass:
```js
function makeLabelTexture(renderer) {
  const c = document.createElement('canvas');
  c.width = 2048; c.height = 1024;                    // power of two, enough for retina close-ups
  const g = c.getContext('2d');
  g.fillStyle = '#f3efe7'; g.fillRect(0, 0, c.width, c.height);
  g.fillStyle = '#111';
  g.textAlign = 'center'; g.textBaseline = 'middle';
  g.font = '600 260px "Your Display Font", serif';    // await document.fonts.load(...) before drawing
  g.fillText('NOIR 09', c.width / 2, c.height * 0.45);
  g.font = '400 64px "Your Mono", monospace';
  g.fillText('EAU DE PARFUM · 50 ML', c.width / 2, c.height * 0.72);
  const tex = new THREE.CanvasTexture(c);
  tex.colorSpace = THREE.SRGBColorSpace;
  tex.anisotropy = renderer.capabilities.getMaxAnisotropy();
  return tex;
}
await document.fonts.load('600 260px "Your Display Font"');
const label = new THREE.Mesh(
  new THREE.CylinderGeometry(0.352, 0.352, 0.3, 96, 1, true, -0.9, 1.8), // open, partial arc on the front
  new THREE.MeshStandardMaterial({ map: makeLabelTexture(renderer), roughness: 0.55, metalness: 0 }),
);
label.position.y = 0.35;
```
- Make the label radius 0.002-0.005 larger than the glass surface. Use `polygonOffset` if it still flickers.
- Load fonts **before** drawing. Otherwise the canvas bakes in a fallback font forever.
- If you change the canvas later, set `tex.needsUpdate = true` once, not every frame.
- For a printed-on-glass look, use a transparent canvas background, `transparent: true` and `alphaTest: 0.5`.

## Common mistakes and fixes
- **Metal is black.** There's no environment. Fix: `scene.environment = pmrem.fromScene(new RoomEnvironment()).texture`.
- **Glass looks like grey plastic.** It uses `opacity`/`transparent`. Fix: `transmission: 1`, `thickness`, `ior`,
  and something behind it.
- **The glass tint looks painted.** The colour is set via `color`. Fix: use `attenuationColor` and
  `attenuationDistance`.
- **Textures look washed out.** The colour map is linear. Fix: `map.colorSpace = SRGBColorSpace`.
- **Bumps look inverted or lighting looks wrong.** The normal or roughness map was marked sRGB. Fix: leave data
  maps linear.
- **Everything looks plastic.** Mid metalness (0.3-0.7) is applied everywhere. Fix: use 0 or 1, and vary roughness
  instead.
- **Blurry label.** The canvas is too small and there's no anisotropy. Fix: use a 2048 canvas and max anisotropy.
- **The label has the wrong font.** It was drawn before the font loaded. Fix: `await document.fonts.load()`.
- **The label z-fights with the glass.** Same radius. Fix: a slightly larger radius, or `polygonOffset`.
- **The HDRI shows a blue cast on a black product.** It's an outdoor HDRI. Fix: use a studio HDRI or
  RoomEnvironment, and lower `environmentIntensity`.
- **The PMREM is rebuilt every frame.** `fromScene` is in the loop. Fix: build it once, and dispose of the
  generator and old textures.
- **Ten physical features on every mesh.** Fix: use Standard for anything that isn't glass, clearcoat, sheen or iridescence.

## Checklist
- [ ] `scene.environment` is set (RoomEnvironment or a 1k studio HDRI), with intensity tuned
- [ ] Glass uses transmission, thickness and ior (no opacity), with a backdrop behind it to refract
- [ ] Liquid colour comes from attenuation, not `color`
- [ ] Metalness is 0 or 1 everywhere; roughness is chosen per surface
- [ ] Only colour maps are sRGB; data maps are linear
- [ ] The label is drawn after fonts load, uses a 2048 canvas, and has no z-fighting
- [ ] Physical-only features are used only where the surface needs them
- [ ] Compared side by side against a real product photo at the same angle
