---
name: kinetic-poster-launch-video
description: Create high-velocity, beat-locked editorial print-poster x terminal product launch videos in HyperFrames and GSAP, with bold 3-color typography, kinetic swipes, synced SFX, and seamlessly styled real product footage. Use when the user asks for a launch film, product intro, or preview video in this style.
example-prompt: Make a fast, punchy 45-60s launch intro video for my product in the editorial print-poster x terminal style, with bold swipes, custom typography, beat-synced SFX, and real app captures that fit seamlessly into the visual theme.
---

# Kinetic Poster Launch Video

Produce a high-velocity, editorial print-poster x trading-terminal launch film (`1920x1080`, `30 fps`, H.264 `yuv420p`) in HyperFrames + GSAP where real product footage sits inside a bold 3-color typographic poster system cut strictly on a music beat grid.

Before authoring, read [references/poster-css-and-beat-templates.md](references/poster-css-and-beat-templates.md) for the exact CSS print tokens, typography settings, camera stage math, footage-styling rules, and SFX lane patterns. Also read the `hyperframes` and `hyperframes-cli` skills if available.

## 1. Visual Identity (Never Default AI Gradient Slop)

- **Strict 3-color palette:** Pick 1 warm paper neutral (`#F1ECE0` Bone), 1 deep charcoal (`#0C0C0B` Ink), and 1 high-voltage accent (`#FF4A1C` Flame, or a product-matched signature accent). Do not add purple/cyan glows or extra decorative colors.
- **Editorial font pairing (local `.woff2` files, never system defaults):**
  - Display: `Archivo` variable (`wght 900`, `wdth 125`, `letter-spacing: -0.045em`, `line-height: 0.82`, uppercase).
  - Human accent: `Instrument Serif` Italic (`line-height: 0.84`, tight tracking).
  - Metadata & index slugs: `DM Mono` 500 (`letter-spacing: 0.09em`, uppercase).
- **Tactile print ornaments:** Subtle tiled film grain (`opacity: 0.5`), radial halftone dot fields, corner registration crosshairs (`.reg`), top issue slug (`PRODUCT — ISSUE 01`), rotated stamp badges, `4px` hard borders, and `22px 22px 0` hard offset shadows.
- **Display Punctuation Rule:** Never place trailing periods (`.`) on short display words, stacked headlines, or short sentences (e.g. `YOUR KEYS` / `CREATE` / `SEND`, never `YOUR KEYS.` / `CREATE.` / `SEND.`). Numeric index markers (`01.`, `02.`, `03.`, `1.`, `2.`, `3.`) may keep periods.

## 2. Beat-Locked Story Arc & Pacing

Compute exact frame-aligned durations from the BGM tempo (`beat_sec = 60 / BPM`; e.g., `129 BPM` = `0.465116 s/beat`, aligned to `30 fps` frames).

1. **Cold-Open Typographic Hook (3.5–4.5 s, 5 fast beats):**
   - Start **hot on frame 0** (scale/skew slam already visible, never fade from black).
   - Alternate `Flame -> Bone -> Ink -> Bone -> Flame` across 3–5 ultra-short claims (`YOUR KEYS.` -> `YOUR COINS.` -> `ONE APP.` -> `ONE TAP.` -> `PRODUCT TITLE`).
   - Show product benefits upfront; never waste opening beats on internal blockchain mechanics (such as generic `pending -> confirmed` states).
2. **Product Proof Acts (4–6 scenes, alternating layouts):**
   - Alternate **Poster Split** (bold left/right type + offset-shadowed UI plate) and **Full-Bleed UI + Sliding Accent Band** (bottom `178px` band with vertical rail slug and 1–3 phase swaps synced to UI clicks).
   - Every headline states the user move or outcome (`01 LOCAL VAULT`, `02 SEND`, `03 VERIFY`, `04 CONVERT`, `05 SWAP`, `08 AGENT`).
3. **4-Beat Crescendo Bridge (1.8–2.0 s):**
   - Layer a `~3.3 s` audio riser underneath 4 alternating `Ink / Flame` single-word beat plates with a segmented bottom progress meter (`1/4` to `4/4`), cresting on the cut into Recap.
