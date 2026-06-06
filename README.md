# DOC911 — The Interdimensional Control System

A dimensional gateway interface for the multi-reality traveller.

> *"If you can read this — the signal reached you."*

## 🌌 About

DOC911 is an immersive, narrative-driven single-page portfolio site featuring:

- **Procedural ambient music** synthesized live via Web Audio API (FM synthesis, convolution reverb, ping-pong delay)
- **Particle universe** with constellation lines, cursor trails, portal collapse effects, and warp lines
- **SVG artwork** — all gallery images, portraits, and NFTs are hand-crafted inline SVGs
- **Interactive controls** — lever system, radar display, coordinate monitors, and command buttons
- **Rich sci-fi narrative** — the story of DOC, a traveller lost between dimensions
- **30 unique sound effects** — every interaction has audio feedback

## 🚀 Getting Started

### Quick Start

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/doc911.git
cd doc911

# Open in browser
open index.html
# or serve locally
python3 -m http.server 8080
# Visit http://localhost:8080
```

## 📁 Project Structure

```
doc911/
├── index.html              # Main entry point
├── 404.html                # Custom error page
├── css/
│   └── style.css           # All styles (design tokens, animations, responsive)
├── js/
│   └── main.js             # All interactivity (particles, audio, UI)
├── assets/
│   └── og-image.svg        # Social sharing image (1200×630)
├── public/
│   ├── sw.js               # Service worker for offline support
│   └── 404.html            # Custom 404 page (copy to root for GitHub Pages)
├── .gitignore
└── README.md
```

## 🎵 Music

The site features a **generative music engine** that creates unique ambient compositions using:

- FM synthesis with 30 unique sound presets
- Convolution reverb (4-second hall impulse response)
- Ping-pong stereo delay
- Stereo chorus with dual modulated delays
- Dynamic compressor for output protection
- 5 dimensional presets, each with unique scales, tempos, and timbres

**No audio files required** — every listen is a one-time composition.

## 🎨 Design System

- **Color palette**: Void (#000308), Cyan (#00f5ff), Plasma (#7b2fff), Nova (#ff2d7b), Quantum (#00ff88)
- **Typography**: Courier New (display/tech), Georgia (body)
- **Animations**: Custom easing curves, scroll-triggered reveals, particle physics
- **Themes**: 4 color themes switchable via settings panel

## ♿ Accessibility

- System cursor restored (no forced cursor hiding)
- Keyboard navigation with visible focus indicators
- `prefers-reduced-motion` support (disables particles, animations, and sound effects)
- WCAG AA compliant text contrast
- ARIA landmarks, labels, and live regions
- Screen reader friendly semantic HTML
- Touch targets 44px+ minimum on mobile
- Skip navigation link

## ⚡ Performance

- Mobile particle optimization (280 → 80 particles)
- Constellation line skipping on mobile/reduced-motion
- Page visibility API (pauses effects when tab hidden)
- Service worker for offline caching
- Passive scroll listeners
- Resource hints (preconnect, dns-prefetch)

## 🛠 Configuration

### Contact Form

1. Sign up at [Formspree](https://formspree.io/register)
2. Create a new form
3. Replace `YOUR_FORM_ID` in `index.html` (search for `formspree.io/f/`)

### Analytics

1. Sign up at [Plausible Analytics](https://plausible.io)
2. Add your domain
3. Replace `doc911.com` in the Plausible script tag in `index.html`

### OG Image

1. Convert `assets/og-image.svg` to PNG (1200×630px)
2. Update the `og:image` meta tag in `index.html` with the PNG URL

## 🌐 Deploy to GitHub Pages

```bash
# Push to GitHub
git add .
git commit -m "Initial commit"
git push origin main

# Enable GitHub Pages:
# 1. Go to your repo Settings > Pages
# 2. Set source to "Deploy from a branch"
# 3. Select "main" branch and "/ (root)" folder
# 4. Save — your site will be live at https://YOUR_USERNAME.github.io/doc911
```

> **Note:** Copy `public/sw.js` and `public/404.html` to the root directory after deployment for offline support and custom error handling.

## 📜 License

All dimensions reserved. The frequency belongs to no one.

---

*"Keep the signal alive. Keep listening."* — DOC, Day 1,847
