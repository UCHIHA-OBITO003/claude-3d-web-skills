# 3d-materials

Part 3 of "Hey Claude, make me a 3D website" (comment MATERIAL). A Claude Code skill for physically based
materials in three.js: real glass (transmission, thickness, ior, roughness, attenuation), chrome and brushed
metal (metalness, roughness, anisotropy), an environment for them to reflect (RoomEnvironment or a CC0 Poly
Haven HDRI), tone mapping with sRGB output, and the common pitfalls.

## Install
```bash
git clone https://github.com/UCHIHA-OBITO003/claude-3d-web-skills.git
cp -r claude-3d-web-skills/3d-materials ~/.claude/skills/
```

## Use
Ask Claude Code: "make the bottle in my three.js scene real glass with a chrome cap".

`SKILL.md` includes a single-file example (a glass sphere and a chrome knot in a room) you can open in a browser.
