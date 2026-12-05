# AK Racing 3D site: the prompt

The starter prompt behind the racing-driver site from the @adeptus.studio reel. Paste it into Claude Code in an empty folder.

> **Before you start:** do the [Claude Code Advanced Setup](../SETUP-GUIDE.md) first (CLAUDE.md, permissions, plan mode).
> It makes long builds like this one far smoother. Want a real 3D car instead of a placeholder? Add the
> [`3d-scene-models`](../3d-scene-models/) and [`3d-materials`](../3d-materials/) skills too.

## The prompt

```text
Build a cinematic portfolio website for a racing driver called "[DRIVER NAME] Racing" in Astro 5 + TypeScript,
with three.js for the 3D car scenes, OGL for the 2D WebGL shader effects, GSAP (ScrollTrigger) for motion and
Lenis for smooth scrolling.

Concept: the whole site is one lap with the driver. The loader is lights-out, the home page is the lap
(each section is a sector or a corner), and the footer is the chequered flag.

Placeholders (I will swap these for my own content later):
- Driver name: [DRIVER NAME]. Car number: [#00]. Car: [CAR MODEL]. Partners: [PARTNER 1], [PARTNER 2], [PARTNER 3].
- Use grey silhouette placeholders for every photo. Never download photos of real people from the web
  and never generate a real person's face with AI. I will add my own licensed photos.
- Keep all text, race results and dates in typed JSON files under src/content so I can drop real data in.
  Don't invent results, stats or specs.

Loader: "Lights out"
- A 2D motion-graphics loader on a canvas: a glowing dot becomes a racing line that draws a whole circuit,
  two small cars race round it, and the line morphs into the driver's initials.
- Five start lights fill one by one as assets really load, with a lap timer counting up as the progress counter.
- At 100% all five lights go out together, the car launches and its livery colours wipe open to reveal the hero.
- Any click, key or scroll skips it. A shorter version plays on return visits.

Hero: portrait to helmet
- A portrait of the driver with faint circuit outlines drawn behind it as contour lines.
- The cursor paints a soft fluid mask (WebGL, fading trail of blobs) that reveals a matching helmet-on photo
  in the same pose. Fast moves tear wider bands; the reveal heals back to the face shortly after the cursor stops.
- On touch: a small reveal patch under the finger, plus a slow automatic "breathing" reveal.
- Big name headline with a line-mask rise and a "next race" card styled like a timing screen.

Sections (scroll story):
1. Marquee + card: a two-row scrolling marquee of race words, a photo card and the driver's signature
   drawing itself as an SVG stroke.
2. Kinetic manifesto: a big statement typed out word by word as you scroll, with accent words in a
   colour sweep split into three sectors.
3. Journey wall: a horizontal scrolling stretch where photos sit along a racing line that draws as you scroll,
   with year and place captions styled as timing labels.
4. On track / off track: a split section, car on one side, portrait on the other, two titles.
5. Garage: a grid of car and helmet cards; hover tilts the card and swaps to an action photo.
   Optional: a 3D studio bay with a turntable and a car switcher where one car drives out and the next rolls in.
6. Partners: a sponsor pitch block and a logo marquee (placeholder logos only).
7. Socials: a fanned wall of phone-shaped post cards (static images, no embeds).
8. Signature footer: a dark rounded panel with the big signature, a helmet rising out of the bottom edge and link columns.

Throughout:
- A thin racing line runs down the whole page between sections, and a slim timing bar at the top fills
  sector by sector as you scroll.
- A custom cursor with magnetic hover on buttons, and a chequered tile wipe between pages.

Style:
- Premium motorsport: one livery-inspired palette (for example white, near-black ink and a red-orange-yellow accent),
  a display serif, a condensed grotesk and a mono font for timing numbers. Free, self-hosted fonts only.
- A theme toggle with 2–4 themes (for example Livery, Night Race, Monochrome) built from one set of CSS colour tokens.
- Smooth easing on everything; nothing should jump. Film grain and a soft vignette on the WebGL layers.
- Fully responsive: on phones the horizontal wall becomes a vertical stack and the nav becomes a bottom pill.

Technical:
- Keep each effect in its own module (loader, reveal shader, contours, racing line, garage scene).
- Start WebGL only after the loader; lazy-load the 3D car scenes; use AVIF/WebP images.
- Use placeholder shapes where a 3D car model is missing and tell me where to drop real .glb files.
- Respect prefers-reduced-motion with simple crossfades, and add a sound toggle that is off by default.
- Plan first, then build section by section, and run the dev server so I can check each step.
```

## Tips
- Build the loader and the hero reveal first. They are the signature of the site; polish them before the rest.
- Use your own licensed photos. For the reveal, shoot two matched portraits (no helmet, helmet on) with the same pose, light and crop.
- Need a 3D car? See [`3d-scene-models`](../3d-scene-models/) for free model sources and licences.
- Ask Claude to "check it on a 390px phone width" before you call it done.

Follow [@adeptus.studio](https://instagram.com/adeptus.studio) for the next part of the series.