4. **Rapid Macro Recap (5–6 s, 8 plates):**
   - Cycle `01`..`08` every 1–2 beats (`Flame / Ink / Bone`) with giant watermark index (`01`), single verb (`CREATE.`, `SEND.`, `SWAP.`), mono stat line, and tightly zoomed `1.4x–1.7x` UI macro card.
5. **Index Endcard (3.5–4.0 s):**
   - Clean Bone poster lockup with brand badge, tagline (`One app. Eight moves.`), animated horizontal rule, and `01..08` chapter index columns held long enough to read comfortably.

## 3. Seamless Real-Footage Integration (Critical)

Real product video must **belong** to the poster world rather than looking like an unstyled raw screen recording pasted on top:

- **Capture to fit the video style:** Before recording, match the app theme to the film (`dark` `#0C0C0B` or clean high-contrast light matching `#F1ECE0`), zoom UI comfortably (`110%–125%`), and crop out browser tabs, bookmarks, OS taskbars, and empty margins so only the live product surface enters `.cam`.
- **Frame & grade the footage container:**
  - Wrap every clip in `.view > .cam > video` (`1920x1080` stage inside `overflow: hidden`), animating **only** `x`, `y`, and `scale` with GSAP—never stretch or letterbox.
  - Harmonize clip tone inside `.view` so mismatched gray/blue UI backgrounds blend into `#0C0C0B` Ink (e.g., subtle contrast/brightness calibration, crisp `4px` border + `22px` offset shadow or `6px` accent divider edge, and inner vignette/grain integration) while keeping live text, numbers, and proofs crisp and un-faked.
  - Animate the `.view` plate entrance on scene cuts (slide/wipe or sharp scale-snap) so the footage shares the same kinetic energy as the type.
- **Zero faked product data:** Every UI screen, balance, and transaction shown must come from real, un-edited app/CLI captures.

## 4. Motion & Audio Craft

- **Hard beat cuts (zero black seam dips):** Set sibling shots with `gsap.set(..., { opacity: 0 })` and switch visibility with `tl.set` `0.02 s` before each beat cut so exactly one opaque state renders on every frame.
- **Punchy easing:** `expo.out` / `power4.out` (`0.13s–0.32s`) with subtle `skewX` (`-6` to `6`) and `y` or `x` slams; smooth `sine.inOut` camera drift while reading UI.
- **Audio mix & non-overlapping SFX lanes:**
  - Place root-level `<audio class="clip">` tracks in `index.html`: BGM on lane 3, riser on lane 10, and one-shot SFX (`impact-bass`, `shutter-hit`, `glitch-snap`, `whoosh-short`, `pop`, `click`, `ping`) distributed across lanes 4–7 with **zero overlapping time intervals per lane**.
  - Target `-16 LUFS` integrated loudness, true peak `<= -1.0 dBFS`, `0` clipping, and natural tail fade.

## 5. Verification Before Delivery

1. Run `npx hyperframes lint --json` and `npx hyperframes check --json` (ensure `0` errors across runtime, layout, contrast `100%`, craft, and audio; verify any intentionally fast hook micro-type warnings are backed by held text later).
2. Render with `--quality delivery --video-frame-format png`.
3. Verify the rendered MP4:
   - `ffprobe` for exact duration, `1920x1080`, `30 fps` CFR, `yuv420p`, H.264 + AAC `48 kHz` stereo.
   - `ffmpeg -vf blackdetect=d=0.05:pix_th=0.02` -> confirm `0` black segments.
   - `ffmpeg ebur128=peak=true` and `hyperframes audio --json` -> confirm ~`-16 LUFS`, true peak `<= -1.0 dBFS`, `0` clipping, `0` silence windows.
   - Extract evenly-spaced frames + full-res edge/plate snapshots and inspect visually to confirm **no text touches or clips panel edges** and **UI footage harmonizes cleanly with the poster framing**.
4. Confirm workspace/DB isolation hashes and zero leaked secrets/mnemonics in any frame.
