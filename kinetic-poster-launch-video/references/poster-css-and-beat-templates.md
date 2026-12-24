# Poster CSS, Camera Framing & Beat-Grid Reference

Read this reference before writing `index.html` and `compositions/s01..s08.html`.

## 1. Core CSS Design Tokens & Print Ornaments

```css
:root {
  --bone: #F1ECE0;
  --ink: #0C0C0B;
  --flame: #FF4A1C;
}

.exp {
  font-family: 'Archivo', 'Arial Black', sans-serif;
  font-variation-settings: 'wght' 900, 'wdth' 125;
  font-weight: 900;
  font-stretch: 125%;
  letter-spacing: -0.045em;
  line-height: 0.82;
  white-space: nowrap;
  text-transform: uppercase;
}
.serif {
  font-family: 'Instrument Serif', Georgia, serif;
  font-style: italic;
  font-weight: 400;
  letter-spacing: -0.02em;
  line-height: 0.84;
  white-space: nowrap;
}
.mono {
  font-family: 'DM Mono', monospace;
  font-weight: 500;
  letter-spacing: 0.09em;
  text-transform: uppercase;
  line-height: 1;
  white-space: nowrap;
}

/* Tactile print layer */
.grain {
  position: absolute; inset: 0;
  background-image: url('assets/brand/grain.png');
  background-size: 384px 384px;
  opacity: 0.5;
  pointer-events: none;
  z-index: 90;
}

/* Corner registration crosshairs */
.reg { position: absolute; width: 34px; height: 34px; z-index: 46; }
.reg::before, .reg::after { content: ''; position: absolute; background: currentColor; }
.reg::before { left: 16px; top: 0; width: 2px; height: 34px; }
.reg::after { left: 0; top: 16px; width: 34px; height: 2px; }

/* Halftone dot field */
.halftone { position: absolute; border-radius: 50%; pointer-events: none; }
.hl-ink {
  background-image: radial-gradient(circle at center, #0C0C0B 2.6px, transparent 3.1px);
  background-size: 16px 16px;
  -webkit-mask-image: radial-gradient(circle at 50% 50%, #000 32%, transparent 68%);
  mask-image: radial-gradient(circle at 50% 50%, #000 32%, transparent 68%);
}
```

> **Edge-fit rule:** In narrow poster split panels (e.g., `644px` wide), keep `4`-line `.exp` headlines at `<= 94px` and inspect full-resolution rendered frames so no glyph touches the panel border.

## 2. Seamless UI Footage Framing & Harmonization

To prevent real product captures from looking pasted-on inside the editorial palette:

1. **Capture hygiene:**
   - Hide browser tab bars, OS titlebars, and bookmarks (`headless` or chromeless viewport at `1920x1080` or crisp `1280x720` scaled cleanly).
   - Enable the app's native dark theme (matching `--ink` `#0C0C0B`) or clean paper light theme (matching `--bone` `#F1ECE0`).
   - Record with centered, generous padding around modals/buttons so `1.15x–1.65x` camera pans never expose blank margins.
2. **Stage & container styling:**
   ```css
   .view {
     position: absolute;
     overflow: hidden;
     background: #0C0C0B;
     border: 4px solid #0C0C0B;
     box-shadow: 22px 22px 0 #FF4A1C; /* or #0C0C0B on flame panels */
   }
   .cam { position: absolute; left: 0; top: 0; width: 1920px; height: 1080px; transform-origin: 0 0; }
   .cam video {
     position: absolute; left: 0; top: 0; width: 1920px; height: 1080px;
     display: block; object-fit: cover;
     /* Optional subtle grade to harmonize cold grays into deep ink without hurting legibility: */
     filter: contrast(1.04) saturate(0.95);
   }
   /* Subtle inner edge vignette so clip borders sit flush inside the bezel */
   .view::after {
     content: ''; position: absolute; inset: 0; pointer-events: none;
     box-shadow: inset 0 0 0 1px rgba(241, 236, 224, 0.08);
   }
   ```
3. **Kinetic card/split entrances:**
   - Slide or clip-wipe `.view` or `.band` in over `0.24s–0.36s` (`expo.out`) on scene entry, paired with a `whoosh-short` or `shutter-hit` SFX on the exact cut timestamp.

## 3. Beat-Grid & Zero-Black-Seam Cut Pattern

For `BPM = 129`:
- `1 beat = 60 / 129 = 0.465116 s` (`~14 frames` at `30 fps`, rounded to exact frame multiples like `0.4667`, `0.9333`, `1.8667`, `2.8000`, `3.7333`).
- Start `tl` for beat 1 at `0` **with the first element already opaque** (animate `scale: 1.16 -> 1`, `skewX: -5 -> 0` from `t = 0` so frame 0 is never dark).
- Switch intra-scene shots cleanly `0.02 s` before the cut:
  ```js
  gsap.set('#shot-b', { opacity: 0 });
  tl.set('#shot-a', { opacity: 0 }, cutTime - 0.02);
  tl.set('#shot-b', { opacity: 1 }, cutTime - 0.02);
  ```

## 4. Non-Overlapping SFX Lane Allocation

Keep every `<audio class="clip">` in root `index.html`:
- **Lane 3:** BGM (`volume: 0.90–0.92`, full duration with natural fade tail).
- **Lanes 4–7:** One-shot SFX (`impact-bass-1` `.36` on hook/recap/endcard drops; `shutter-hit` `.24` and `whoosh` / `whoosh-short` `.24` on scene cuts; `glitch-snap` `.20` on fast inversions; `click` / `click-soft` `.30` on real UI clicks; `pop` `.24–.28` on stat chips; `ping` `.22` on settled confirmations). Check that no two clips on the same `data-track-index` overlap in `[data-start, data-start + data-duration]`.
- **Lane 10:** Riser (`~3.3 s`, `volume: 0.30`) timed so its peak hits the exact recap impact beat.
