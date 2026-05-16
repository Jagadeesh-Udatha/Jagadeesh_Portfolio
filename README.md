# Jagadeesh Udatha — Portfolio v4

Single-file portfolio. Open `index.html` in a browser or drop the folder on any
static host (Vercel, Netlify, GitHub Pages, S3).

## What changed in v4 (your feedback)

1. **Truck animation removed** from the projects section.

2. **Projects = morphing slides** (the pattern from your reference file is now
   the projects section). Five slides: AMV Generator → Config Resolver AI →
   Yatrago → SaaS Starter Kit → Urban Canvas. As you scroll through the
   sticky stage, one SVG shape morphs from reel → speech bubble → car → rocket
   → shopping bag, accent details swap, and the page accent color lerps
   between five theme colors. The right-side rail with project names appears
   **only inside this section** (it's hidden everywhere else).
   The outro "Want to see yours shipped next?" slide is **not included** —
   that role belongs to your existing "Next Move" / Contact section.

3. **Hero photo cleaned up** — no more skill chips overlaid on the photo. Just
   the portrait + a subtle scan line + a soft glow halo. Nothing in front of
   the face.

4. **No more rotating skill/experience circles.** They're replaced with three
   minimal animated stat plates: Experience (5 yrs, with a fill bar that loops),
   Shipped (9+ tools, count-up on load + dual-color fill bar), and Stack
   (5 tool chips with subtle hover state). The plates have a slow breathing
   number glow and an indicator bar that scales horizontally — no rotation
   anywhere.

5. **"ships fast,"** ↔ **"looks unforgettable."** now **auto-cycles** every
   5 seconds. The manual toggle buttons are gone. A small dot ticker sits
   below the headline indicating which one is active. The word slides
   in/out vertically using a grid-stack pattern so the longer phrase can wrap
   to two lines without clipping.

6. **Particles** now drift across every section. Each star has its own
   horizontal/vertical velocity and wraps around the viewport edges, so the
   field is in constant gentle motion instead of just twinkling in place.
   Density bumped (~33% more), opacity floor raised so they read clearly even
   over the vignette.

## Sections that are unchanged (per your request)

- **02 · The Stack** — "Tools I've broken / fixed / shipped with." + the
  Broken/Fixed/Shipped-With viz panel and the 6 stack cards.
- **03 · Services** — "You bring the idea. I bring the build." + the
  lightbulb morph + the three service cards.
- **05 · The Next Move** — "Let's build something worth remembering." +
  paper plane + Email/LinkedIn/GitHub cards + footer.

## Files

```
index.html             single-file portfolio (HTML + CSS + JS)
assets/profile.jpg     hero photo
assets/truck.png       kept for reference (no longer used by the page)
libs/flubber.min.js    optional offline copy of the SVG morph library
```

The page loads `flubber` from `https://unpkg.com/flubber@0.4.2/...` via CDN.
If you want fully offline hosting, change that one `<script src>` near the
bottom of `index.html` to point at `libs/flubber.min.js`.

## Tech

- Vanilla JS, no build step, no framework
- SVG morphing via [flubber](https://github.com/veltman/flubber)
- IntersectionObserver for the rail visibility
- Canvas 2D for the drifting starfield
- CSS grid + sticky positioning for the projects stage

## A small gotcha (in case you fork it)

The body uses `overflow-x: clip` (not `hidden`). This matters: `overflow-x: hidden`
on `<html>` or `<body>` silently breaks `position: sticky` on descendants in
most browsers, which is what was breaking the projects stage. `clip` has the
same horizontal-overflow effect but doesn't establish a containing scroll
context, so sticky keeps working.
