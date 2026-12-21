<div align="center">

<h1>Superconscious — AI Concept Showcase</h1>

<p>Interactive creative-coding web experience featuring a rotating 4-card carousel, Three.js particle ring, pinned horizontal gallery, and a procedural metallic star scene.</p>

<p>![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white) ![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)</p>

<p><a href="https://ai-beyond-pearl.vercel.app"><strong>Live Demo &rarr; ai-beyond-pearl.vercel.app</strong></a></p>

<p>Built and maintained by <strong>Hamza Rehman</strong> (<a href="https://github.com/HamzaRehman-CS/AI-Beyond">HamzaRehman-CS/AI-Beyond</a>).</p>

<p><a href="#key-features">Features</a> · <a href="#performance">Performance</a> · <a href="#tech-stack">Tech Stack</a> · <a href="#getting-started">Getting Started</a></p>

</div>

---

## Overview

**Superconscious — Intelligence, beyond limits** is an interactive visual web showcase featuring rich WebGL scenes, scroll-synchronized transitions, and adaptive hardware quality scaling — served locally with zero external runtime dependencies.

## Key Features

- **Interactive Three.js Scenes:** Live particle ring and a procedural rounded metallic star with physically based shading.
- **Editorial Motion:** Rotating four-card hero carousel, pinned horizontal project gallery, floating artwork transitions, and rotating prompt panel.
- **Interactive Flows:** Search, card detail dialogs, project previews, prompt copying, pricing previews, and keyboard-accessible navigation.
- **Reduced Motion Support:** Respects OS motion preferences and pauses idle animations offscreen or behind dialogs.

## Performance

- Adaptive quality tiers (`low` / `balanced` / `high`: 5,000 / 10,000 / 22,000 particles) based on device memory, CPU cores, viewport size, and frame timing.
- Lazy WebGL initialization near visible sections and fixed drawing-buffer sizing during scroll expansion.
- Native browser scrolling with cached layout measurements and compositor-only transforms.

## Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| Frontend | **HTML5, CSS3, Vanilla JavaScript** | Fast zero-framework interactive interface |
| 3D / WebGL | **Three.js (vendored locally)** | Particle ring and procedural metallic star scenes |
| Hosting | **Vercel** | Production deployment |

## Getting Started

```bash
git clone https://github.com/HamzaRehman-CS/AI-Beyond.git
cd AI-Beyond
```

Open `index.html` via a local static server or preview the live Vercel deployment linked above.

---

<div align="center">
  <sub>Built by <a href="https://github.com/HamzaRehman-CS">Hamza Rehman</a> · <a href="https://hamza-rehman.vercel.app">Portfolio</a> · <a href="https://ai-beyond-pearl.vercel.app">Live Demo</a></sub>
</div>
