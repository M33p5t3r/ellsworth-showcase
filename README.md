# Ellsworth — Est. 1800

A cinematic, editorial landing page for a fictional members' golf club. Built as a self-initiated, Awwwards-caliber front-end & motion portfolio piece — a study in restraint, pacing, and scroll-driven storytelling.

**Live:** https://ellsworth-rouge.vercel.app

![Ellsworth](./screenshot.PNG)

---

## Overview

Ellsworth is an invented heritage golf society (est. 1800). The brand, copy, and imagery are fictional placeholders; the goal was the craft — a paper-and-ink editorial system, a serif display voice, and a sequence of sections that each explore a different motion idea without tipping into noise.

Design reference: Shakuro's _GREENSWARD_ concept (a starting point, not a copy).

## Stack

- **Next.js 15** (App Router, Turbopack) · **React 19**
- **Tailwind CSS v4** — CSS-first `@theme` tokens (paper / ink / fairway-green / gold)
- **GSAP** + **ScrollTrigger** via `@gsap/react` (`useGSAP`)
- **Lenis** — smooth scrolling, synced to GSAP's ticker
- **next/font** — Fraunces (display) + Inter (text)
- Deployed on **Vercel**

## Highlights

- **Loader → hero handoff** — the intro panel wipes away and dispatches a custom event the hero and nav listen for, so the first headline rises in on cue.
- **Video hero** — full-play clip cuts, a masked headline reveal, and a parallax drift as it scrolls away.
- **Leading names** — a pinned stack of cards that assemble on scrub, with a single caption that swaps beneath them.
- **Vision** — a pinned scatter of frames that draw closer and diverge _past_ the viewer (faux-perspective divergence), then dissolve.
- **Activities** — a hover/tap list that clip-wipes a fixed previewer, over scattered parallax decor; a spinning "View More" cursor.
- **The Course** — auto-advancing crossfade with a per-slide progress bar, a "lights-on" reveal, and a **FLIP** video that grows from the card's exact rect to fullscreen (with sound).
- **Tradition** — a cursor image-trail with copy that leans out of the pointer's way and eases back to centre.
- **Footer** — a reveal footer the page lifts off to uncover, with an adaptive fallback to a normal in-flow footer on short screens.
- **Throughout** — a site-wide custom cursor, a film-grain overlay, branded favicon/OG, full responsive behaviour (mobile → tablet → desktop), and `prefers-reduced-motion` support across every heavy section.


## Notes

Fictional brand and placeholder imagery — built purely to explore motion and layout. Crafted by [Abram (@M33p5t3r)](https://github.com/M33p5t3r).
