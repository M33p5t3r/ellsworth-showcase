# Ellsworth — Est. 1800

A cinematic, editorial landing page for a fictional members' golf club — a self-initiated front-end & motion portfolio piece, and a study in restraint, pacing, and scroll-driven storytelling.

![Ellsworth](./screenshot.PNG)

### ⛳ [View the live demo →](https://ellsworth-rouge.vercel.app/)

> **Concept / portfolio work.** Ellsworth is not a real club. The brand, crest, copy and imagery are illustrative placeholders, built purely to explore motion and layout — nothing here represents a real organisation. Design reference: Shakuro's _GREENSWARD_ concept.

## Highlights

- **Loader → hero handoff** — the intro panel wipes away and dispatches a custom event the hero and nav listen for, so the first headline rises in on cue.
- **Video hero** — a full-bleed clip with a masked headline reveal and a parallax drift as it scrolls away.
- **Clip-text headlines** — word- and line-by-line reveals: each word (or line) holds its position while a mask wipes up to uncover it.
- **Leading names** — a pinned stack of cards that assembles on scrub, with a single caption that swaps beneath them.
- **Vision** — a pinned scatter of frames that draw closer and diverge _past_ the viewer, then dissolve.
- **Activities** — a hover/tap list that clip-wipes a fixed previewer over scattered parallax decor, with a spinning "View More" cursor.
- **The Course** — an auto-advancing crossfade with a per-slide progress bar, a "lights-on" reveal, and a **FLIP** video that grows from the card's exact rect to fullscreen, with sound.
- **Tradition** — a cursor image-trail with copy that leans out of the pointer's way and eases back to centre.
- **Footer** — a reveal footer the page lifts off to uncover, with an adaptive fallback to a normal in-flow footer on short screens.
- **Throughout** — a site-wide custom cursor, a film-grain overlay, branded favicon / OG image, full responsive behaviour (mobile → tablet → desktop), and `prefers-reduced-motion` fallbacks across every heavy section.

## Stack

Next.js 15 (App Router, Turbopack) · React 19 · Tailwind CSS v4 · GSAP + ScrollTrigger · Lenis · Fraunces + Inter · Vercel

---

*Built by [@M33p5t3r](https://github.com/M33p5t3r).*
