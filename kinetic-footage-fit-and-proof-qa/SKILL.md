---
name: kinetic-footage-fit-and-proof-qa
description: Enforce exact UI-to-frame viewport fitting, our-wallet-only transaction relevance, rapid-fire proof cascades, and 1:1 text-to-footage matching when capturing and editing kinetic HyperFrames showcase videos. Use before any capture, layout edit, or final video QA sign-off.
---

# Kinetic Footage Fit, Wallet Proof Relevance & Story QA

Use this skill alongside `retium-video-capture` and `kinetic-launch-video-studio` so captured UI footage fits cleanly inside poster plates, proves our own wallet activity, and matches every headline on screen.

## 1. Zero Unrelated Network Noise (Our Wallet Only)

Never film generic global explorer feeds showing strangers' transactions when the video claims our wallet's activity or stress-test transitions.
- **Inside Wallet UI (isolated `RETIUM_TEST_ISOLATION=1`):** Capture our own wallet's Home, Activity / Transaction History, Send, Safehouse Convert, and Whisk Swap modals settling live to `HardFinal`.
- **On Explorer (`https://retium.net`):** Capture our own wallet address lookup (`/scan?query=<our_wallet_address>` showing our wallet's `Balance`, `Nonce`, `Token Holdings`, and `Transaction History`), our deployed contract (`/contract/<our_contract_id>`), and our exact `/scan?query=<our_tx_id>` `HardFinal` proof cards.
- **Cross-check:** Every `From`, `To`, `tx_id`, and balance visible in a clip must belong to our verified test wallets or isolated demo wallet.

## 2. Exact Plate-to-Footage Fit (Zero Cropped Modals or Columns)

Never slap a `1920x1080` screen recording at arbitrary `scale > 1.1` into a narrow split `.view` box (`~972x784`), which cuts off buttons, addresses, and table columns.
1. **Capture at Target Plate Proportion:** When shooting a split-screen `.view` panel (e.g. `980x780` or `1120x760`), set the Playwright capture viewport/crop to match that plate ratio cleanly (e.g. `1120x780` or `1280x920` centered tightly around the active UI card/table with `deviceScaleFactor: 2` or crisp `1:1` zoom), OR crop the video cleanly around the UI container bounding box before editing.
2. **Fit-Inside-View CSS Math:**
   - Inside `.view`, size `.cam` and `<video>` to the plate (`width: 100%; height: 100%;`) with `object-fit: contain; object-position: center;` (or `cover` only when video aspect ratio exactly matches `.view` and `0px` of UI content sits in the outer margin).
   - Keep GSAP camera scale subtle (`1.00x` to `1.08x` max on fitted UI plates) so **100% of every button, amount, `HardFinal` pill, `From -> To` column, and `Transaction ID` stays cleanly inside `.view`**.
3. **Full-Bleed (`1920x1080`) vs Split Plates & Bottom Band Clearance:** Only use `1920x1080` full-bleed captures when the scene's `.view` is `1920x1080`. When placing a bottom overlay `.band` (e.g. `132px` telemetry bar), size the video container above the band (`height: calc(100% - 132px)`) with `object-fit: contain` so no bottom table rows are covered.
4. **Trim Pre-Sync & Spinner Windows:** Trim playback offsets so pre-sync stale/failed rows and `"Loading..."` spinners never appear on screen; start on settled `HardFinal` rows and split Overview + loaded Events cleanly where needed.

## 3. Rapid-Fire Proof Cascade ("5 Seconds = 50–100 Verified TXs")

When showcasing high-throughput or multi-hundred transaction stress tests:
- Build a dedicated rapid-fire proof sequence (`~5.6s`, 12 beats at `129 BPM`) that cycles **our own real `HardFinal` `/scan?query=<tx_id>` proof cards** (`50` crisp paired cuts `TX 001–002` .. `TX 099–100`, `3–4` frames per pair) with a synchronized live counter and crisp SFX ticks, using `tl.set` hard cuts (`0` black gap frames, `0` cropped edges).

## 4. 1:1 Text-to-Footage Lock & Word-by-Word Audit

Before rendering, audit a beat-by-beat table mapping every scene/shot's visible text to what is actually shown inside `.view` at that exact timestamp:
- Verify `.stamp` / badge box widths (`width: auto; padding`) so text like `HARD_FINAL` never clips across borders.
- Verify **Display Punctuation**: zero trailing periods (`.`) on short display words, stacked headlines, or short sentences (e.g. `SETTLED` / `LIVE`, never `SETTLED.` / `LIVE.`); numeric index markers (`01.`, `02.`, `1.`, `2.`) may keep periods.
- Keep scene index badges (`01`..`08`) 1:1 with the endcard index, and verify every counter/number (`COUNT 11 ON-CHAIN`, `0.24 RTM`, `NONCE 39`) matches the exact UI state on screen.

## 5. Mandatory Frame-Fit QA Gate (Before Delivery)

Inspect full-resolution (`1920x1080`) PNG frames extracted from **every single scene and shot** of the rendered MP4:
- [ ] **0% cropped UI:** All modal borders, right-hand table columns (`Tick`, `To`, `Amount`), `HardFinal` pills, and buttons sit cleanly inside `.view` with safe breathing room.
- [ ] **100% relevant footage:** Zero strangers' transactions or mismatched filler frames.
- [ ] **100% text-to-frame sync:** Every headline, badge, and counter matches the live UI/proof shown at that exact frame.
- [ ] **0 black frames, 0 leaked secrets, `ffprobe` + `ebur128` pass.**
