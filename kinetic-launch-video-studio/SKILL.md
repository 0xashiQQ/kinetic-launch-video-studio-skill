---
name: kinetic-launch-video-studio
description: Create high-velocity, beat-locked kinetic launch and product preview videos in HyperFrames and GSAP across curated multi-palette vibes (electric blue, pure green, mixed duotone, or brand-matched themes), with hype-matched real product footage, sharp designer typography, and synced SFX. Use when asked for a high-energy launch video in a custom color vibe without altering the original orange poster skill.
example-prompt: Make a fast, high-energy 45-60s product launch video in a pure green or electric blue vibe with mixed accent pops, sharp typography, beat-locked swipes, and real app footage styled to match the video energy.
---

# Kinetic Launch Video Studio (Multi-Palette & Footage-First)

Produce a high-velocity, beat-locked editorial × terminal launch film (`1920x1080`, `30 fps`, H.264 `yuv420p`) in HyperFrames and GSAP with selectable designer color vibes (Electric Blue, Pure Emerald Green, Mixed Duotone, or Brand-Adaptive) and **real product footage engineered to fit the film's hype, palette, and motion language**.

Before authoring, read [references/palette-matrix-and-footage-craft.md](references/palette-matrix-and-footage-craft.md) for the exact CSS palette presets, font pairings, footage theme-alignment & bezel grading recipes, beat-grid math, and SFX lane templates. Also read `hyperframes` and `hyperframes-cli` if available.

## 1. Choose & Lock a Designer Palette (No AI Gradient Slop)

Pick **one** structured 3-to-4-token palette from [references/palette-matrix-and-footage-craft.md](references/palette-matrix-and-footage-craft.md) before writing CSS—never stack random neon purple/cyan glows or muddy multi-color rainbows:

- **Vibe A — Electric Cobalt (Blue Vibe):** Ice Paper (`#EDF2FA`), Midnight Ink (`#070B14`), Cobalt Signal (`#1D5BFF`), optional Cyan Telemetry (`#00D2FF` for small badges/rules only).
- **Vibe B — Pure Emerald (Green Vibe):** Mint Chalk (`#EEF5EE`), Deep Forest Ink (`#06120B`), Pure Emerald (`#00D65B`), optional Volt Pop (`#9DFF4A` for live confirmation chips only).
- **Vibe C — Mixed Editorial Duotone (Two-Color Contrast):**
  - *Cobalt × Signal Orange:* Warm Chalk (`#F4F1EA`), Ink (`#0A0D14`), Cobalt (`#1D5BFF`) primary + Signal Orange (`#FF5C1A`) punch/CTA.
  - *Emerald × Crimson Terminal:* Paper (`#F2F4EF`), Ink (`#090D0A`), Emerald (`#00D65B`) settled/positive + Crimson (`#FF3B30`) urgent/hook.
- **Vibe D — Product-Adaptive:** Derive `--accent` from the product's primary brand hue, anchored by a high-contrast dark ink (`#090B10`) and crisp paper (`#F2F3F0`), verifying `>= 4.5:1` contrast on every surface.

**Palette pacing rule:** Alternate surface polarity across cuts (`Accent -> Paper -> Ink -> Paper -> Accent` in the hook; Paper/Ink splits with Accent shadow blocks in the acts; rapid polarity flips in the bridge and recap) so the chosen vibe feels kinetic rather than monotonous.

## 2. Designer Typography & Print-Terminal Craft

Never fall back to system Arial/Roboto/Inter defaults. Bundle local `.woff2` files in `assets/fonts/`:
- **Display:** `Archivo` variable (`wght 900`, `wdth 125`, `letter-spacing: -0.045em`, `line-height: 0.82`, uppercase) or `Syne` ExtraBold (`800`).
- **Editorial Contrast:** `Instrument Serif` Italic (`line-height: 0.84`, tight tracking) for human punch words inside headlines.
- **Terminal Metadata & Counters:** `DM Mono` 500 or `JetBrains Mono` 500 (`letter-spacing: 0.09em`, uppercase) for chapter slugs (`01`..`08`), stats, and issue tags.
- **Surface Tactility:** Subtle grain overlay (`opacity: 0.45–0.50`), radial halftone dot fields, corner registration crosshairs (`.reg`), hairline rules, `4px` hard borders, and hard offset shadows (`20px 20px 0 var(--accent)`).
- **Edge-Fit Discipline:** Keep `4`-line `.exp` headlines inside narrow split panels (`~640px` wide) at `<= 94px` and inspect full-resolution PNG/MP4 frames so zero letters clip or touch borders.
- **Display Punctuation Rule:** Never place trailing periods (`.`) on short display words, stacked headlines, or short sentences (e.g. `YOUR KEYS` / `ONE TAP`, never `YOUR KEYS.` / `ONE TAP.`). Numeric index markers (`01.`, `02.`, `03.`, `1.`, `2.`, `3.`) may keep periods.

