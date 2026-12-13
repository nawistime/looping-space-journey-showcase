# Looping Space Journey

![JavaScript](https://img.shields.io/badge/JavaScript-ES_Modules-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-3D_WebGL-000000?style=flat-square&logo=three.js&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-Bundler-646CFF?style=flat-square&logo=vite&logoColor=white)
![Web Audio API](https://img.shields.io/badge/Web_Audio-Procedural_Sound-222222?style=flat-square)

An interactive **3D scroll-driven space experience** where scrolling flies the camera smoothly through 17 celestial landmarks in a **seamless, infinite bi-directional loop**.

---

## Showcase Media

<!-- Replace with your screenshots or screen recording GIF -->
(https://looping-space-journey.nawistime.workers.dev/)

---

## The 17-Stop Journey

Scroll forward or backward infinitely through a continuous cosmic loop:

1. Milky Way
2. Comet
3. Solar System Overview
4. The Sun
5. Mercury
6. Venus
7. Earth (Day)
8. Mars
9. Asteroid Belt
10. Jupiter
11. Great Red Spot
12. Saturn
13. Saturn's Rings
14. Uranus
15. Neptune
16. Earth (Night — "Home")
17. Night Valley *(seamlessly loops back to the Milky Way)*

---

## Technical Highlights & Architecture

- **Infinite Bi-Directional Scroll Model:** Smooth, damped camera progression with unbounded scroll state so users can scroll forward or backward across the loop seam without stutter or snapping.
- **Multi-Scale Camera Choreography:** Instead of a single Catmull-Rom spline (which breaks across vastly different scales like galaxy, planet, and valley), the flight system uses per-scene camera poses connected by custom Bezier transitions (`flight.js`) that actively bend paths to avoid colliding with planets.
- **Dynamic Planet Framing (`tour.js`):** Evaluates candidate camera angles relative to each planet's orbital position and the Sun to automatically pick unobstructed, well-lit compositions—including rotating Jupiter so the Great Red Spot faces the camera.
- **Seamless Scale Transition:** Uses a timed atmospheric DOM haze (`#haze`) to mask the scale jump between orbital Earth and the ground-level Night Valley.
- **Procedural Web Audio (`src/audio/`):** Synthesizes ambient space soundscapes via the Web Audio API (with optional BGM override).
- **Numeric Verification & Performance:** Camera smoothness and surface clearance are verified via an 8,000-step numeric sweep across multiple orbital configurations, targeting 60 FPS with responsive mobile support (`390px`) and `prefers-reduced-motion` accessibility.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Core** | Vanilla JavaScript (ES Modules), HTML5, CSS3 |
| **3D Engine** | Three.js (`0.169`) |
| **Audio** | Web Audio API |
| **Build Tool** | Vite |

---

## Source Code Availability

This repository is a **public showcase** for portfolio purposes. The full source code is kept in a **private repository**, and I am happy to walk through the camera math, scene architecture, and rendering details during an interview.
