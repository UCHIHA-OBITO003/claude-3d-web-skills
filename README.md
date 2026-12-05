# Claude Code skills by @adeptus.studio

Companion files for the reel series **"Hey Claude, make me a 3D website"**. Each episode releases one Claude Code
skill here, so you can follow along and apply the same fix in your own project.

## Available now

**Claude Code: Advanced Setup** (Part 1, comment SETUP)
- [`SETUP-GUIDE.md`](SETUP-GUIDE.md): the advanced guide: CLAUDE.md, context, plan mode, permissions, rewind,
  worktrees, skills, subagents, hooks, MCP, headless `claude -p`, status line and cost habits.
- [`claude-code-setup/`](claude-code-setup/): the same guide as a skill, plus templates. It runs a pro setup
  pass on your project (rules, permissions, formatter hook, /precheck, reviewer subagent) and never overwrites
  your existing config.

Install the skill:
```bash
git clone https://github.com/UCHIHA-OBITO003/claude-3d-web-skills.git
cp -r claude-3d-web-skills/claude-code-setup ~/.claude/skills/
```
Or download `claude-code-setup-skill.zip` from [Releases](../../releases/latest) and run
`unzip claude-code-setup-skill.zip -d ~/.claude/skills/`. Then ask Claude Code: "do an advanced Claude Code setup for this project".

**3D models: from grey box to a real hero object** (Part 2, comment MODEL)
- [`3d-scene-models/`](3d-scene-models/): load and compress a GLB (Draco/meshopt/KTX2), normalise its scale and
  origin, a branded loader that waits for shader compile, a procedural LatheGeometry fallback when there's no
  asset yet, a clean dispose so GPU memory is freed, and where to get free 3D models (Sketchfab, Poly Haven, Quaternius, Kenney and more) with licence tips.

Install it the same way:
```bash
cp -r claude-3d-web-skills/3d-scene-models ~/.claude/skills/
```
Or download `3d-scene-models-skill.zip` from [Releases](../../releases/latest). Then ask Claude Code: "replace the
placeholder in my three.js scene with a real hero model".

**Materials: real glass, real chrome** (Part 3, comment MATERIAL)
- [`3d-materials/`](3d-materials/): physical glass with `MeshPhysicalMaterial` (transmission, thickness, ior,
  roughness, attenuation), chrome and brushed metal (metalness, roughness, anisotropy), a room for them to reflect
  (RoomEnvironment or a CC0 Poly Haven HDRI), tone mapping with sRGB output, and the common pitfalls.

Install it the same way:
```bash
cp -r claude-3d-web-skills/3d-materials ~/.claude/skills/
```
Then ask Claude Code: "make the bottle in my three.js scene real glass with a chrome cap".

**Limo Juice 3D site: the prompt** (juice-shop reel, any comment)
- [`limo-juice-site/PROMPT.md`](limo-juice-site/PROMPT.md): the starter prompt for the juice-shop site, plus tips. Do the Advanced Setup above first.

**AK Racing 3D site: the prompt** (racing reel, any comment)
- [`ak-racing-site/PROMPT.md`](ak-racing-site/PROMPT.md): the starter prompt for the racing-driver site, plus tips. Do the Advanced Setup above first.

## Coming with the next episodes

| Part | Skill | Comment |
|---|---|---|
| 4 | Lighting | LIGHT |
| 5 | Camera | CAMERA |
| 6 | Scroll motion | SCROLL |
| 7 | Polish and performance | POLISH |

Follow [@adeptus.studio](https://www.instagram.com/adeptus.studio/) so you don't miss them.

## Licence

MIT. See [LICENSE](LICENSE).