## 3. Making Real Footage Fit the Video Style & Hype (Mandatory)

Raw screen recordings must feel **native** to the poster world and match its tempo—never paste an uncropped, mismatched browser window onto a flat background:

1. **Theme & Viewport Alignment Before Capture:**
   - Switch the live product/app to match the film's polarity (`dark` mode `#070B14`/`#06120B` or clean high-contrast light matching `--paper`), capture at plate-matched dimensions (e.g. `1280x920` or `1160x920` for split `.view` plates; `1920x1080` for full-bleed acts), and crop out browser tabs, address bars, bookmarks, and OS taskbars.
   - Trim playback offsets so pre-sync `"Loading..."` spinners or stale/failed rows never appear; start cleanly on settled `HardFinal` states.
2. **Hard-Framed Bezel & Kinetic Entrance (`object-fit: contain`):**
   - Mount every clip inside `.shot > .view > .cam > video` with `object-fit: contain; object-position: center;` (zero cropped modals, headers, sidebars, or table columns) and keep GSAP scale subtle (`1.00x`–`1.08x` on UI plates) so 100% of every button and proof stays inside `.view`.
   - When using a `1920x1080` full-bleed UI shot with a bottom `.band` (e.g. `132px`–`178px`), size the video container above the band (`height: calc(100% - bandHeight)`) so no table rows are covered.
   - Style `.view` with a crisp `4px solid var(--ink)` border, hard offset shadow (`22px 22px 0 var(--accent)` on paper/ink plates, or `var(--ink)` on accent plates), and a `clip-path` wipe or `expo.out` entrance synced to a `whoosh-short` or `shutter-hit` cue.
3. **Live Execution & 100-Proof Cascade Templates:**
   - Record real live transactions executing end-to-end on camera (never fake mocks), followed by settled wallet `Activity` & `Holdings` and our own Explorer `/scan` proofs (zero strangers' network noise).
   - For high-throughput stress tests, pair `50–100` real `/scan?query=<tx_id>` `HardFinal` proof cards into a `~5.6s` rapid-fire cascade (`50` paired cuts `TX 001–002`..`TX 099–100`, `0` black frames) alongside the `8`-plate macro recap template.

## 4. Beat-Locked Story Arc & Audio Lanes

Compute exact frame-rounded beat timestamps from the music track's real BPM (`beat_sec = 60 / BPM`):

1. **Benefit-First Cold Open (3.5–4.5 s, 5 fast beats):** Start **hot on frame 0** (never fade from black). Lead with what the user gets (`YOUR KEYS.` -> `ONE TAP.` -> `PRODUCT NAME`), never internal blockchain/plumbing states (`pending -> confirmed`).
2. **Alternating Product Acts (4–6 scenes):** Alternate **Poster Split** (bold type + hard-framed `.view` plate) and **Full-Bleed UI + Accent Band** (bottom `178px` band with vertical index rail and phase text synced to live clicks).
3. **4-Beat Riser Bridge (1.8–2.0 s):** Layer a `~3.3 s` audio riser over 4 alternating `Ink / Accent` beat plates with a segmented progress bar (`1/4`..`4/4`), cresting directly into Recap.
4. **Rapid Macro Recap (5–6 s, 8 plates):** Cycle `01`..`08` every 1–2 beats across all palette tokens with giant watermark numbers, single-verb titles, mono stat lines, and zoomed UI macro plates.
5. **Held Index Endcard (3.5–4.0 s):** Clean Paper lockup with brand mark, short tagline, animated rule, and `01..08` chapter index held long enough to read.
6. **Hard Cuts & Clean Audio:** Switch sibling `.shot` states `0.02 s` before beat boundaries via `tl.set(..., { opacity: ... })` so `0` black seam frames occur. Keep BGM on lane `3`, riser on lane `10`, and non-overlapping one-shot SFX on lanes `4–7` targeting `-16 LUFS` integrated loudness and `<= -1.0 dBFS` true peak.

## 5. Verification Gate Before Delivery

1. Run `npx hyperframes lint --json` and `npx hyperframes check --json` (`0` errors across runtime, layout, contrast, craft, and audio; document any intentionally brief hook micro-type warnings backed by held endcard text).
2. Render with `--quality delivery --video-frame-format png`.
3. Verify the final MP4 with `ffprobe` (`1920x1080`, `30 fps` CFR, `yuv420p`, H.264 + AAC `48 kHz`), `ffmpeg blackdetect` (`0` black segments), `ffmpeg ebur128` + `hyperframes audio --json` (`~ -16 LUFS`, `<= -1.0 dBFS` peak, `0` clipping), and visual inspection of full-res edge/footage frames.
4. Confirm workspace/database isolation hashes and zero leaked keys/secrets in any frame.
