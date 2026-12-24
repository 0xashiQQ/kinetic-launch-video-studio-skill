# Kinetic Launch Video Studio Skill

A reusable AI agent skill for producing high-velocity, beat-locked editorial × terminal product launch videos (`1920×1080`, `30 fps`) in [HyperFrames](https://github.com/hyperframes) and GSAP across selectable designer color vibes — with **real app footage styled and choreographed to fit the video's energy**.

## What makes it different

- **Multi-Palette Designer Vibes (Zero AI Gradient Slop):**
  - **Electric Cobalt (Blue Vibe):** Ice Paper `#EDF2FA` · Midnight Ink `#070B14` · Cobalt Signal `#1D5BFF` · Cyan Telemetry `#00D2FF`
  - **Pure Emerald (Green Vibe):** Mint Chalk `#EEF5EE` · Deep Forest Ink `#06120B` · Pure Emerald `#00D65B` · Volt Pop `#9DFF4A`
  - **Mixed Editorial Duotone:** *Cobalt × Signal Orange* or *Emerald × Crimson Terminal*
  - **Product-Adaptive:** Derives `--accent` from your product's brand hue with verified `>= 4.5:1` contrast
- **Hype-Matched Real Footage Pipeline:**
  - Theme & zoom alignment before capture, plus clutter-free viewport cropping
  - Hard `4px` bezel framing with offset accent shadows, subtle tonal harmonization into `--ink`, and `clip-path` / `expo.out` kinetic card entrances
  - Dynamic `1.08×–1.68×` GSAP `x/y/scale` camera choreography synced to live UI clicks and real on-chain/CLI proofs
- **Editorial Typography & Tactile Print Craft:**
  - Local `.woff2` pairing (`Archivo` variable expanded-black + `Instrument Serif` Italic + `DM Mono` / `JetBrains Mono`)
  - Grain overlay, halftone dot fields, corner registration marks, and strict edge-fit checks
- **Beat-Locked Audio & Verification Gate:**
  - Zero-black-seam cuts (`0.02s` pre-cut visibility switch), non-overlapping SFX lanes (`-16 LUFS` target, `<= -1.0 dBFS` true peak)
  - Automated `hyperframes lint` / `check`, `ffprobe`, `blackdetect`, `ebur128`, and full-res visual frame audit

## Contents

- [`SKILL.md`](SKILL.md) — Core skill definition and workflow
- [`references/palette-matrix-and-footage-craft.md`](references/palette-matrix-and-footage-craft.md) — CSS palette tokens, typography, bezel grading, GSAP cuts, and SFX lane templates

## How to use it

1. Copy `SKILL.md` and `references/` into your agent's skills folder (for example `.agents/skills/kinetic-launch-video-studio/`), or register the folder with OpenBot's local skill loader.
2. Ask your agent for a fast launch or product preview video in a specific vibe (e.g., *"Make a 45s electric blue launch video for my app with real UI captures"* or *"Use a pure green vibe with mixed accent pops"*).
3. Ensure HyperFrames, `ffmpeg`, and `ffprobe` are installed in your environment.

## License

MIT
