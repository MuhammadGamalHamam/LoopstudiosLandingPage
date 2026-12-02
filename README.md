# LoopstudiosLandingPage

> Loopstudios landing page - a VR studio site with hero, interactive VR section and 8 creations - a Frontend Mentor challenge built with HTML, CSS and JavaScript.

![HTML](https://img.shields.io/badge/HTML-Static-E34F26)
![CSS](https://img.shields.io/badge/CSS-Responsive-1572B6)
![Platform](https://img.shields.io/badge/Platform-Web-0175C2)

## What is it?

A landing page for Loopstudios, a fictional virtual-reality studio: a hero with the headline "Immersive experiences that deliver", an interactive VR section, a grid of 8 creations, and a footer with social links. Built as a Frontend Mentor challenge solution.

## Features

- Hero with navigation and burger menu on mobile
- Interactive VR section with desktop/mobile image swap
- 8 creation cards: Deep earth, Night arcade, Soccer team VR, The grid, From up above VR, Pocket borealis, The curiosity, Make it fisheye
- Scroll animations with WOW.js and animate.css
- Self-hosted fonts (Alata, Balsamiq Sans, Josefin Sans)
- Responsive layout with breakpoints at 576, 768, 992 and 1200px

## Tech stack

| Layer | Technology |
|---|---|
| Markup | HTML |
| Styling | CSS (33 media queries) |
| JavaScript | Vanilla JS (burger menu only) + WOW.js 1.2.1 |
| Animations | animate.css 3.7.2 (vendored) |
| Fonts | Self-hosted Alata, Balsamiq Sans, Josefin Sans |

## Getting started

No build step - open `index.html` in a browser, or serve the folder with any static server:

```bash
git clone https://github.com/MuhammadGamalHamam/LoopstudiosLandingPage.git
cd LoopstudiosLandingPage
```

## Project structure

```
index.html        # Hero, interactive VR section, 8 creations, footer
css/style.css     # All styling + responsive breakpoints
js/bundle.js      # Burger menu open/close (Browserify bundle)
assets/libs/      # Vendored animate.css + WOW.js
assets/fonts/     # Self-hosted fonts (@font-face)
img/desktop/      # Desktop images (hero, interactive, 8 creations)
img/mobile/       # Mobile images (hero, interactive, 8 creations)
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
