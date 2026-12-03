<div align="center">

<img src="docs/banner.png" alt="Mãe & Pai — a family love story, told as a film" width="100%">

# Mãe & Pai 🎬

**A tribute website for my parents, presented as a one-night-only movie premiere.**

[![Live site](https://img.shields.io/badge/▶_watch_the_film-live-d2283c?style=for-the-badge)](https://pedrosouza347.github.io/para-mae-e-pai/)
&nbsp;
![HTML5](https://img.shields.io/badge/HTML5-0b0708?style=for-the-badge&logo=html5&logoColor=ffd98a)
![CSS3](https://img.shields.io/badge/CSS3-0b0708?style=for-the-badge&logo=css&logoColor=ffd98a)
![JavaScript](https://img.shields.io/badge/JavaScript-0b0708?style=for-the-badge&logo=javascript&logoColor=ffd98a)

</div>

---

## About

My parents are the most special people in the world, so instead of a card I made them a film.
The site turns our family photos into a movie premiere — from the marquee at the door to the end credits —
with everything written in Portuguese, just for them.

> 🔗 **Live:** https://pedrosouza347.github.io/para-mae-e-pai/

## The experience

| Scene | What happens |
| --- | --- |
| 🎟️ **The lobby** | A glowing marquee with chasing light bulbs. Tapping the ticket lets you into the theater. |
| ⏱️ **Countdown** | A classic film-leader countdown (3 · 2 · 1) with projector clicks, then the velvet curtains open. |
| 🖼️ **The poster** | *O Maior Amor do Mundo* — a movie poster starring Mãe & Pai, with laurels and a billing block. |
| 📽️ **Act I — Scenes** | A projector screen and a scrollable film strip with all the photos. Each scene comes with a screenplay card typed out live. Press play and the projector runs the film by itself. |
| 🎭 **Act II — Cast** | Character cards for the two leads. Black-and-white photos bloom into color on hover. |
| ⭐ **Act III — Reviews** | Five-star reviews from a (very biased) critic, plus a playful rating where my parents score their son. |
| 🎞️ **End credits** | Full-screen rolling credits — *Special effects: Mom's hug · Dad's smile* — ending with a final photo and *"continua…"* |

Plus a soft, original waltz soundtrack generated live in the browser and a subtle film-grain overlay throughout.

## Built with

- **Plain HTML, CSS and JavaScript** — no frameworks, no build step, a single `index.html`.
- **Web Audio API** for the soundtrack, the projector clicks and the interaction sounds (no audio files).
- **CSS animations** for the curtains, marquee bulbs, light beam, screen flicker and rolling credits.
- **IntersectionObserver** for scroll reveals, and a native scroll-snap film strip with keyboard support (← →).
- Responsive from phones to desktops, and respects `prefers-reduced-motion`.
- Fonts: [Bebas Neue](https://fonts.google.com/specimen/Bebas+Neue), [DM Serif Display](https://fonts.google.com/specimen/DM+Serif+Display), [Courier Prime](https://fonts.google.com/specimen/Courier+Prime) and [DM Sans](https://fonts.google.com/specimen/DM+Sans).

## Project structure

```
.
├── index.html      # the whole site: markup, styles and scripts
├── fotos/          # family photos (01–15.webp)
└── docs/
    └── banner.png  # README cover image
```

## Run locally

No installation needed — clone the repo and open `index.html` in your browser:

```bash
git clone https://github.com/PedroSouza347/para-mae-e-pai.git
cd para-mae-e-pai
start index.html     # Windows  (macOS: open index.html · Linux: xdg-open index.html)
```

The site is deployed with **GitHub Pages** straight from the `main` branch.

## A note on the photos

The photos in this repository are private family memories, shared here only as part of this tribute.
Please don't reuse them elsewhere. The code, on the other hand, is yours to borrow if you want to make
something like this for the people you love. ❤️

<div align="center">

---

*Made scene by scene, with all my love, for Mãe & Pai.*

</div>
