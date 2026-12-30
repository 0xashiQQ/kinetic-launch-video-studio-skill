---
name: editorial-split-launch-video
description: Create clean, non-AI-looking kinetic product launch videos in HyperFrames using warm editorial split-screen layouts, tactile halftone and ASCII motion, zero black-and-white slides, zero top/bottom framing lines, and strict frame-by-frame QA. Use when asked for a fast, aesthetic social launch film without generic AI templates.
example-prompt: Make a fast, aesthetic 15-20s launch video for our product with warm editorial split-screen colors, zero black-and-white AI slides, zero top/bottom bars, no URL text at the end, and frame-checked MP4 delivery.
---

# Editorial Split Launch Video

Produce a fast, beat-locked `1920x1080` (`30 fps`, `15–20 s`) kinetic launch film in HyperFrames and GSAP using warm editorial split-screen compositions, tactile procedural backgrounds, and strict frame QA, without generic AI dark-mode templates.

Before authoring, read [references/editorial-split-blueprint.md](references/editorial-split-blueprint.md) for the full scaffold setup, exact CSS color & contrast matrix, Beat 01–07 code architecture (including grid-aligned ASCII/halftone clear-window math), 3-track audio/SFX timing, and verification commands.

## 1. Visual Rules (Anti-AI-Slop Standards)

- **No black-background + white-text slides:** Never open on a black canvas with centered white text, and do not build full-screen `#000`/`#111` slides with white centered headlines. Use the warm editorial 4-color system:
  - Warm Paper (`#F2EFE9`)
  - Deep Forest (`#1D3128`)
  - Terracotta Accent (`#D94F2A`)
  - Deep Ink (`#111311`) reserved strictly for crisp typography, icons, and small graphic accents.
- **No upper or bottom framing lines:** Never add top/bottom progress bars, horizontal divider rules (`<hr>` or thin rule lines under headings/logos), or bordered top/bottom ticker strips around a center headline.
- **No URL text on the end card (unless explicitly requested):** Close with a clean asymmetric lockup of the framed brand mark, wordmark, and 1–2 short capability pills so the publisher can put links in the post caption.
- **No generic AI tropes:** Avoid purple/cyan neon glows, gradients, drop shadows, floating browser mockups, trailing periods (`.`) on short display words, stacked headlines, or short sentences (numeric index markers like `01.`, `02.`, `1.`, `2.` may keep periods), and static `1.5s+` dead holds.
- **Editorial typography & tactility:** Pair geometric grotesque headlines (`Plus Jakarta Sans` 700, tight negative tracking) with monospace metadata (`IBM Plex Mono` 600, `>= 28px`) and optional variable-axis motion (`Roboto Flex Variable`). Add tactile depth with giant low-opacity background numerals, stepped `12fps` ASCII glyph grids, and WebGL monochrome halftone dot fields.

## 2. End-to-End 7-Beat Production Workflow

1. **Verify Product Facts & Audio BPM:** Confirm every metric, protocol name, and branding mark against real source files or settled proofs (zero keys, seed phrases, or unrelated data), and lock the music bed tempo (for example `138.8 BPM`).
2. **Scaffold & Compose 7 Sequential Split Beats (`index.html` + `compositions/beat-01..07.html`):**
   - **Beat 01 (`0.0–2.0s`) Bright Asymmetric Hook:** Open hot on Frame 0 (zero fade-in, zero black frames) with Warm Paper left masked kinetic word swaps (`"Your keys / vault / chain"`) + Terracotta right monolith with Deep Forest block and rising step blocks.
   - **Beat 02 (`2.0–4.5s`) Tactile Grid Feature:** `12fps` stepped deterministic ASCII token canvas (`Math.floor(t * 12)`) carving an exact grid-aligned clear window (unconditionally excluding covered rows/cols so zero glyphs clip at edges) + Terracotta index badge.
   - **Beat 03 (`4.5–7.0s`) Depth Numeral + Cutout:** Sweep a giant low-opacity background number behind a crisp solid-color cutout band and Terracotta index block.
   - **Beat 04 (`7.0–9.5s`) Split Architecture + Block Columns:** Pair a Deep Forest left monolith + Terracotta outcome pill with Warm Paper segmented `0px`-radius block columns building left-to-right into a highlighted final column.
   - **Beat 05 (`9.5–12.0s`) Dual-Block Color Split:** Replace bordered ticker bands with a Terracotta left stage (`text-match-cut` tracking expansion) and a stacked Deep Forest + Warm Paper right column.
   - **Beat 06 (`12.0–14.5s`) Monochrome Halftone + Variable Font Flex:** Deterministic `40px` WebGL halftone dot field unconditionally cleared behind a Warm Paper stage with axis-flexing typography (`wght`/`wdth`) and two solid capability pills.
   - **Beat 07 (`14.5–17.5s`) Cascade Into Split Brand Lockup:** 8-column `0.40s` vertical bar cascade (`power4.inOut`) into an asymmetric split end card (Deep Forest left with framed `1:1` SVG emblem + Terracotta vertical seam + Warm Paper right with stacked wordmark and 2 compact pills).
3. **Wire Zero-Gap Wipes & 3 Audio Tracks:** Use `0.30s` `clip-path` curtain wipes (`power3.inOut`) with `16–20px` solid leading edges between beats. Keep music bed on track 1 (`fade-out` at end), primary wipe/impact SFX on track 2, and micro-hits on track 3 with zero overlapping intervals per track (`~-14 LUFS`, `<= -1.0 dBFS`).
4. **Render & Run Strict Technical QA:** Run `npx hyperframes check --json --strict --samples 20 --at-transitions --snapshots --no-cache`, render MP4, then verify `Get-FileHash`, `ffprobe` (`1920x1080`, `30 fps`), `ffmpeg blackdetect` (`0` dark segments), and `ffmpeg ebur128`.
5. **Inspect Overview Sheet & Key Stills:** Review `final-overview-sheet.jpg`, edge/transition PNGs (especially Beat 02 ASCII window edges, Beat 06 halftone margins, and Beat 07 lockup), and watch the rendered MP4 at `1 fps` before delivering. Note clearly if audio was not auditioned by human ear.
