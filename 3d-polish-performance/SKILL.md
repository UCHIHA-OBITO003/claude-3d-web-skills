---
name: 3d-polish-performance
description: Use when a three.js site works but looks raw (harsh, aliased, banded, "CG") or runs slow (low fps, hot phone, long load, bad Lighthouse score), and before calling any 3D site done. Triggers - "make it look premium", "add bloom / ambient occlusion / film grain / vignette", "post-processing", "it's laggy on mobile", "60fps", "reduce draw calls", "texture too big", "compress GLB", "KTX2 / Draco / meshopt", "pixel ratio", "Lighthouse score", "performance budget", "QA the 3D site", "final check before launch".
---

# 3D polish and performance: raw to premium, and fast

Episode 6 of "Hey Claude, make me a 3D website". Demo: the NOIR 09 page gets a light finishing pass (soft bloom on
the glass highlights, a touch of grain and vignette, crisp anti-aliased edges) and then gets faster. It drops from
a 14 MB load at 40 fps on a phone to under 3 MB at a steady 60, and passes a QA sweep with contact sheets, a
frozen-frame check and a white-edge check.

## Quality bar
- **Post-processing you notice only when it's switched off.** Bloom only on true highlights, grain at the edge of
  perception, a vignette that guides the eye. If a viewer can name the effect, it's too strong.
- **Clean image:** anti-aliased edges, no colour banding in dark gradients, and no white slivers at any viewport edge.
- **A steady 60 fps** on a mid-range phone and a 5-year-old laptop. No hitches on load, resize or the first scroll.
- **A light load:** first meaningful paint is HTML; 3D arrives without layout shift; the hero payload is under
  about 3-5 MB.
- **Proven by QA, not by eye.** Contact sheets, an automated frozen and white-edge check, and real numbers in the
  report.

## Part A: Post-processing with restraint

```js
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';
import { GTAOPass } from 'three/addons/postprocessing/GTAOPass.js';
import { ShaderPass } from 'three/addons/postprocessing/ShaderPass.js';
import { OutputPass } from 'three/addons/postprocessing/OutputPass.js';

const rt = new THREE.WebGLRenderTarget(w, h, { type: THREE.HalfFloatType, samples: tier === 'high' ? 4 : 0 });
const composer = new EffectComposer(renderer, rt);      // samples: keeps MSAA, which a plain composer loses
composer.addPass(new RenderPass(scene, camera));
if (tier === 'high') composer.addPass(new GTAOPass(scene, camera, w, h));      // subtle contact AO, desktop only
composer.addPass(new UnrealBloomPass(new THREE.Vector2(w, h), 0.25, 0.4, 0.92)); // strength, radius, threshold
composer.addPass(new OutputPass());                     // tone mapping and sRGB happen here

const GrainVignette = {
  uniforms: { tDiffuse: { value: null }, uTime: { value: 0 }, uGrain: { value: 0.035 }, uVignette: { value: 0.25 } },
  vertexShader: `varying vec2 vUv; void main(){ vUv=uv; gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.); }`,
  fragmentShader: `
    uniform sampler2D tDiffuse; uniform float uTime, uGrain, uVignette; varying vec2 vUv;
    float hash(vec2 p){ return fract(sin(dot(p, vec2(12.9898,78.233)) + uTime) * 43758.5453); }
    void main(){
      vec4 c = texture2D(tDiffuse, vUv);
      c.rgb += (hash(vUv * 1000.0) - 0.5) * uGrain;                 // animated grain, also dithers banding
      float d = distance(vUv, vec2(0.5));
      c.rgb *= 1.0 - uVignette * smoothstep(0.35, 0.85, d);
      gl_FragColor = c;
    }`,
};
const grainPass = new ShaderPass(GrainVignette);       // display-space finishing, after Output
composer.addPass(grainPass);
// loop: grainPass.uniforms.uTime.value = time * 0.001; composer.render();
```
| Effect | Start at | Too much looks like |
|---|---|---|
| Bloom | strength 0.15-0.35, threshold 0.85-1.0 | A foggy, dreamy smear; the label glows |
| AO (GTAO/N8AO) | Subtle contact only, desktop | Dirty halos around the bottle |
| Grain | 0.02-0.05, animated | A noisy video call; static grain reads as a dirty screen |
| Vignette | 0.15-0.3 | A tunnel or fisheye; black corners |
| Chromatic aberration | 0 or ≤0.0015 at the edges only | A cheap "glitch" look |

