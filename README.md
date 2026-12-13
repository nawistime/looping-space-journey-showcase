<div align="center">

# Looping Space Journey

**An interactive 3D scroll-driven space experience through 17 celestial landmarks in a seamless, infinite bi-directional loop.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Launch_Experience-0A66C2?style=for-the-badge)](https://looping-space-journey.nawistime.workers.dev/)

![JavaScript](https://img.shields.io/badge/JavaScript-ES_Modules-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-3D_WebGL-000000?style=flat-square&logo=three.js&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-Bundler-646CFF?style=flat-square&logo=vite&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-Deployed-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Web Audio API](https://img.shields.io/badge/Web_Audio-Procedural_Sound-222222?style=flat-square)

<br />

<img src="./assets/milky-way.png" alt="Looping Space Journey - Milky Way" width="100%" />

</div>

---

## Visual Tour

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./assets/earth.png" alt="Earth Day Close-Up" width="100%" />
      <br />
      <sub><strong>Planet 3 — Earth</strong> · Dynamic orbital framing with Mars in the backdrop</sub>
    </td>
    <td width="50%" align="center">
      <img src="./assets/saturn-rings.png" alt="Inside Saturn's Rings" width="100%" />
      <br />
      <sub><strong>Inside the Rings — Saturn</strong> · 3D icy ring field with Jupiter rising behind</sub>
    </td>
  </tr>
</table>

---

## The 17-Stop Cosmic Loop

Scroll forward or backward infinitely through a continuous journey across vastly different spatial scales:

| Segment | Celestial Landmarks |
| :--- | :--- |
| **Deep Space** | Milky Way → Comet → Solar System Overview |
| **Inner System** | The Sun → Mercury → Venus → Earth (Day) → Mars |
| **Outer System** | Asteroid Belt → Jupiter → Great Red Spot → Saturn → Saturn's Rings → Uranus → Neptune |
| **Return Home** | Earth (Night — "Home") → Night Valley *(loops seamlessly back to the Milky Way)* |

---

## Technical Highlights & Architecture

- **Infinite Bi-Directional Scroll Model:** Smooth, damped camera progression with unbounded scroll state so users can scroll forward or backward across the loop seam without stutter or snapping.
- **Multi-Scale Camera Choreography:** Instead of a single Catmull-Rom spline (which breaks across galaxy, planet, and valley scales), the flight system uses per-scene camera poses connected by custom Bezier transitions (`flight.js`) that actively bend trajectories to avoid planet collisions.
- **Dynamic Planet Framing (`tour.js`):** Evaluates candidate camera angles relative to each planet's orbital position and the Sun to automatically pick unobstructed, well-lit compositions—including rotating Jupiter so the Great Red Spot faces the camera.
- **Seamless Scale Transition:** Uses a timed atmospheric DOM haze (`#haze`) to mask the scale jump between orbital Earth and the ground-level Night Valley.
- **Procedural Web Audio (`src/audio/`):** Synthesizes ambient space soundscapes via the Web Audio API with optional mute control and BGM override.
- **Numeric Verification & Performance:** Camera smoothness and surface clearance are verified via an 8,000-step numeric sweep across multiple orbital configurations, targeting 60 FPS with responsive mobile support (`390px`) and `prefers-reduced-motion` accessibility.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Core** | Vanilla JavaScript (ES Modules), HTML5, CSS3 |
| **3D Engine** | Three.js (`0.169`) |
| **Audio** | Web Audio API |
| **Build & Hosting** | Vite, Cloudflare Workers |

---

## Source Code Availability

This repository is a **public showcase** for portfolio purposes. The full source code is maintained in a **private repository**, and I am happy to walk through the camera math, scene architecture, and rendering pipeline during an interview.
