# Multi-Palette Tokens, Typography & Footage-Matching Reference

Read this reference before authoring `index.html` and `compositions/s01..s08.html`.

## 1. Curated Designer Palette Presets

Choose **one** preset per video and declare its tokens in `:root`:

```css
/* PRESET A: Electric Cobalt (Blue Vibe — AI / Infra / Fintech) */
:root {
  --paper: #EDF2FA;
  --ink: #070B14;
  --accent: #1D5BFF;
  --accent-2: #00D2FF; /* hairline badges & mono highlights only */
}

/* PRESET B: Pure Emerald (Green Vibe — DeFi / Terminal / CLI) */
/*
:root {
  --paper: #EEF5EE;
  --ink: #06120B;
  --accent: #00D65B;
  --accent-2: #9DFF4A;
}
*/

/* PRESET C1: Mixed Duotone — Cobalt x Signal Orange */
/*
:root {
  --paper: #F4F1EA;
  --ink: #0A0D14;
  --accent: #1D5BFF;
  --accent-2: #FF5C1A;
}
*/

/* PRESET C2: Mixed Duotone — Emerald x Crimson Terminal */
/*
:root {
  --paper: #F2F4EF;
  --ink: #090D0A;
  --accent: #00D65B;
  --accent-2: #FF3B30;
}
*/
```

> **Contrast check:** Pair `--ink` text on `--paper`, `--paper` text on `--ink`, and dark `--ink` text on high-luminance accents (`#00D65B`, `#00D2FF`, `#9DFF4A`) or crisp white/paper `#F4F1EA` text on deep `#1D5BFF` Cobalt so every headline passes `>= 4.5:1` contrast.

## 2. Typography & Tactile Print Tokens

```css
.exp {
  font-family: 'Archivo', 'Syne', 'Arial Black', sans-serif;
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
  font-family: 'DM Mono', 'JetBrains Mono', monospace;
  font-weight: 500;
  letter-spacing: 0.09em;
  text-transform: uppercase;
  line-height: 1;
  white-space: nowrap;
}

.grain {
  position: absolute; inset: 0;
  background-image: url('assets/brand/grain.png');
  background-size: 384px 384px;
  opacity: 0.48;
  pointer-events: none;
  z-index: 90;
}

.reg { position: absolute; width: 34px; height: 34px; z-index: 46; }
.reg::before, .reg::after { content: ''; position: absolute; background: currentColor; }
.reg::before { left: 16px; top: 0; width: 2px; height: 34px; }
.reg::after { left: 0; top: 16px; width: 34px; height: 2px; }

.hl-ink {
  background-image: radial-gradient(circle at center, var(--ink) 2.6px, transparent 3.1px);
  background-size: 16px 16px;
  -webkit-mask-image: radial-gradient(circle at 50% 50%, #000 32%, transparent 68%);
  mask-image: radial-gradient(circle at 50% 50%, #000 32%, transparent 68%);
}
```

## 3. Hype-Matched Real Footage Integration

```css
.view {
  position: absolute;
  overflow: hidden;
  background: var(--ink);
  border: 4px solid var(--ink);
  box-shadow: 22px 22px 0 var(--accent);
}
.panel-accent .view {
  box-shadow: 22px 22px 0 var(--ink);
}
.cam {
  position: absolute; left: 0; top: 0;
  width: 1920px; height: 1080px;
  transform-origin: 0 0;
}
.cam video {
  position: absolute; left: 0; top: 0;
  width: 1920px; height: 1080px;
  display: block; object-fit: cover;
  /* Lock mismatched gray/slate app backgrounds into --ink while keeping live text razor-sharp */
  filter: contrast(1.06) brightness(0.98) saturate(0.96);
}
/* Subtle vignette + crisp inner rim so footage seats seamlessly inside the poster bezel */
.view::after {
  content: '';
  position: absolute; inset: 0;
  pointer-events: none;
  box-shadow:
    inset 0 0 0 1px rgba(255, 255, 255, 0.08),
    inset 0 0 42px rgba(7, 11, 20, 0.28);
}
```

### Kinetic Footage Entrance Pattern (GSAP)

```js
// Enter the styled UI bezel on the exact scene cut so footage moves with the headline hype
gsap.from('.view', {
  clipPath: 'inset(0 100% 0 0)',
  duration: 0.28,
  ease: 'expo.out'
});

// Zero-black-seam intra-scene shot cut (switch 0.02s before the beat boundary)
gsap.set('#shot-b', { opacity: 0 });
tl.set('#shot-a', { opacity: 0 }, cutTime - 0.02);
tl.set('#shot-b', { opacity: 1 }, cutTime - 0.02);
```

## 4. Beat-Grid & Non-Overlapping SFX Lanes

- Compute `beat = 60 / BPM` from `ffprobe` / beat-detection of the chosen BGM and round each cut to exact `30 fps` frame steps (`Math.round(t * 30) / 30`).
- Keep root `<audio class="clip">` tracks non-overlapping per lane:
  - **Lane 3:** BGM (`volume: 0.90–0.92`, fade out cleanly on the last `0.8s–1.2s`).
  - **Lanes 4–7:** One-shots (`impact-bass`, `shutter-hit`, `glitch-snap`, `whoosh-short`, `click`, `pop`, `ping`) strictly separated per lane (`next.start >= prev.start + prev.duration`).
  - **Lane 10:** Riser (`~3.3 s`, `volume: 0.30`) peaking on the exact recap drop beat.
- Verify mix via `ffmpeg ebur128=peak=true` (`-16 LUFS` target, `<= -1.0 dBFS` true peak, `0` clipping) and `ffmpeg blackdetect=d=0.05:pix_th=0.02` (`0` black segments).
