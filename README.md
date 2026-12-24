# Kinetic Launch Video Skills (`Poster` & `Multi-Palette Studio`)

Two high-velocity, beat-locked editorial × terminal launch video skills (`1920×1080`, `30 fps`) built for [HyperFrames](https://github.com/hyperframes) and GSAP, with designer typography, synced SFX lanes, and real app footage styled to fit the film's energy.

## Included Skills

| Skill | Style & Color System | Best For | Folder |
| :--- | :--- | :--- | :--- |
| **Kinetic Poster Launch Video** | Classic 3-color print-poster palette: Bone (`#F1ECE0`), Ink (`#0C0C0B`), Flame (`#FF4A1C`) | Bold Swiss-poster × terminal launches in signature orange | [`kinetic-poster-launch-video/`](kinetic-poster-launch-video/) |
| **Kinetic Launch Video Studio** | Selectable multi-palette vibes: **Electric Cobalt** (blue), **Pure Emerald** (green), **Mixed Duotone**, or **Product-Adaptive** | Custom brand vibes, color-matched UI captures, and multi-accent hype films | [`kinetic-launch-video-studio/`](kinetic-launch-video-studio/) |

## Example Output

- [`examples/haw-wallet-launch-v3.mp4`](examples/haw-wallet-launch-v3.mp4) — 46.5s (`1920×1080`, `30 fps`, 129 BPM, `-16.1 LUFS`) launch film produced with `kinetic-poster-launch-video` featuring real HAW Wallet & OpenCode captures (`76,396,770` bytes, SHA-256 `AB3085CC043DD6D5F8F2EC2C6F79B20746DBFB6F5BCC99CBCDF5D82B06706801`).

## Key Capabilities

- **Zero AI Gradient Slop:** Strict 3-to-4-token palettes, local `.woff2` typography (`Archivo` expanded-black + `Instrument Serif` Italic + `DM Mono` / `JetBrains Mono`), film grain, halftone dots, and corner registration marks.
- **Hype-Matched Real Footage:** Pre-capture theme & zoom alignment, clutter-free cropping, `4px` hard bezels with offset accent shadows, subtle tonal calibration into `--ink`, `clip-path` / `expo.out` entrances, and dynamic `1.08×–1.68×` GSAP camera choreography.
- **Beat-Locked Audio & Verification:** Zero-black-seam `0.02s` cuts, non-overlapping SFX lanes around `-16 LUFS`, plus automated `hyperframes lint` / `check`, `ffprobe`, `blackdetect`, `ebur128`, and visual frame audits.

## How to Use

1. Copy either `kinetic-poster-launch-video/` or `kinetic-launch-video-studio/` (or both) into your agent's skills directory (for example `.agents/skills/`), or register them with OpenBot's local skill loader.
2. Ask your agent for a fast launch or product preview video, optionally naming a vibe (such as *classic orange poster*, *electric blue*, *pure green*, or *mixed duotone*).
3. Ensure HyperFrames, `ffmpeg`, and `ffprobe` are installed in your environment.

## License

MIT
