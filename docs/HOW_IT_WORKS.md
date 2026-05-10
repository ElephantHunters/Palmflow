# 🔬 How Palmflow Works — Technical Deep Dive

## Overview

Palmflow is a single-file browser application with zero dependencies to install. It chains three technologies together:

```
Webcam → MediaPipe Hands → p5.js Renderer → Canvas Overlay
```

---

## 1. Camera Access

The browser requests webcam access using the WebRTC standard:

```javascript
navigator.mediaDevices.getUserMedia({ video: true })
```

MediaPipe's `Camera` utility wraps this and feeds each video frame into the hand tracking model at the webcam's native frame rate (typically 30fps).

The video element is CSS-mirrored (`transform: scaleX(-1)`) so it behaves like a mirror — natural for the user.

---

## 2. Hand Landmark Detection

MediaPipe Hands runs a two-stage ML pipeline entirely in the browser (no server calls):

1. **Palm detector** — finds bounding boxes for hands in the full frame
2. **Landmark model** — runs on the cropped hand region, returns 21 3D points

The 21 landmarks map to every joint:

```
0  = Wrist
1-4  = Thumb (MCP → tip)
5-8  = Index finger (MCP → tip)
9-12 = Middle finger (MCP → tip)
13-16 = Ring finger (MCP → tip)
17-20 = Pinky (MCP → tip)
```

Coordinates are normalised (0.0–1.0) relative to the image dimensions. Palmflow converts these to canvas pixels:

```javascript
function lm2px(lm) {
  return {
    x: (1 - lm.x) * canvasWidth,   // mirrored on X
    y: lm.y * canvasHeight,
  };
}
```

---

## 3. String Rendering (p5.js)

p5.js runs a `draw()` loop at 60fps. Each frame:

1. Canvas is cleared (`sk.clear()`)
2. If two hands are detected, 7 string pairs are drawn
3. Each string renders as multiple layered strokes — glow halo → colour body → white core
4. Sparkle nodes are placed at interpolated points along each curve
5. Particle system updates (sparkle bursts that drift upward)

### Curve Shape

Strings use p5's `curveVertex()` (Catmull-Rom spline) with a computed sag midpoint:

```javascript
const sag = sk.map(dist, 0, canvasWidth, 0, 40);
const mx = (x1 + x2) / 2 + sk.sin(t * 2) * 8;  // slight oscillation
const my = (y1 + y2) / 2 + sag;
```

This makes strings droop naturally with distance and animate subtly over time.

### Glow Effect

The bloom/glow is achieved by drawing the same curve multiple times with decreasing stroke weight and increasing opacity — no WebGL shaders required:

```javascript
for (let i = 4; i >= 1; i--) {
  sk.strokeWeight(i * 3);         // widest first
  sk.stroke(r, g, b, 18 * (5-i)); // transparent outer, solid inner
  drawCurve();
}
sk.strokeWeight(1.5);
sk.stroke(255, 255, 255, 220);    // bright white core
drawCurve();
```

---

## 4. Performance

| Component | Cost |
|---|---|
| MediaPipe inference | ~15–25ms per frame |
| p5.js render | ~2–5ms per frame |
| Total budget at 30fps | 33ms |

On desktop this runs comfortably at 50–60fps. On mobile, MediaPipe's WASM runtime is slower — expect 15–25fps on mid-range devices.

---

## 5. No API Key Required

Unlike Claudy, Palmflow uses no AI API. MediaPipe runs the hand detection model locally in the browser using WebAssembly (WASM) — the model weights are fetched from jsDelivr CDN on first load (~8MB) and cached by the browser thereafter.
