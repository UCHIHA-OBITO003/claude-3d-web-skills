# Claude 3D Web Skills

Six Claude Code skills for building premium three.js websites. They are the companion to the reel series
**"Hey Claude, make me a 3D website"**. Each episode fixes one thing on a demo perfume site, **NOIR 09** (a
fictional brand with a glass bottle), and each skill packages that fix so Claude Code applies it in your own
project.

| # | Skill | Fixes | Covers |
|---|---|---|---|
| 1 | [`3d-scene-models`](3d-scene-models/SKILL.md) | grey box → real model | GLTFLoader + Draco/meshopt/KTX2, Box3 normalising, LoadingManager loader, LatheGeometry fallback, disposal |
| 2 | [`3d-materials`](3d-materials/SKILL.md) | flat grey → PBR | Standard vs Physical, glass transmission/thickness/ior, metal/roughness, colour spaces, PMREM/HDRI, CanvasTexture labels |
| 3 | [`3d-lighting`](3d-lighting/SKILL.md) | flat → studio | Key/fill/rim, environment intensity, soft shadows and bias, AgX/ACES + exposure, warm/cool contrast, cost |
| 4 | [`3d-camera`](3d-camera/SKILL.md) | static → cinematic | Focal length, portrait/landscape framing, eased CatmullRom paths + damping, BokehPass DOF, clipping, resize |
| 5 | [`3d-scroll-motion`](3d-scroll-motion/SKILL.md) | auto-spin → scroll story | GSAP ScrollTrigger + Lenis, scroll → state → camera, reveals, pinning, reduced motion, mobile touch |
| 6 | [`3d-polish-performance`](3d-polish-performance/SKILL.md) | raw → premium and fast | Restrained post, DPR/tiers, budgets, KTX2/Draco, stats, Lighthouse, QA (contact sheets, freezes, white edges) |

All code targets **three.js r160+** with ES modules (`three/addons/...`).

**Lead magnet (for the "comment SETUP" follow-ups):** [`SETUP-GUIDE.md`](SETUP-GUIDE.md) — a 7-section beginner
quick-start for Claude Code, and [`claude-code-setup/SKILL.md`](claude-code-setup/SKILL.md) — a tiny skill that
carries the same guide (`claude-code-setup/GUIDE.md`), walks beginners through install and first run, checks for
`CLAUDE.md`, adds working rules, and offers basic `settings.json` permissions. Install it with:
`cp -r claude-code-setup ~/.claude/skills/` (or download `claude-code-setup-skill.zip` from
[Releases](../../releases/latest) and run `unzip claude-code-setup-skill.zip -d ~/.claude/skills/`), then ask Claude
Code "how do I set up Claude Code?".

## Install

Copy any skill folder into your Claude Code skills directory:

```bash
# personal (all projects)
cp -r 3d-materials ~/.claude/skills/

# or project-only
mkdir -p .claude/skills && cp -r 3d-materials .claude/skills/
```

Claude Code picks a skill up automatically when your request matches its description, for example "make the
bottle look like real glass". You can also ask for one by name.

## Status

The APIs and numbers are starting points; tune them against your own scene and check them against the three.js
release you use. Made by [@adeptus.studio](https://www.instagram.com/adeptus.studio/).

## Licence

MIT. See [LICENSE](LICENSE).
