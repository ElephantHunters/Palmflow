# 🌿 Palmflow — Weave Light Between Your Hands

> Real-time hand tracking art powered by MediaPipe × p5.js. No app. No install. Just open and play.

[![Built with MediaPipe](https://img.shields.io/badge/Built%20with-MediaPipe-blue?style=flat-square)](https://mediapipe.dev)
[![p5.js](https://img.shields.io/badge/p5.js-1.9.3-pink?style=flat-square)](https://p5js.org)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](./LICENSE)
[![Made in Bengaluru](https://img.shields.io/badge/Made%20in-Bengaluru%20🇮🇳-blue?style=flat-square)](https://github.com/naveenmanwani)

---

## ✨ What is Palmflow?

Palmflow turns your hands into a canvas. Raise both palms to your webcam and watch glowing, elastic threads weave between your fingertips in real time — like a digital cat's cradle, but magical.

No installation. No backend. No API key. Just a single HTML file and a camera.

---

## 🎬 Demo

| Version | Description |
|---|---|
| 🌿 **Palmflow** | Original — fine glowing strings |
| ⚡ **Palmflow Neon** | Bold neon cables, high voltage look |
| 🪢 **Palmflow Rope** | Thick braided ropes with animated twist |

---

## 🚀 Quick Start

### Option 1 — GitHub Pages (Recommended)

Just open the live link in any browser on desktop or mobile:

```
https://ElephantHunters.github.io/Palmflow
```

1. Click **Enable Camera**
2. Allow camera permission
3. Raise both hands ✋🤚
4. Watch the magic

---

### Option 2 — Run Locally

```bash
# Clone the repo
git clone https://github.com/ElephantHunters/Palmflow.git
cd Palmflow

# Start a local server (Python 3)
python -m http.server 8080

# Open in Chrome
# http://localhost:8080
```

> ⚠️ Always run via `localhost`, not by opening the file directly.  
> Chrome grants camera access to `localhost` — not local `file://` paths.

---

## 📁 Repo Structure

```
palmflow/
│
├── index.html                    # GitHub Pages entry point (Palmflow Neon)
│
├── build/                        # All three variants
│   ├── palmflow.html             # Original — fine glowing strings
│   ├── palmflow-neon.html        # Bold neon cables
│   └── palmflow-rope.html        # Thick braided rope
│
├── docs/
│   ├── HOW_IT_WORKS.md           # Technical deep dive
│   ├── VARIANTS.md               # Differences between the three builds
│   └── BUILD_LOG.md              # Full development journey
│
├── assets/                       # Screenshots, banner (coming soon)
│
├── .gitignore
├── LICENSE
└── README.md
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Hand Tracking | MediaPipe Hands v0.4 |
| Visual Rendering | p5.js 1.9.3 |
| Camera Access | WebRTC `getUserMedia` |
| Animation | `requestAnimationFrame` via p5 draw loop |
| Styling | Vanilla CSS + Google Fonts (Syne) |
| Hosting | GitHub Pages |

No build step. No npm. No frameworks. Pure browser.

---

## ✋ How It Works

MediaPipe detects **21 landmarks** on each hand — every fingertip, knuckle, and wrist — 30–60 times per second. Palmflow takes those coordinates and draws glowing curved strings between matching points on each hand using p5.js's `curveVertex()`.

Seven string pairs are rendered per frame:

| String | Left Hand | Right Hand |
|---|---|---|
| 1 | Thumb tip | Pinky tip |
| 2 | Index tip | Ring tip |
| 3 | Middle tip | Middle tip |
| 4 | Ring tip | Index tip |
| 5 | Pinky tip | Thumb tip |
| 6 | Wrist | Wrist |
| 7 | Index knuckle | Pinky knuckle |

Each string has multiple render layers — outer glow halo → coloured mid layer → bright white core — producing the luminous depth effect.

See [`docs/HOW_IT_WORKS.md`](./docs/HOW_IT_WORKS.md) for the full technical breakdown.

---

## 🎨 Variants

### 🌿 Palmflow (Default)
Fine glowing strings. Clean and elegant. Best for first impressions.
- Core line: `1.5px`
- Glow layers: 4 × `i*3px`

### ⚡ Palmflow Neon
Thick electric cables blazing with colour. Great for dark rooms and demos.
- Core line: `3px` + `8px` colour mid-layer
- Glow layers: 6 × `i*9px`

### 🪢 Palmflow Rope
Chunky braided ropes with an animated twist illusion. The most immersive variant.
- Core body: `22px`
- 3 animated braid strands with sine-wave perpendicular offsets
- Highlight edge: `2px`

See [`docs/VARIANTS.md`](./docs/VARIANTS.md) for a full side-by-side comparison.

---

## 📱 Mobile Support

Palmflow runs on mobile browsers (Chrome for Android, Safari for iOS) via the GitHub Pages link.

**Performance notes:**
- Desktop: 50–60 FPS
- Mid-range phone: 20–30 FPS (perfectly usable)
- Use **Palmflow** (default) for best mobile performance
- Neon and Rope variants are heavier — best on desktop

---

## 🤝 Contributing

Contributions welcome! Especially:

- Mobile performance optimisation
- New visual variants (fire, particles, constellations)
- Gesture recognition (fist, peace, pinch triggers)
- Sound reactivity

Please open an issue before submitting a PR.

---

## 👤 Author

**Naveen Manwani**  
Product Operations Engineer | AI Builder | Bengaluru 🇮🇳

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Naveen%20Manwani-blue?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/naveen-manwani-65491678/)
[![X](https://img.shields.io/badge/X-@naveenmanwani-black?style=flat-square&logo=x)](https://x.com/NaveenManwani17)

---

## 📄 License

MIT License — see [LICENSE](./LICENSE) for details.

---

Built with ❤️ by Naveen Manwani — May 2026
