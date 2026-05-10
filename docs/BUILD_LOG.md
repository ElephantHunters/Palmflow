# 📓 Build Log — Palmflow

A record of how Palmflow went from a viral Instagram post to a polished GitHub Pages project.

---

## 🌱 Origin — May 2026

Spotted a viral Instagram reel by `@bibi_syedaa` showing a cat's cradle string animation using MediaPipe and p5.js, overlaid on a webcam feed. The caption included the Claude prompt used to generate it.

**The idea:** take that prompt, extend it, polish it, and ship it as a proper open-source project with multiple visual variants.

---

## v1 — Initial Build

Built with Claude (Anthropic) as a single HTML file.

**Core architecture decisions:**
- Single-file HTML — no build step, no npm, instant shareable
- p5.js instance mode — cleaner than global mode for embedded canvas
- MediaPipe Camera utility — handles the frame loop cleanly
- CSS `scaleX(-1)` mirror — natural webcam feel

**String system:** 7 pairs connecting fingertips and knuckles across both hands using Catmull-Rom splines with computed sag.

**Glow effect:** Multi-layer stroke approach — no WebGL required, runs on any browser.

---

## v2 — Thickness Variants

User feedback: "can we increase the thickness of the lines?"

Created two variants from the base:

**Neon Cables** — tripled glow layer weight (`i*3` → `i*9`), added 8px colour mid-layer, boosted sparkle nodes.

**Rope** — replaced the entire `drawGlowString()` function with a 5-layer rope renderer including animated braid strands using sine-wave perpendicular offsets.

---

## v3 — Naming

Original name "Cat's Cradle" gave away the algorithm. Renamed to **Palmflow** — mystical, simple, descriptive without being technical.

All three variants renamed and UI copy updated.

---

## v4 — GitHub Pages Setup

Restructured into a proper repo:
- `index.html` at root for GitHub Pages
- `build/` for all three variants
- `docs/` for technical documentation
- `README.md` matching Claudy repo quality standard

---

## What's Next

- [ ] Mobile performance mode (fewer strings at small viewport)
- [ ] New variants: fire trails, constellation mode, particle attractor
- [ ] Gesture triggers (fist = colour shift, pinch = burst)
- [ ] Sound reactivity using Web Audio API
