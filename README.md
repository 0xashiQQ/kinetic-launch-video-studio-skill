# Kinetic Launch Video Skills (`Poster`, `Multi-Palette Studio`, `Editorial Split` & `Frame-Fit QA`)

High-velocity, beat-locked editorial × terminal launch video skills (`1920×1080`, `30 fps`, `129 BPM`) built for [HyperFrames](https://github.com/hyperframes) and GSAP, with designer typography, synced SFX lanes, real live-executed app footage, and a mandatory independent frame-by-frame & word-by-word QA gate.

## Included Skills

| Skill | Style & Role | Best For | Folder |
| :--- | :--- | :--- | :--- |
| **Kinetic Poster Launch Video** | Classic 3-color print-poster palette: Bone (`#F1ECE0`), Ink (`#0C0C0B`), Flame (`#FF4A1C`) | Bold Swiss-poster × terminal launches in signature orange | [`kinetic-poster-launch-video/`](kinetic-poster-launch-video/) |
| **Kinetic Launch Video Studio** | Selectable multi-palette vibes: **Electric Cobalt** (blue), **Pure Emerald** (green), **Mixed Duotone**, or **Product-Adaptive** | Custom brand vibes, color-matched live UI captures, `50–100` proof cascades, and multi-accent hype films | [`kinetic-launch-video-studio/`](kinetic-launch-video-studio/) |
| **Kinetic Footage Fit & Proof QA** | Independent frame-by-frame, word-by-word, and wallet-proof QA gate | Zero cropped UI/modals, our-wallet-only relevance, pre-sync trim checks, and 1:1 text-to-footage sync | [`kinetic-footage-fit-and-proof-qa/`](kinetic-footage-fit-and-proof-qa/) |
| **Editorial Split Launch Video** | Warm editorial 4-color split-screen: Warm Paper (`#F2EFE9`), Deep Forest (`#1D3128`), Terracotta (`#D94F2A`), Ink (`#111311`) | Fast `15–20s` social launch films with zero black-and-white AI slides, zero top/bottom framing lines, and tactile halftone/ASCII motion | [`editorial-split-launch-video/`](editorial-split-launch-video/) |

## Multi-Agent Production Team & Skill Pairing

This workflow was battle-tested with a **4-agent specialized production team**, where each agent pairs dedicated skills:

| Agent Role | Paired Skills | Responsibility |
| :--- | :--- | :--- |
| **1. Orchestrator / Brain** (`0xbuilder[ashiQ]`) | `video-creation` + `prompt-architect-briefing` | Owns the brief, coordinates funding/capture/edit/QA handoffs, verifies final MP4 & DB hashes |
| **2. On-Chain QA Tester** (`Retium Live On-Chain QA Tester`) | `retium-onchain-demo-testing` | Stages isolated `RETIUM_TEST_ISOLATION=1` test wallets, verifies `HardFinal` receipts on RPC, keeps primary DBs untouched |
| **3. Video Director & Editor** (`Retium Video & Social Producer`) | `kinetic-launch-video-studio` + `retium-video-capture` + `hyperframes-video-editing` | Records live UI executions at plate-matched dimensions, builds beat-locked HyperFrames + GSAP scenes, mixes `-16 LUFS` audio, renders MP4 |
| **4. Frame & Story QA Director** (`Retium Video Frame & Story QA Director`) | `kinetic-footage-fit-and-proof-qa` + `verification-before-completion` | Independently audits every rendered frame and composition word-by-word for cropped UI, border clipping, `"Loading..."` leftovers, and badge/counter accuracy |

## Same Quality Across Multiple Colors & Templates

All templates share the same `1920×1080` `30 fps` `129 BPM` precision, local `.woff2` typography (`Archivo` + `Instrument Serif` Italic + `DM Mono`), and `-16 LUFS` audio mastering:

- **Color Vibes:** Classic Flame Orange (`#FF4A1C`), Electric Cobalt (`#1D5BFF`), Pure Emerald (`#00D65B` / `#9DFF4A`), Mixed Duotone (`Cobalt × Orange`, `Emerald × Crimson`), and Product-Adaptive.
- **Scene Templates:**
  - **Poster Split (`1280×920` / `1160×920` fitted `object-fit: contain`):** Bold editorial type + live UI execution plate (`Send`, `Safehouse Convert`, `Whisk Swap`, `Contract Call`, `Explorer`).
  - **Full-Bleed UI + Bottom Telemetry Band (`1920×1080`):** Live `Activity` feed above a `132px`–`178px` accent band with zero row overlap.
  - **Rapid-Fire `100`-Proof Cascade (`5.60s`):** `50` paired `/scan?query=<tx_id>` `HardFinal` proof cards (`TX 001–002` .. `TX 099–100`) locked to `129 BPM` with `0` black frames.
  - **Held Index Endcard:** Clean brand lockup with `01..08` chapter index.

## Example Benchmarks

- [`examples/haw-wallet-launch-v3.mp4`](examples/haw-wallet-launch-v3.mp4) **(Classic Flame Orange Poster):** `46.5s` (`1920×1080`, `30 fps`, `129 BPM`, `-16.1 LUFS`), `76,396,770` bytes, `SHA-256: AB3085CC043DD6D5F8F2EC2C6F79B20746DBFB6F5BCC99CBCDF5D82B06706801`.
- [`examples/retium-testnet-blast-v2.mp4`](examples/retium-testnet-blast-v2.mp4) **(Pure Emerald + 4 Live Executions + 100-TX Rapid Cascade):** `46.500s` (`1,395` frames), `1920×1080`, `30 fps` CFR, `129 BPM`, `-16.3 LUFS` / `-1.5 dBFS` true peak, `0` black frames, `49,468,959` bytes, `SHA-256: C8DE500F6A7DC88705785939D2D602F6312B627FCC3325B754BF11D8B47423FB`. Passed 9-point independent frame-by-frame & word-by-word QA audit.
- [`examples/haw-wallet-kinetic-v2.mp4`](examples/haw-wallet-kinetic-v2.mp4) **(Editorial Split Launch Video):** `17.500s` (`525` frames), `1920×1080`, `30 fps`, `-14.4 LUFS` / `-1.0 dBFS` true peak, `0` black frames, `3,409,646` bytes, `SHA-256: 190D086850ADAB1B3B2DACF6FE031FF6A113A2D294B83386D355D3F26197B9EA`. Warm Raw Linen / Deep Forest / Terracotta split-screen editorial design with zero black-and-white AI slides.

## How to Use

1. Copy `kinetic-poster-launch-video/`, `kinetic-launch-video-studio/`, `editorial-split-launch-video/`, and `kinetic-footage-fit-and-proof-qa/` into your agent's skills directory (for example `.agents/skills/`).
2. Ask your agent for a fast launch or product preview video, naming your color vibe (*classic orange poster*, *electric blue*, *pure emerald*, or *mixed duotone*) and templates (*live wallet executions*, *100-proof rapid cascade*, or *8-plate macro recap*).
3. Ensure HyperFrames, `ffmpeg`, and `ffprobe` are installed in your environment.

## License

MIT
