# Limo Juice 3D site: the prompt

The starter prompt behind the juice-shop site from the @adeptus.studio reel. Paste it into Claude Code in an empty folder.

> **Before you start:** do the [Claude Code Advanced Setup](../SETUP-GUIDE.md) first (CLAUDE.md, permissions, plan mode).
> It makes long builds like this one far smoother. Want a real 3D hero object instead of a placeholder? Add the
> [`3d-scene-models`](../3d-scene-models/) skill too.

## The prompt

```text
Build a 3D juice-brand website called "Limo Juice" in Next.js (App Router) + TypeScript + React Three Fiber,
styled with Tailwind CSS.

Concept: a fun, premium juice shop where every splash, slice and pour comes alive as you scroll.

Hero:
- One animated 3D hero animal mascot in the centre of the screen that changes with the selected flavour.
- A juice bottle next to it, softly rotating, with a glossy glass look.
- A big bold headline, a short tagline and a "Shop flavours" button.

Flavours:
- 8 flavours (for example orange, lemon, mango, berry, watermelon, kiwi, grape, pineapple).
- Each flavour has its own colour palette; switching flavour smoothly changes the background,
  the mascot colour, the bottle label and the accent colour.
- A flavour picker row under the hero.

Scroll story (one section per step, scroll-triggered animations):
1. The bottle: it floats up and turns to show the label.
2. The fruit: fruit slices and splashes fly in around the bottle.
3. The label: zoom into the label with the flavour name and ingredients.
4. Nutrition: a clean nutrition card with simple animated bars.
5. Back to the shelf: all 8 bottles line up on a shelf, click one to switch flavour.

Style:
- Bright, playful, glassy UI: rounded cards, frosted-glass panels, soft shadows.
- Smooth scrolling and easing on every animation; nothing should jump.
- Fully responsive: looks great on phone and desktop.

Extra pages: a simple Shop grid (8 products, add-to-cart button, no real payments), About, and Contact with a form.

Technical:
- Keep the 3D scene in its own components; lazy-load it so the page loads fast.
- Use placeholder 3D shapes where a model is missing and tell me where to drop real .glb files.
- Add a loading screen with a progress bar while 3D assets load.
- Plan first, then build section by section, and run the dev server so I can check each step.
```

## Tips
- Go section by section. After each one, ask Claude to "polish this section" before moving on.
- Swap the placeholder mascot for a real model: see [`3d-scene-models`](../3d-scene-models/) for free model sources and licences.
- Ask Claude to "check it on a 390px phone width" before you call it done.

Follow [@adeptus.studio](https://instagram.com/adeptus.studio) for the next part of the series.
