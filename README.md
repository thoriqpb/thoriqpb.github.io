# Thoriq Putra Belligan — Portfolio

[![Live Demo](https://img.shields.io/badge/Live-Demo-ff9a2e?style=for-the-badge)](https://thoriqpb.is-a.dev/)
[![GitHub Stars](https://img.shields.io/github/stars/thoriqpb/thoriqpb.github.io?style=social)](https://github.com/thoriqpb/thoriqpb.github.io/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/thoriqpb/thoriqpb.github.io?style=social)](https://github.com/thoriqpb/thoriqpb.github.io/network/members)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Personal portfolio website of **Thoriq Putra Belligan** (thoriqpb) — Instrumentation & Control Engineering student at **Universitas Gadjah Mada** (GPA 3.85/4.00), ESDM Level 3 certified electrical technician. Specializing in robotics, automation, control systems, and embedded systems.

## Preview

| Desktop | Mobile |
|---------|--------|
| ![Desktop Preview](./assets/images/preview.png) | ![Mobile Preview](./assets/images/preview-mobile.png) |

## Features

- **Four-page layout**: About, Resume, Portfolio, Blog — smooth SPA-style navigation
- **Vanta.js NET background** with automatic dark/light mode detection via `prefers-color-scheme`
- **Interactive Resume** with expandable timeline images (certifications, work experience, education, volunteering, organizations, soft skills)
- **Portfolio filtering** (All / Projects / Activities) with detailed modal views for each project
- **Blog section** linking to 11 Medium articles with thumbnails
- **Three custom modals**: Resume PDF preview, shared project/activity modal, resume image gallery
- **Schema.org Person JSON-LD** structured data for SEO
- **Open Graph & Twitter Card** meta tags for social sharing
- **Fully responsive** — works on desktop, tablet, and mobile
- **Simple Analytics** privacy-friendly tracking

## Tech Stack

| Category | Technologies |
|----------|--------------|
| **Core** | HTML5, CSS3 (custom properties), Vanilla JavaScript (ES6+) |
| **Background** | [Three.js r134](https://threejs.org/), [Vanta.js](https://www.vantajs.com/) (NET effect) |
| **Icons** | [Ionicons 5.5.2](https://ionic.io/ionicons) |
| **Fonts** | [Google Fonts — Poppins](https://fonts.google.com/specimen/Poppins) |
| **Analytics** | [Simple Analytics](https://simpleanalytics.com/) |
| **Deployment** | GitHub Pages / custom domain (`thoriqpb.is-a.dev`) |

## Project Structure

```
portfolio/
├── index.html              # Main HTML file (all pages in one)
├── assets/
│   ├── css/
│   │   └── style.css       # Complete stylesheet
│   ├── js/
│   │   └── script.js       # Navigation, modals, filtering, Vanta init
│   ├── images/             # Project thumbnails, avatars, logos, PDF
│   └── Thoriq_Resume.pdf   # Downloadable resume
├── README.md
└── LICENSE
```

## Sections Overview

### About
- Professional summary & GPA
- "What I'm Doing" service cards (Instrumentation & Control, Electronics & Embedded Systems)
- Experience, education & affiliations logo carousel

### Resume
- **Licenses & Certifications** — ESDM Level 3 (Low-Voltage Engineering)
- **Work Experience** — PT Miconos, Perta-Samtan Gas, PGAS Solution (with project photos)
- **Education** — Universitas Gadjah Mada
- **Volunteering** — KKN-PPM UGM (Jerowaru Berseru, Lombok) — solar-powered light trap, network optimization
- **Organizations & Committee** — GMRT (Abu Robocon 2025), Pionir Permadani, HMTRIK
- **Soft Skills & Languages** — Collaboration, leadership, Bahasa Indonesia (native), English (CEFR B2, Duolingo 115)
- **Technical Skills** — Hardware/Industrial, Programming/Embedded, Software/Tools

### Portfolio (15 items)
**Projects (8):** Line Follower (Pixy2), Line Maze Robot, Heart Failure ML Prediction, Fuzzy Logic Robot, PCA Drug Autoimmunity, Leaf Meter (CV), 3 Omni-Wheeled Robot, Real-Time Wound Estimation (YOLOv8), Tic Tac Toe (C++)
**Activities (7):** Solar Light Trap (KKN), Village Office Network (KKN), KRAI 2025 Top 8, TRACER R&D Leadership, Pionir Permadani 2024, TRIK Study Club

### Blog
11 Medium articles covering engineering, life, politics, poetry, and personal growth (2025–2026)

## Getting Started

### Prerequisites
- A modern browser (Chrome, Firefox, Safari, Edge)
- No build step required — pure static files

### Local Development
```bash
# Clone the repository
git clone https://github.com/thoriqpb/thoriqpb.github.io.git
cd thoriqpb.github.io/portfolio

# Serve locally (any static server)
# Python 3
python -m http.server 8000

# Node.js (npx)
npx serve .

# PHP
php -S localhost:8000
```
Then open `http://localhost:8000` in your browser.

### Deployment
Deployed automatically via **GitHub Pages** on push to `main` branch. Custom domain configured via `CNAME` file or GitHub Pages settings.

## Customization

To adapt this template for your own portfolio:

1. **Replace content** in `index.html` — update name, bio, projects, resume timeline, blog links
2. **Swap images** in `assets/images/` — keep filenames or update references in HTML
3. **Modify styles** in `assets/css/style.css` — CSS custom properties at `:root` control colors, spacing, typography
4. **Adjust Vanta.js** in the `<script>` block at bottom of `index.html` — change colors, spacing, effect type
5. **Update SEO/JSON-LD** in `<head>` — your name, URLs, social profiles
6. **Replace resume PDF** at `assets/Thoriq_Resume.pdf`

## Performance

- **No frameworks** — zero JS bundle overhead
- **Lazy-loaded images** via `loading="lazy"`
- **Preconnect hints** for Google Fonts
- **Minimal dependencies** — only Three.js + Vanta.js loaded from CDN
- **Lighthouse scores** typically 95+ across all categories

## Browser Support

| Browser | Version |
|---------|---------|
| Chrome | 90+ |
| Firefox | 88+ |
| Safari | 14+ |
| Edge | 90+ |

Requires ES6 modules support (for Ionicons ESM) and `prefers-color-scheme` media query.

## License

MIT License — see [LICENSE](LICENSE) for details.

You are free to use, modify, and distribute this code for personal or commercial projects. Attribution is appreciated but not required.

## Contact

| Platform | Link |
|----------|------|
| **Website** | [thoriqpb.is-a.dev](https://thoriqpb.is-a.dev/) |
| **GitHub** | [github.com/thoriqpb](https://github.com/thoriqpb) |
| **LinkedIn** | [linkedin.com/in/thoriqpb](https://www.linkedin.com/in/thoriqpb) |
| **Medium** | [medium.com/@thoriqpb](https://medium.com/@thoriqpb) |
| **Instagram** | [instagram.com/thoriqpb](https://instagram.com/thoriqpb) |
| **Email** | [thoriqputrabelligan@mail.ugm.ac.id](mailto:thoriqputrabelligan@mail.ugm.ac.id) |

---

*Built with care by Thoriq Putra Belligan • Instrumentation & Control Engineering, UGM*