- Bloom thresholds work on **pre-tone-mapped HDR** values. Push only real highlights (glass speculars, a bright
  rim) above the threshold. Don't lower the threshold until everything glows.
- Grain is also your **anti-banding** tool in dark gradients. Keep it animated; static grain looks like dust on the
  screen.
- Prefer one merged pass for grain and vignette (as above). The `postprocessing` (pmndrs) library merges effects
  automatically and ships N8AO-compatible AO, so it's the better choice when you stack 3 or more effects.
- Mobile tier: bloom at half resolution (or off), and no AO or DOF. Grain and vignette are cheap, so keep them.

## Part B: Performance

### 1. Cap DPR and choose a tier
```js
const coarse = matchMedia('(pointer: coarse)').matches;
const cores = navigator.hardwareConcurrency || 4;
const mem = navigator.deviceMemory || 4;
let tier = coarse || cores <= 4 || mem <= 4 ? 'low' : cores >= 8 ? 'high' : 'mid';

const DPR = { low: 1.25, mid: 1.5, high: 2 };
renderer.setPixelRatio(Math.min(devicePixelRatio, DPR[tier]));   // never raw devicePixelRatio (3 on phones = 9x pixels)

// Adaptive: measure the real frame time after load and step down once if it's slow
let frames = 0, acc = 0;
function sample(dt) {
  if (frames > 120) return; acc += dt; frames++;
  if (frames === 120 && acc / 120 > 1 / 50 && tier !== 'low') {
    tier = tier === 'high' ? 'mid' : 'low';
    renderer.setPixelRatio(Math.min(devicePixelRatio, DPR[tier]));
    composer.setPixelRatio?.(renderer.getPixelRatio());
    applyTier(tier);   // shadow mapSize, bloom, AO and DOF on or off
  }
}
```
| Setting | low (phones) | mid | high (desktop GPU) |
|---|---|---|---|
| Pixel ratio cap | 1.25 | 1.5 | 2 |
| Shadow mapSize | 1024 or baked blob | 2048 | 2048 |
| MSAA samples | 0 (FXAA/SMAA pass if needed) | 0-2 | 4 |
| Bloom / AO / DOF | half-res bloom / off / off | bloom / off / off | all |
| Max texture size | 1024 | 2048 | 2048 (4096 only for a hero close-up) |

### 2. Budgets (per frame and per load)
| Budget | Mobile | Desktop |
|---|---|---|
| Draw calls | ≤ 50 | ≤ 150 |
| Triangles on screen | ≤ 200k | ≤ 1M |
| Texture GPU memory | ≤ 64 MB | ≤ 256 MB |
| Hero GLB (compressed) | ≤ 3 MB | ≤ 8 MB |
| JS (three plus app, gzipped) | ≤ 250 KB before the 3D chunk | Same |
| Frame time | ≤ 16.7 ms (60 fps) | ≤ 8.3 ms where 120 Hz |

Cutting draw calls: merge static meshes (`BufferGeometryUtils.mergeGeometries`), use `InstancedMesh` for repeats,
share materials, and build texture atlases. Every unique material plus mesh pair costs at least one draw call, and
shadows and transmission multiply that.

### 3. Compress: Draco/meshopt and KTX2
```bash
npx @gltf-transform/cli inspect in.glb                         # see sizes, texture res, draw calls
npx @gltf-transform/cli optimize in.glb out.glb \
  --compress draco --texture-compress ktx2 --texture-size 2048 # meshopt: --compress meshopt
```
- **KTX2 (Basis)** stays compressed **on the GPU**. A 2048² PNG uses about 16 MB of VRAM, while KTX2 uses about
  2-4 MB. WebP and AVIF only shrink the download, not the VRAM.
- Use ETC1S (small) for colour, roughness and AO. Use UASTC (higher quality) for normal maps and for a hero label
  where artefacts show.
- Load with the KTX2Loader and DRACOLoader set-up from **3d-scene-models**, with self-hosted transcoders.
- Serve `.glb`, `.ktx2` and `.hdr` with Brotli/gzip and long cache headers. Preload the hero model with
  `<link rel="preload" href="/models/noir09.glb" as="fetch" crossorigin>`.

