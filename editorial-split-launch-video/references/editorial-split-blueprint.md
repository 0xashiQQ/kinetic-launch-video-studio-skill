# Editorial Split Launch Video Blueprint

Complete end-to-end production specification for creating warm, non-AI-looking `1920x1080` (`30 fps`, `15–20 s`, `138.8 BPM`) editorial split-screen launch films in HyperFrames and GSAP without black-and-white AI slides, top/bottom framing bars, or closing URL clutter.

---

## 1. Scaffold & Project Setup

Initialize a clean HyperFrames project (`package.json`, `index.html`, `compositions/`, `assets/audio/`, `assets/sfx/`):

- Pin `"type": "module"` and scripts for `hyperframes preview`, `check`, `render`, and `share` (e.g., `npx --yes hyperframes@0.10.81`).
- In `index.html`, declare `data-resolution="landscape"`, `data-composition-variables` for the 4 color tokens + 2 fonts, `#root` with `data-composition-id="main"`, `data-start="0"`, `data-duration="17.5"`, `data-width="1920"`, `data-height="1080"`, and a `gsap.timeline({ paused: true })` stub (`window.__timelines["main"] = tl; tl.seek(0);`).
- Load `Plus Jakarta Sans` (`600;700`), `IBM Plex Mono` (`500;600`), `Roboto Flex Variable` (in the halftone/flex beat via `@fontsource-variable/roboto-flex`), and `gsap@3.15.0`.
- Keep all sub-compositions deterministic: never use unseeded `Math.random()`. Drive canvas and WebGL animations through GSAP property setters (`Object.defineProperty(driver, "t", ...)`), ending every `<script>` with `tl.seek(0); window.__timelines["<id>"] = tl;`.

---

## 2. Color System & Contrast Matrix (Strict WCAG AA)

Use **only** these 4 tokens—zero gradients, zero drop shadows, zero blue/cyan/purple glows, zero bordered UI cards:

| Token | Hex | Role | Approved Text Colors |
| --- | --- | --- | --- |
| **Warm Paper** | `#F2EFE9` | Primary bright ground & right-hand editorial panels | `#111311`, `#1D3128` |
| **Deep Forest** | `#1D3128` | Structural monoliths, left split panels, secondary pills | `#F2EFE9` |
| **Terracotta** | `#D94F2A` | Index blocks, leading wipe bars, single-accent highlights | `#111311` (`4.55:1`+) |
| **Deep Ink** | `#111311` | Display headlines, icons, small step blocks — **never** full-screen slide background | `#F2EFE9` (inside small icons/emblems only) |

---

## 3. Exact 7-Beat Split-Screen Recipe (`17.50 s`, `525` frames @ `30 fps`)

Cut tightly to `138.8 BPM` (`0.4323 s` / `12.97` frames per beat). Every beat opens crisp with zero black frames and ends with a zero-gap `0.30 s` `clip-path` curtain wipe (`16–20 px` solid leading edge) overlapping the next beat seam cleanly.

### Beat 01 — Bright Asymmetric Hook (`0.00–2.00 s`)
- **Layout:** `grid-template-columns: 1180px 740px`. Left Warm Paper (`#F2EFE9`) column with mono kicker (`28px`), stacked `214px` display headline (`"Your"` + overflow-hidden kinetic word slot swapping `keys -> vault -> chain` at `0.48s` and `1.02s`), and Deep Forest pill.
- **Right Monolith:** Terracotta (`#D94F2A`) stage with oversized low-opacity index (`01` at `560px`, `rgba(17,19,17,0.14)`), Deep Forest feature slab (`596x360`), and 3 bottom step bars rising synchronously with the word swaps (`0.54s`, `1.09s`).
- **Exit Wipe (`1.70–2.00 s`):** Vertical Raw Linen `clip-path: inset(100% 0% 0% 0%) -> inset(0% 0% 0% 0%)` with `18px` Deep Forest top leading bar (`power3.inOut`).

