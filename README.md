# Priyaraa — Handmade with Heart, Made Just for You

> **BuilderFest Final Submission** | Team Leader & Full Stack Developer: **Krishnapriya** (Reg: 12402493)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-c9704a?style=for-the-badge&logo=github)](https://krishnapriya1911.github.io/priyaraa-blog/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/)
[![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)

---

## About the Project

**Priyaraa** is an AI-powered handmade marketplace that connects skilled artisans with buyers who seek meaningful, personalized gifts and products. Built for **BuilderFest**, this blog website documents the full development journey — from design inspiration to cloud deployment.

The platform bridges the gap between talented Indian artisans and buyers who value authenticity, using AI-powered personalization, Pinterest-style discovery, and real-time communication to transform the handmade shopping experience.

---

## Project Structure

```
priyaraa-blog/
├── index.html          # Main HTML — all sections & markup
├── css/
│   └── style.css       # All styles — variables, layout, animations, responsive
├── js/
│   └── main.js         # All interactivity — lightbox, animations, theme toggle
├── assets/             # Static assets (images, icons — add your own)
├── .gitignore          # Git ignore rules
└── README.md           # This file
```

---

## Features

### Website Features
- **Pinterest-style masonry layout** — product discovery grid with varying card heights
- **Interactive gallery with lightbox** — 6 CSS-rendered UI mockups, click any card to open a full-screen detail view with prev/next navigation
- **Dark / Light mode toggle** — persisted in `localStorage`
- **Scroll-triggered animations** — fade-in, slide-in, stagger effects via Intersection Observer
- **Animated counters** — hero stats count up on scroll
- **3D card tilt** — perspective hover effect on contribution and feature cards
- **Parallax hero blobs** — subtle depth effect on scroll
- **Responsive design** — desktop, tablet, and mobile optimized
- **Keyboard accessibility** — Esc / Arrow keys for lightbox navigation
- **Progress bar** — reading progress indicator at top of page
- **Smooth scroll** — native CSS scroll-behavior

### Platform Features (Documented)
| Feature | Description |
|---|---|
| 📌 Product Discovery | Pinterest-style masonry grid with AI recommendations |
| 🤖 SONA AI Assistant | Azure AI Language-powered gift recommendation chatbot |
| 💬 Buyer-Seller Chat | Real-time messaging with media sharing |
| 🧵 Artisan Profiles | Story-driven profiles with portfolio masonry grid |
| ✨ Deep Customization | Structured custom order flow |
| 🎬 Artisan Reels | Short-form craft process videos |

---

## Tech Stack

### Frontend (Blog Website)
| Technology | Purpose |
|---|---|
| HTML5 | Semantic markup |
| CSS3 | Custom properties, Grid, Flexbox, animations |
| Vanilla JavaScript | DOM manipulation, Intersection Observer, lightbox |
| Google Fonts | Playfair Display, DM Sans, DM Serif Display |

### Platform Tech Stack (Priyaraa App)
| Technology | Purpose |
|---|---|
| Node.js | Backend runtime |
| Express.js | REST API framework |
| SQLite | Relational database |
| JWT | Authentication & authorization |
| AWS S3 | Media / image storage |
| AWS Lambda | Serverless background functions |
| Azure App Service | Backend deployment & hosting |
| Azure AI Language | NLP for SONA gift assistant |

---

## Cloud Architecture

```
                    ┌─────────────────────────────────────┐
                    │           PRIYARAA CLOUD             │
                    └─────────────────────────────────────┘
                                     │
          ┌──────────────────────────┼──────────────────────────┐
          │                          │                          │
    ┌─────▼──────┐          ┌───────▼───────┐         ┌───────▼──────┐
    │   AWS S3   │          │  AWS Lambda   │         │ Azure App    │
    │            │          │               │         │ Service      │
    │ • Product  │          │ • Image       │         │              │
    │   images   │          │   processing  │         │ • Node.js    │
    │ • Artisan  │          │ • Notification│         │   Express    │
    │   reels    │          │   triggers    │         │   API        │
    │ • User     │          │ • AI pipeline │         │ • JWT Auth   │
    │   uploads  │          │   execution   │         │ • SQLite DB  │
    └────────────┘          └───────────────┘         └──────┬───────┘
                                                             │
                                                    ┌────────▼────────┐
                                                    │ Azure AI        │
                                                    │ Language        │
                                                    │                 │
                                                    │ • SONA NLP      │
                                                    │ • Sentiment     │
                                                    │   analysis      │
                                                    │ • Gift intent   │
                                                    │   extraction    │
                                                    └─────────────────┘
```

---

## Getting Started

### Run Locally
No build tools needed — just open the file:

```bash
# Clone the repository
git clone https://github.com/Krishnapriya1911/priyaraa-blog.git

# Navigate into the folder
cd priyaraa-blog

# Open in browser (any of these work)
open index.html                    # macOS
start index.html                   # Windows
xdg-open index.html                # Linux

# OR use a local server for best results
npx serve .                        # Node.js
python3 -m http.server 8000        # Python
```

Then visit `http://localhost:8000` (if using a local server) or just double-click `index.html`.

---

## Deploy to GitHub Pages

1. Push this repository to GitHub (already done!)
2. Go to your repo → **Settings** → **Pages**
3. Under **Source**, select `Deploy from a branch`
4. Choose `main` branch, `/ (root)` folder
5. Click **Save**
6. Your site will be live at: `https://krishnapriya1911.github.io/priyaraa-blog/`

---

## Sections

| # | Section | Description |
|---|---|---|
| 1 | Hero | Animated heading, stats counter, BuilderFest badge |
| 2 | About Priyaraa | Project overview, mission, floating glass cards |
| 3 | My Contribution | Profile card, role badges, 6 contribution cards |
| 4 | Features | Masonry feature cards with accent gradients |
| 5 | Cloud Architecture | AWS & Azure service cards + architecture pillars |
| 6 | Tech Stack | 7 technology cards with tilt hover effect |
| 7 | Development Journey | 7-phase animated timeline |
| 8 | Gallery | 6 interactive CSS-rendered UI mockups with lightbox |
| 9 | Future Scope | 4 roadmap cards |
| 10 | Footer | GitHub link, BuilderFest badge, site map |

---

## Author

**Krishnapriya**
- Registration Number: `12402493`
- Role: Team Leader & Full Stack Developer
- Project: Priyaraa — Handmade with Heart
- Submission: BuilderFest Final Round 2025

---

## License

This project is open source under the [MIT License](LICENSE).

---

<div align="center">
  <strong>✦ Built with ♥ for BuilderFest 2025 ✦</strong><br/>
  <em>Priyaraa — Handmade with Heart, Made Just for You</em>
</div>