### 4. Measure 60 fps (stats and renderer.info)
```js
import Stats from 'three/addons/libs/stats.module.js';
const stats = new Stats(); document.body.appendChild(stats.dom);   // dev only (?debug in the URL)
renderer.info.autoReset = false;          // the composer renders several passes; count the whole frame
renderer.setAnimationLoop((t) => {
  renderer.info.reset();
  stats.begin(); composer.render(); stats.end();
  if (debug) hud.textContent = `calls ${renderer.info.render.calls} · tris ${renderer.info.render.triangles}
    · tex ${renderer.info.memory.textures} · geo ${renderer.info.memory.geometries}`;
});
```
- Test on a **real mid-range phone** (remote-debug it), plus desktop DevTools Performance with 4x CPU throttling.
  Don't trust a desktop M-series or RTX machine.
- Look for long tasks on load (shader compile, so use `compileAsync`; GLB decode, so use workers, which Draco and
  KTX2 already do) and GC sawtooth patterns (allocations in the loop: reuse `Vector3`s).
- **Stop rendering when nobody can see it:**
```js
let visible = true;
new IntersectionObserver(([e]) => { visible = e.isIntersecting; }).observe(canvas);
document.addEventListener('visibilitychange', () => { visible = !document.hidden; });
// in the loop: if (!visible) return;
```

### 5. Lighthouse
```bash
npx lighthouse https://localhost:4173 --view                  # mobile by default; also --preset=desktop
```
- Make the **hero headline real HTML text**, so it's the LCP element. Then the canvas never blocks LCP.
- **Code-split three.js:** `const { initScene } = await import('./scene.js')` after first paint, or on
  `requestIdleCallback`. Show a CSS gradient or poster where the canvas will be.
- **CLS 0:** the canvas is fixed or sized by CSS from the start. Fonts are preloaded `woff2` with
  `font-display: swap` and matched fallback metrics.
- **TBT:** shader compilation and GLB parse are the usual long tasks. Use `compileAsync`, Draco/KTX2 workers, and
  defer non-hero assets until after the first interaction or scroll.
- Lighthouse often runs WebGL on a software renderer, so its fps says nothing. Use it for load metrics and check
  fps on real devices.
- Targets: mobile Performance ≥ 80, desktop ≥ 95; LCP < 2.5 s, CLS < 0.05, TBT < 200 ms; Accessibility ≥ 95.

## Part C: The QA pass (run before you say "done")

### 1. Contact sheets: every beat, at every viewport, in one image
```js
// qa-shots.mjs: needs Playwright in the project. Run: node qa-shots.mjs http://localhost:5173
import { chromium } from 'playwright';
const url = process.argv[2];
const views = { desktop: { width: 1440, height: 900 }, mobile: { width: 390, height: 844 } };
const browser = await chromium.launch({ args: ['--enable-gpu', '--ignore-gpu-blocklist'] });
for (const [name, viewport] of Object.entries(views)) {
  const page = await browser.newPage({ viewport, deviceScaleFactor: 2, hasTouch: name === 'mobile' });
  await page.goto(url, { waitUntil: 'networkidle' });
  await page.waitForTimeout(2500);                            // loader out, shaders compiled
  const max = await page.evaluate(() => document.documentElement.scrollHeight - innerHeight);
  for (let i = 0; i <= 24; i++) {
    const y = Math.round((max * i) / 24);
    await page.evaluate((y) => (window.lenis ? window.lenis.scrollTo(y, { immediate: true }) : scrollTo(0, y)), y);
    await page.waitForTimeout(700);                           // let damping settle
    await page.screenshot({ path: `qa/${name}/s-${String(i).padStart(3, '0')}.png` }); // zero-pad = sorts in order
  }
}
await browser.close();
```
```bash
ffmpeg -y -pattern_type glob -i 'qa/desktop/s-*.png' -vf "scale=480:-1,tile=5x5:padding=4" qa/desktop-sheet.jpg
ffmpeg -y -pattern_type glob -i 'qa/mobile/s-*.png'  -vf "scale=240:-1,tile=5x5:padding=4" qa/mobile-sheet.jpg
```
Read **one sheet**, not 25 stills. Check every frame: is the hero framed and never cropped, is the copy readable
over the 3D, is anything black or missing, and does it match the reference look?

