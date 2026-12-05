<div align="center">

# 🚀 The Galaxy Portfolio — Mohammed Bilal

**An interactive, space-themed developer portfolio featuring a 3D-styled solar system, WebGL astronaut model, galactic mission carousel, and an integrated AI assistant.**

[![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-000000?style=flat&logo=vercel&logoColor=white)](https://github.com/Bilalyzr/Portfolio-)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Bilalyzr/Portfolio-/pulls)

[**Report Bug**](https://github.com/Bilalyzr/Portfolio-/issues/new?labels=bug) · [**Request Feature**](https://github.com/Bilalyzr/Portfolio-/issues/new?labels=enhancement)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Testing](#-testing)
- [Deployment](#-deployment)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)
- [Acknowledgments](#-acknowledgments)

---

## 🔍 Overview

### The Problem
Traditional developer portfolios often rely on static, cookie-cutter templates that fail to demonstrate interactive frontend engineering, performance optimization, and attention to visual craft in the first 30 seconds a recruiter spends on the page.

### The Solution
**The Galaxy Portfolio** transforms a developer resume into an interactive cosmic experience. Built with zero framework overhead, it pairs an 8-planet orbital solar system, an interactive WebGL astronaut (`model-viewer`), a 13-mission 3D project carousel, a live GitHub contributions HUD, and **ASTRA**—a grounded portfolio AI assistant—while maintaining strict Content Security Policy (CSP) headers and accessibility support.

### Impact / Results
- 🪐 **8 interactive tech planets** mapped to core skills (Node.js, JavaScript, React.js, HTML5, Python, Databases & SQL, Git & DevOps, CSS3)
- 🚀 **13 showcased projects** in a wide 3D Galactic Showcase Carousel with live preview links and mission dossiers
- ⚡ **Zero-build static architecture** — loads directly via HTML, CSS, and Vanilla JS without bundler overhead
- ♿ **Reduced-motion & visibility-aware** rendering that pauses offscreen animations and honors `prefers-reduced-motion`

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🌌 **Cosmic Solar System & Starfield** | Global `<canvas>` starfield with constellation grid and 8 orbiting tech planets |
| 🧑‍🚀 **Interactive 3D Astronaut** | Lazy-loaded `Astronaut.glb` and `SpaceStation.glb` via Google `<model-viewer>` with hover/click speech bubble |
| 🤖 **ASTRA Orbital AI Assistant** | Grounded Q&A assistant answering questions about experience, projects, skills, education, and hackathons |
| 🛰 **Galactic Missions Carousel** | 3D showcase of 13 engineering & AI/ML projects with keyboard/button navigation and live preview links |
| 📊 **Holographic GitHub HUD** | Live contribution heatmap and repository stats fetched via GitHub Contributions API (`@Bilalyzr`) |
| 🎵 **Space Ambience & Preloader** | Stargate HUD boot sequence, warp-trail particle canvas, and optional deep-space ambient audio |
| 📱 **Orbital Mobile Navigation** | Dedicated accessible mobile navigation deck and scroll-spy rocket tracker |

---

## 🛠 Tech Stack

| Layer | Technologies |
|---|---|
| **Markup & Styling** | HTML5, CSS3 (Custom Properties, Keyframe Animations, Responsive Grid/Flexbox) |
| **Scripting & Canvas** | Vanilla JavaScript (ES6+), HTML5 Canvas 2D (Starfield & Warp Trail) |
| **3D & Motion** | Google `<model-viewer>` v3.4.0 (`.glb` WebGL), Lenis v1.0.42 Smooth Scroll |
| **Icons & Typography** | Font Awesome 6.4.0, Google Fonts (`Orbitron`, `Space Grotesk`, `JetBrains Mono`, `Share Tech Mono`, `Montserrat`, `Inter`) |
| **Data & APIs** | GitHub Contributions API (`github-contributions-api.jogruber.de`), GitHub REST API |
| **Deployment & Security** | Vercel (`vercel.json` with CSP, `X-Frame-Options: DENY`, `X-Content-Type-Options`, `Permissions-Policy`) |

---

## 🏗 Architecture

```mermaid
flowchart LR
    U[Visitor Browser] --> H[index.html + style.css]
    H --> JS[script.js Controller]
    JS --> C[Canvas 2D: Starfield & Warp Trail]
    JS --> MV["<model-viewer> WebGL (.glb)"]
    JS --> L[Lenis Smooth Scroll & Scroll Spy]
    JS --> A[ASTRA Grounded Q&A Engine]
    JS --> GH[GitHub Contributions HUD]
    GH -->|Fetch| API[GitHub & Contributions APIs]
```

**Key design decisions:**
- **Why Vanilla HTML/CSS/JS over a heavy SPA framework?** Eliminates build steps and bundle bloat, giving full control over Canvas 2D frame loops, CSS compositor performance, and instant static hosting on Vercel.
- **Why lazy-load `<model-viewer>` and pause offscreen sections?** 3D `.glb` models and particle canvases are GPU-intensive; pausing offscreen `requestAnimationFrame` loops and honoring `document.hidden` / `prefers-reduced-motion` keeps frame rates smooth and battery usage low.
- **Why strict CSP & framing headers in `vercel.json`?** Protects against XSS, clickjacking (`frame-ancestors 'none'`, `X-Frame-Options: DENY`), and unauthorized iframe cloning.

---

## 🚀 Getting Started

### Prerequisites

- Any modern web browser (Chrome, Edge, Firefox, Safari) with WebGL enabled
- A local static HTTP server (required for loading `.glb` 3D models and avoiding `file://` CORS restrictions), such as:
  - [Python](https://www.python.org/) `3.x`, **or**
  - [Node.js](https://nodejs.org/) (`npx serve`), **or**
  - VS Code **Live Server** extension

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Bilalyzr/Portfolio-.git
cd Portfolio-

# 2. Start a local static server (choose one)
python -m http.server 8000
# OR
npx serve .
```

Open `http://localhost:8000` (or the port shown in your terminal) in your browser.

### Environment Variables

No environment variables or `.env` files are required. All configuration, project data, and ASTRA's grounded knowledge base live in `script.js`, and security headers are defined in `vercel.json`.

---

## 💻 Usage

Once running locally or deployed:

1. **Explore the Solar System (`#home`)**: Click any of the 8 orbiting planets to jump to and inspect its corresponding skill sector.
2. **Interact with the Astronaut (`#about`)**: Rotate/zoom the 3D `Astronaut.glb` model, trigger the speech bubble, or download the resume PDF (`assets/Mohammed_Bilal_A_Resume.pdf`).
3. **Browse Missions (`#projects`)**: Use the carousel arrows, dots, or keyboard controls to cycle through all 13 projects and open live previews.
4. **Ask ASTRA**: Open the Orbital AI Assistant to query details about Mohammed Bilal's internship, projects, tech stack, education, and hackathons.
5. **Inspect GitHub Activity (`#contact`)**: Click the GitHub contact card to open the Holographic GitHub Contributions HUD.

---

## 📁 Project Structure

```
Portfolio-/
├── assets/
│   ├── images/
│   │   ├── planets/                # Planet surface textures (earth, jupiter, mars, etc.)
│   │   └── *.png / *.jpg           # Project cover artwork for the 13 missions
│   ├── models/
│   │   ├── Astronaut.glb           # 3D Astronaut model
│   │   └── SpaceStation.glb        # 3D Space Station model
│   └── Mohammed_Bilal_A_Resume.pdf # Downloadable resume
├── index.html                      # Main document, sections, and HUD markup
├── style.css                       # Cosmic theme, animations, and responsive layout
├── script.js                       # Starfield, carousel, ASTRA AI, GitHub HUD, Lenis
├── vercel.json                     # Vercel security headers and CSP configuration
├── .gitignore
└── README.md
```

---

## 🧪 Testing

This project is a zero-build static web application without an automated test runner. Verify changes locally before pushing:

1. Serve the site over HTTP (`python -m http.server 8000` or `npx serve .`).
2. Check the browser DevTools Console for zero CSP violations, 404s, or runtime errors.
3. Verify `<model-viewer>` 3D models, Canvas animations, ASTRA Q&A, and the GitHub Contributions HUD across desktop and mobile viewports.
4. Test with `prefers-reduced-motion: reduce` enabled to confirm animations degrade gracefully.

---

## 📦 Deployment

Configured for static deployment on **Vercel**:

1. Connect the `Bilalyzr/Portfolio-` repository to Vercel (or run `vercel --prod` with the Vercel CLI).
2. No build command or output directory override is needed (root static files).
3. `vercel.json` automatically applies security headers (`Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`) across all routes.

---

## 🗺 Roadmap

- [x] 8-planet interactive solar system & global Canvas starfield
- [x] 3D WebGL Astronaut & SpaceStation integration via `<model-viewer>`
- [x] 13-mission Galactic Showcase Carousel
- [x] ASTRA grounded portfolio AI assistant
- [x] Holographic GitHub Contributions HUD
- [ ] Add automated Lighthouse CI & accessibility checks via GitHub Actions
- [ ] Add interactive keyboard shortcuts overlay for power users

See [open issues](https://github.com/Bilalyzr/Portfolio-/issues) for the full list.

---

## 🤝 Contributing

Contributions, suggestions, and bug reports are welcome!

1. Fork the project
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m "feat: add amazing feature"`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

---

## 📄 License

© 2026 Mohammed Bilal A. All rights reserved. See repository terms or contact the author for usage permissions.

---

## 📬 Contact

**Mohammed Bilal A** — Software Developer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohammed-bilal-a-5b5656254)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Bilalyzr)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:althafbilal1968@gmail.com)

Project Link: [https://github.com/Bilalyzr/Portfolio-](https://github.com/Bilalyzr/Portfolio-)

---

## 🙏 Acknowledgments

- [Google `<model-viewer>`](https://modelviewer.dev/) for effortless WebGL `.glb` rendering
- [Lenis](https://lenis.darkroom.engineering/) for buttery-smooth scrolling
- [Font Awesome](https://fontawesome.com/) & [Google Fonts](https://fonts.google.com/) for iconography and cosmic typography
- [GitHub Contributions API](https://github-contributions-api.jogruber.de/) for powering the live contribution heatmap

<div align="center">

⭐ **If you found this useful, consider giving it a star!** ⭐

</div>