### Beat 02 — 12fps Stepped ASCII Field + Clear Window (`2.00–4.50 s`)
- **Canvas (`1920x1080`):** Draw a `20 x 12` grid (`CW = 96px`, `CH = 90px`) of domain tokens (`IBM Plex Mono 600 22px`) stepped deterministically at `12 fps` (`var step = Math.floor(t * 12)`).
- **Zero-Clip Clear Window Rule:** Position `#b2-window` strictly on cell boundaries (`left: 192px; top: 180px; width: 1536px; height: 720px;`, zero `y`-drift!) and in the canvas loop unconditionally `continue` when `r >= 2 && r <= 9 && c >= 2 && c <= 17`. That guarantees zero half-sliced glyphs along window edges.
- **Inside Window:** Left side reveals kicker + 2 clipped display lines (`148px`); right `420px` column holds a Terracotta `540px`-tall index block (`02`).
- **Exit Wipe (`2.20–2.50 s`):** Horizontal Deep Forest wipe (`inset(0% 100% 0% 0%) -> inset(0% 0% 0% 0%)`) with `16px` Terracotta right bar.

### Beat 03 — Sweeping Depth Numeral + Cutout (`4.50–7.00 s`)
- **Layout:** Deep Forest (`#1D3128`) full stage with giant `680px` metric (`rgba(242,239,233,0.14)`) sweeping right-to-left (`x: 180 -> -110`, `scale: 1.22 -> 0.94`).
- **Cutout Band:** Left-anchored (`left: 0; top: 325px; width: 1620px; height: 430px`) 2-column cutout (`340px` Terracotta index/spec block + Deep Forest clear band revealing headline words via staggered `0.09s` `caption-clip-wipe`).
- **Exit Wipe (`2.20–2.50 s`):** Vertical Raw Linen wipe with `20px` Terracotta top bar.

### Beat 04 — Split Monolith + Segmented Block Columns (`7.00–9.50 s`)
- **Layout:** `grid-template-columns: 650px 1270px`. Left Deep Forest monolith (`#1D3128`) with mono kicker, `118px` headline, and Terracotta outcome slab (`58px` mono).
- **Right Stage:** Warm Paper (`#F2EFE9`) chart of `12` columns (`gap: 16px`) built from `0px`-radius `32px`-tall segmented blocks stacking bottom-up left-to-right (`0.00–1.80s`), culminating in a Terracotta final column + outcome tag (`1.40s`). Note: keep first 3 columns visible at `t=0` so Frame 0 never triggers `blackdetect`.
- **Exit Wipe (`2.20–2.50 s`):** Horizontal Terracotta wipe with `16px` Deep Forest bar.

### Beat 05 — Dual-Block Color Split + Tracking Match Cut (`9.50–12.00 s`)
- **Layout:** `grid-template-columns: 1220px 700px`. Zero top/bottom ticker borders!
- **Left Stage:** Terracotta (`#D94F2A`) stage with oversized `540px` ghost ratio (`1:1`), mono kicker, and `138px` stacked titles using a `cubic-bezier(0.85, 0, 0.15, 1)` solver expanding `letter-spacing` from `-0.045em -> 0em` and `scale` from `0.94 -> 1.00` over `0.00–1.65s`.
- **Right Dual Blocks:** Two `540px`-tall stacked panels (`#1D3128` top + `#F2EFE9` bottom, zero border lines) clipping open vertically in opposition (`0.00–0.42s`).
- **Exit Wipe (`2.20–2.50 s`):** Horizontal Raw Linen wipe (`inset(0% 0% 0% 100%) -> inset(0% 0% 0% 0%)`) with `16px` Deep Forest left bar.

### Beat 06 — Monochrome WebGL Halftone + Variable Font Flex (`12.00–14.50 s`)
- **WebGL Halftone (`1920x1080`, `preserveDrawingBuffer: true`):** Compute simplex-noise dots on a `40px` cell grid (`uCell = 40.0`). Unconditionally return background `#F2EFE9` (`vec3(0.949, 0.937, 0.914)`) for `cell.x >= 2.0 && cell.x <= 34.0 && cell.y >= 3.0 && cell.y <= 23.0` to carve a razor-clean clear stage (`left: 80px; top: 120px; width: 1320px; height: 840px;`) with zero half-sliced circles.
- **Variable Font Flex:** Split headline characters into spans (`Roboto Flex Variable`) and animate `"wght" 220 -> 880` and `"wdth" 60 -> 116` with `0.03s` per-character stagger (`0.85s` carve curve), followed by two `caption-clip-wipe` capability blocks (`0.42s`, `0.56s`).