### 2. Frozen frames: nothing holds dead still
Record a scripted scroll (Playwright `recordVideo: { dir: 'qa/video' }` while stepping `lenis.scrollTo`), then:
```bash
ffmpeg -i qa/video/run.webm -vf "freezedetect=n=0.002:d=1" -f null - 2>&1 | grep freeze_
```
Every `freeze_duration` over about 1 s in the middle of the story is a dead spot. Add idle drift or a slower
transition. A deliberate end-card hold is fine, but call it out in the report.

### 3. White edges and slivers
Cheap scan: average the outer 2 px of every screenshot. A bright edge on a dark site is almost always a sliver.
If your hero deliberately touches the edge, compare against the strip 6-14 px inside instead.
```bash
for f in qa/*/s-*.png; do
  ffmpeg -v error -i "$f" -vf "crop=iw:2:0:0,scale=1:1,format=gray" -f rawvideo - | od -An -tu1 | \
    awk -v f="$f" '$1>200{print "BRIGHT TOP EDGE", f}'
done   # repeat with crop=iw:2:0:ih-2 / 2:ih:0:0 / 2:ih:iw-2:0 for bottom, left, right
```
Usual causes and fixes:
- A canvas at `100vw` that includes the scrollbar. Use `inset: 0` / `width: 100%` and `overflow-x: clip` on the body.
- The body margin, or a body background that differs from the clear colour. Use `margin: 0` and the same colour
  token.
- The renderer not resized on a container resize. Use a ResizeObserver with `setSize(w, h, false)`.
- Overscroll or rubber-band on iOS, or the address bar revealing the page behind. Use `overscroll-behavior: none`
  and an `lvh` canvas.
- A CSS overlay (grain) using `mix-blend-mode` or filters on transformed elements, which flickers or shows seams. Put
  grain in the shader pass.

## Common mistakes and fixes
- **Edges got jaggy after adding post.** The composer dropped MSAA. Fix: a render target with `samples: 4`, or an
  SMAA/FXAA pass on low tiers.
- **Everything glows.** The bloom threshold is too low. Fix: threshold 0.85 or higher, and push only real
  highlights into HDR.
- **Banding in the dark gradient background.** Fix: animated grain (dither), a HalfFloat render target, and no
  8-bit gradient textures.
- **The phone is hot and runs at 30 fps.** DPR 3 and the full post stack. Fix: DPR cap, tiers, and an adaptive
  step-down.
- **14 MB load.** PNG textures at 4k and uncompressed geometry. Fix: `gltf-transform optimize` with Draco and KTX2
  at 2048.
- **VRAM blowout on iOS (the tab reloads).** Large PNG/JPG textures decode to raw RGBA. Fix: KTX2, and a 1024 cap on
  low tier.
- **300 draw calls.** Every bolt is its own mesh. Fix: merge static meshes, instance repeats, share materials.
- **GC stutters every few seconds.** `new Vector3()` in the loop. Fix: hoist and reuse temporaries.
- **Battery drains in a background tab.** The loop runs while hidden. Fix: IntersectionObserver and
  visibilitychange gating.
- **Lighthouse LCP is slow.** LCP waits for the canvas or a webfont hero. Fix: an HTML headline, preloaded font, and
  the 3D chunk deferred.
- **"Looks fine" with no evidence.** Fix: contact sheets, freezedetect and the edge scan, with numbers in the
  report.

## Final checklist
- [ ] Bloom, grain and vignette are within the start ranges; AO and DOF only on the high tier; MSAA kept through the composer
- [ ] DPR is capped per tier; adaptive step-down was tested by throttling
- [ ] Draw calls, triangles and texture memory are within budget (`renderer.info` screenshot in the report)
- [ ] GLB is Draco/meshopt-compressed; textures are KTX2; decoders are self-hosted; assets are cached and compressed
- [ ] 60 fps on a real mid-range phone across the full scroll; no load or first-scroll hitch
- [ ] Render loop pauses when hidden or offscreen
- [ ] Lighthouse mobile ≥ 80 / desktop ≥ 95, CLS < 0.05, HTML headline is the LCP
- [ ] Desktop and mobile contact sheets reviewed: framing, legibility, no black or missing frames
- [ ] freezedetect shows no mid-story dead spots over 1 s
- [ ] Edge scan is clean at both viewports; no overscroll flash on iOS
- [ ] Reduced-motion version reviewed too (see 3d-scroll-motion)
