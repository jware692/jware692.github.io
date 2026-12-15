# Joshua Ware — Portfolio

Personal portfolio for **Joshua Ware** (B.S. Computer Science, IT Minor — NJIT, Class of Dec 2026), focused on systems engineering, network infrastructure, and full-stack software development.

**Live Site:** [jware692.github.io](https://jware692.github.io/)

## Overview

A single-file, zero-dependency static site built with semantic HTML, modern CSS, and vanilla JavaScript. Designed around crisp dark/light engineering surfaces without external frameworks or build steps.

### Features
- **Single-File Architecture:** All markup, styles, and interactive scripts live inside `index.html` for fast loading and straightforward GitHub Pages hosting.
- **Flicker-Free Theme Toggle:** Supports dark and light modes with `localStorage` persistence applied before first paint.
- **Responsive Navigation:** Desktop scroll-spy table of contents and sticky mobile section navigation.
- **Print & Link-Preview Ready:** Includes a dedicated `@media print` stylesheet and OpenGraph / Twitter Card metadata (`assets/og-preview.png`).

## Repository Structure

```text
├── index.html                 # Main portfolio page (HTML, CSS, JS)
├── JoshuaWareResume.pdf       # 1-page resume linked from the hero section
├── assets/
│   ├── njit-logo.png.webp     # NJIT institutional icon
│   └── og-preview.png         # Social media / OpenGraph preview card (1200x630)
└── README.md                  # Repository documentation
```

## Local Preview

Because there are no build tools or external package dependencies, you can preview the site locally by opening `index.html` directly in a browser or serving the directory with Python:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Contact

- **Email:** jware31402@gmail.com
- **GitHub:** [github.com/jware692](https://github.com/jware692)
- **LinkedIn:** [linkedin.com/in/joshua-ware-9b8848286](https://www.linkedin.com/in/joshua-ware-9b8848286)