### Beat 07 — 8-Column Bar Cascade + Split Brand Lockup (`14.50–17.50 s`)
- **Phase A (`0.00–0.40 s`):** 8 vertical columns (`grid-template-columns: repeat(8, 1fr)`) alternating Deep Forest, Terracotta, and Raw Linen dropping from `top center` (`scaleY: 0.02 -> 1`, `power4.inOut`, `bar 0` starts at `0.35` so Frame 0 is never dark).
- **Phase B (`0.40–3.00 s`, `data-hold="true"`):** `grid-template-columns: 730px 28px 1162px`:
  - **Left (`730px` Deep Forest):** Ghost monogram + centered `280x280` framed SVG brand emblem (`1:1` aspect ratio, no squishing).
  - **Center (`28px`):** Solid Terracotta vertical seam (`scaleY: 0.35 -> 1`).
  - **Right (`1162px` Warm Paper):** Mono subtitle + stacked wordmark (`214px` / `184px`) + 2 solid capability pills (`Terracotta` + `Deep Forest`). **No `<hr>` rule lines and no closing URL text unless explicitly requested.**

---

## 4. 3-Track Audio & SFX Discipline

Keep each `<audio class="clip">` strictly non-overlapping within its `data-track-index`:

1. **Track 1 (`data-track-index="1"`):** BPM-matched music bed (`0.00 -> 17.50s`, `data-volume="1.05"`, `data-fade-out="0.4"`).
2. **Track 2 (`data-track-index="2"`):** Primary wipe whooshes (`0.57s` each at `1.70s`, `4.20s`, `6.70s`, `9.60s`, `11.70s`), riser (`13.20s`), and impact bass hits (`0.00s`, `8.25s`, `14.88s` — peak 1 frame after visual cascade/lockup).
3. **Track 3 (`data-track-index="3"`):** Micro-accents (`click` on Beat 01 swaps at `0.54s`/`1.09s`, `digital-glitch-short` at `2.00s`, `pop` at `4.52s`/`12.02s`, `shutter-hit` at `7.00s`/`9.50s`/`14.50s`).

Target `-14.4 LUFS` integrated loudness and `<= -1.0 dBFS` true peak.

---

## 5. Mandatory Verification Gate

Run all checks after rendering `npx hyperframes render`:

1. **HyperFrames Strict Audit:**
   ```powershell
   npx hyperframes check --json --strict --samples 20 --at-transitions --snapshots --no-cache
   ```
   Require `ok: true`, `0` errors, `0` warnings, `0` overlaps, full WCAG AA contrast.
2. **FFmpeg & FFprobe Verification:**
   ```powershell
   Get-FileHash -Algorithm SHA256 .\<output>.mp4
   ffprobe -v error -show_format -show_streams .\<output>.mp4
   ffmpeg -i .\<output>.mp4 -vf "blackdetect=d=0.03:pix_th=0.10" -an -f null -
   ffmpeg -i .\<output>.mp4 -af ebur128=peak=true -f null -
   ```
   Confirm `1920x1080`, `30/1 fps`, `h264` + `aac` `48000 Hz` stereo, `0` dark segments, `-14 LUFS` (+/- 1 LU), `<= -1.0 dBFS` peak.
3. **Visual Frame Inspection:** Generate `final-overview-sheet.jpg` + key transition/edge stills (Beat 01 Frame 0, Beat 02 ASCII clear-window edges, Beat 05 split blocks, Beat 06 halftone window edges, Beat 07 cascade & end lockup) AND inspect the MP4 at `1 fps`. Reject any cropped text, edge-sliced glyphs/dots, dark frames, top/bottom framing lines, black-and-white slides, or unrequested URLs. Note clearly if audio was not auditioned by human ear.
