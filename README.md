<div align="center">

# Asset Management Group — Landing Page

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](#)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](#)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](#)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Deployed-2ea44f?logo=github)](https://alfredang.github.io/assetinvest/)
[![FormSubmit](https://img.shields.io/badge/FormSubmit.co-Forms-1e4fb8)](https://formsubmit.co/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](#license)

**A modern, premium single-page landing site for an asset management firm — built to generate enquiry leads.**

[Live Demo](https://alfredang.github.io/assetinvest/) · [Report Bug](https://github.com/alfredang/assetinvest/issues) · [Request Feature](https://github.com/alfredang/assetinvest/issues)

</div>

## Screenshot

![Screenshot](screenshot.png)

## About

A conversion-focused, single-file landing page for an asset management business. The design targets a corporate, fintech aesthetic — dark navy, gold and blue accents, glassmorphism, soft shadows, scroll-reveal animations — with a fully validated enquiry form that posts directly to [FormSubmit.co](https://formsubmit.co/) (no backend required).

**Key features**

| Feature | Details |
|---|---|
| Single-file deploy | Everything in `index.html` — no build step, no framework |
| Sticky responsive nav | Hamburger menu on mobile, active-link highlight on scroll |
| Hero with glass card | Gradient backdrop + animated portfolio performance card |
| 6 USP cards | Strategic Planning, Risk, Optimization, Reporting, Growth, Advisory |
| 6 Service cards | Portfolio mgmt, Strategy, Risk, Performance, Advisory, Compliance |
| Testimonials | Glassmorphism cards with 5-star ratings |
| Lead form | Client-side validation + honeypot + FormSubmit.co integration |
| Thank-you page | Styled redirect target after submission |
| Accessibility | Semantic HTML, ARIA, focus-visible, reduced-motion respected |
| Performance | No external JS/CSS; system font stack; SVG icons inline |

## Tech Stack

| Category | Technology |
|---|---|
| Markup | HTML5 (semantic landmarks) |
| Styling | CSS3 (custom properties, grid, glassmorphism, animations) |
| Scripting | Vanilla JavaScript (IntersectionObserver, no dependencies) |
| Form backend | [FormSubmit.co](https://formsubmit.co/) (email forwarding) |
| Hosting | GitHub Pages via GitHub Actions |

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  Browser (Static)                       │
│  ┌──────────────────────────────────────────────────┐   │
│  │  index.html  ──  inline <style> + <script>       │   │
│  │     │                                            │   │
│  │     ├─ Sticky Nav      (IntersectionObserver)    │   │
│  │     ├─ Hero            (gradient + glass card)   │   │
│  │     ├─ Why Us          (6 cards grid)            │   │
│  │     ├─ Services        (6 cards grid)            │   │
│  │     ├─ Testimonials    (3 glass cards)           │   │
│  │     ├─ Enquiry Form    (validation + honeypot)   │   │
│  │     └─ Footer                                    │   │
│  └──────────────────────────────────────────────────┘   │
└──────────────────────────┬──────────────────────────────┘
                           │ POST (on submit)
                           ▼
                ┌──────────────────────┐
                │   FormSubmit.co      │
                │   (email forwarding) │
                └──────────┬───────────┘
                           ▼
                  advisors@…inbox
                           │
                           ▼
                 thankyou.html (redirect)
```

## Project Structure

```
assetinvest/
├── index.html           # Full landing page (HTML + CSS + JS)
├── thankyou.html        # Post-submission confirmation page
├── screenshot.png       # README preview
├── .github/
│   └── workflows/
│       └── deploy.yml   # GitHub Pages deploy action
└── README.md
```

## Getting Started

### Prerequisites

A modern web browser. Optionally Python or Node for a local server.

### Run locally

```bash
git clone https://github.com/alfredang/assetinvest.git
cd assetinvest

# Option 1 — just open the file
open index.html

# Option 2 — serve locally (recommended for accurate testing)
python3 -m http.server 8000
# → http://localhost:8000
```

### Configure the lead form

In `index.html`, the `<form>` action is set to:

```html
<form action="https://formsubmit.co/YOUR-EMAIL@example.com" method="POST">
```

Replace with the email address that should receive enquiries. FormSubmit.co requires a one-time confirmation email on first submission.

## Deployment

This repo deploys to **GitHub Pages** automatically via the Actions workflow in `.github/workflows/deploy.yml`. Every push to `main` publishes the latest static files.

Live URL: **https://alfredang.github.io/assetinvest/**

Alternative one-line static-host options:

```bash
# Vercel
vercel --prod

# Netlify
netlify deploy --prod --dir .
```

## Contributing

1. Fork the repo
2. Create a feature branch: `git checkout -b feat/your-change`
3. Commit with a clear message and open a PR
4. Discuss design or content tweaks in [Discussions](https://github.com/alfredang/assetinvest/discussions)

## License

MIT — see `LICENSE` if present, otherwise free to use and adapt with attribution.

## Developed By

**[Tertiary Infotech Academy Pte. Ltd.](https://www.tertiarycourses.com.sg/)**
Hands-on training in web development, AI, and emerging technologies — Singapore.

## Acknowledgements

- [FormSubmit.co](https://formsubmit.co/) — backend-free form handling
- [Shields.io](https://shields.io/) — badges
- Iconography hand-authored as inline SVG

---

If this template helped you, please ⭐ the repo — it really helps!
