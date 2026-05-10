# 🎨 Palmflow Variants

Three visual styles, same hand tracking core. Pick the one that fits your vibe.

---

## 🌿 Palmflow (Default)

**File:** `build/palmflow.html` · `index.html`

Fine, luminous strings. Clean and elegant. The most faithful to the cat's cradle reference.

| Parameter | Value |
|---|---|
| Glow layers | 4 |
| Glow weight | `i × 3px` |
| Core line | `1.5px` white |
| Sparkle size | `2px` base |
| Best for | First impressions, mobile |

---

## ⚡ Palmflow Neon

**File:** `build/palmflow-neon.html`

High-voltage neon cables. Thick, blazing, electric. Great for dark rooms and stage demos.

| Parameter | Value |
|---|---|
| Glow layers | 6 |
| Glow weight | `i × 9px` |
| Colour mid layer | `8px` |
| Core line | `3px` white |
| Sparkle size | `6px` base |
| Best for | Demos, dark environments |

---

## 🪢 Palmflow Rope

**File:** `build/palmflow-rope.html`

Chunky braided ropes with a live twist animation. The most physically immersive variant.

| Parameter | Value |
|---|---|
| Glow halo | 5 layers × `i × 16px` |
| Dark shadow base | `22px` |
| Colour body | `16px` |
| Braid strands | 3 animated sine-wave offsets |
| Highlight edge | `2px` white |
| Sparkle size | `10px` base |
| Best for | Desktop, immersive installations |

### How the braid effect works

Three thin strands (`4px` each) are drawn on top of the rope body. Each strand is offset perpendicularly using a sine wave that advances with time — creating the illusion of twist:

```javascript
const twist = sk.sin(frac * TWO_PI * 2 + t * 4 + phase) * amplitude;
vertex(bx + cos(angle) * twist, by + sin(angle) * twist);
```

As your hands move and the time variable `t` increments, the braid appears to rotate around the rope.

---

## Side-by-Side Comparison

| Feature | Default | Neon | Rope |
|---|---|---|---|
| Line thickness | Thin | Medium-thick | Very thick |
| Glow spread | Tight | Wide | Very wide |
| Braid detail | ❌ | ❌ | ✅ |
| Mobile friendly | ✅ Best | ⚠️ OK | ⚠️ OK |
| Visual impact | Elegant | Bold | Immersive |
