# MRT3-Lite for macOS (Apple Silicon)

**Offline Magenta RealTime 3 music-preparation studio for DJs and producers on Apple Silicon Macs.**

Transform your existing library of full-mix audio tracks into beat- and harmony-locked accompaniments, instrument stems, remixes, and DJ transition bridges — completely offline on your Mac, with no cloud subscriptions and no real-time streaming dropouts.

[![Download Latest macOS DMG](https://img.shields.io/badge/Download-macOS%20Apple%20Silicon%20DMG-38BDF8?style=for-the-badge)](https://github.com/MushroomFleet/mrt3-desktop-macos/releases)
[![Release Version](https://img.shields.io/badge/Version-v0.2.2-A855F7?style=for-the-badge)](https://github.com/MushroomFleet/mrt3-desktop-macos/releases)
[![Apple Silicon](https://img.shields.io/badge/Platform-Apple%20Silicon%20macOS-22C55E?style=for-the-badge)](#requirements)

> **Signed & Apple-Notarized:** Official macOS DMG installers distributed from [Releases](https://github.com/MushroomFleet/mrt3-desktop-macos/releases) are signed with an Apple Developer ID, Apple-notarized, and stapled for smooth macOS Gatekeeper verification.

---

## Why MRT3-Lite?

Open-weights Magenta RealTime 3 audio-to-audio generation delivers musical, rhythm- and harmony-locked accompaniment, but running it live on fanless laptops like a MacBook Air can exceed real-time latency budgets.

**MRT3-Lite** moves generation into a purpose-built **pre-gig offline studio workflow**:

1. **Audition fast first:** Drag a 5–60 second **Preview Slice** around a drop or chorus and render just that section before committing to a full-track render.
2. **A/B mix sample-locked:** Sweep an equal-power Dry/Wet crossfader and flip a 250 Hz High-Pass Filter on the original track to hear exactly how generated drums, bass, or synths sit in the mix.
3. **Queue overnight safely:** Stack full-length tracks into a strictly serial batch queue (`concurrency = 1`) with automatic GPU cache purging, configurable thermal cooldowns, and macOS sleep prevention.
4. **Export gig-ready stems:** Export 48 kHz 24-bit stereo `.wav` files paired with `.mrt3.json` recipe sidecars ready for Rekordbox, Serato, Traktor, or Ableton Live.

---

## Installation & First-Run Setup

No Homebrew, terminal setup, or manual Python installation is required.

1. Download the latest `MRT3-Lite_<version>_aarch64.dmg` from [GitHub Releases](https://github.com/MushroomFleet/mrt3-desktop-macos/releases).
2. Open the `.dmg` and drag **MRT3-Lite.app** into your **Applications** folder.
3. Launch **MRT3-Lite**. On first launch, the built-in **Environment & Weights Setup Modal** checks your local environment and offers a one-click **Install / Download Weights** button:
   - Automatically sets up the local ML inference environment inside your macOS Application Support folder using the bundled package manager.
   - Downloads the open-weights Magenta RealTime 3 model (~2.7 GB) and shared audio/style resources into your local Magenta directory (with a choice of download source, or a path picker if you already have a local environment).
4. Once the header status indicator shows **Warm**, click **Import Folder** to index your music library and start rendering.

---

## Features

### Library & Catalogue Management
- **Recursive Folder Import:** Scans your local folders on a background thread and caches track metadata and content fingerprints for fast subsequent launches.
- **Instant Fuzzy Search & Filters:** Search by track title or path and switch between **All**, **Rendered**, **Unrendered**, and **Favorites**.
- **Nested Render Tree:** Expand any track to see all of its preview and full-track renders, star ratings, and modes at a glance.
- **Resilient Library Handling:** Unreadable audio files are flagged with a warning badge without interrupting folder scans. Moved or deleted tracks show a **Missing** badge with one-click relocation, while existing renders remain playable standalone.

### Three One-Click Recipe Modes & Fine Controls
- **Layer Mode:** Generates complementary synths, textures, or melodies designed to layer cleanly over an existing full mix.
- **Remix Mode:** Reinterprets the source track into a standalone alternate version you can crossfade into during a set.
- **DJ Bridge Mode:** Uses **Source Track A** for rhythm and harmony while dragging **Source Track B** from the catalogue as an audio style prompt for timbre and genre — building locked transition tracks between two songs.
- **Text + Audio Style Blending:** Guide generation with a text prompt (up to 300 characters), a dragged audio reference track, or **both simultaneously** using the continuous **Text ↔ Audio Style Weight** slider.
- **Instrument Role Multi-Select:** Toggle any combination of **Drums**, **Bass**, and **Other** (with inline validation ensuring at least one role is selected).
- **Precision Generation Controls:** Adjust **Mirror (Audio Guidance)** (`0.0–2.5`), **Style Guidance** (`0.0–3.0`), **Role Guidance** (`0.0–5.0`), **Temperature** (`0.1–1.5`), **Top-K** (`1–100`), and **Seed** (`0–2147483647`) with one-click randomize and **Lock Seed** for reproducible iterations.

### Preview-Slice Workflow
- **Interactive Waveform Slice Selector:** Drag slice handles directly on the source waveform (or enter exact start and length values between **5s and 60s**, defaulting to 20s) to focus previews on a specific musical section.
- **Non-Destructive Audio Prep:** Source tracks of any supported format, channel count, or sample rate are automatically sliced, converted to stereo, and resampled to studio stereo PCM before rendering — your original files are never modified.

### Sample-Locked Dual-Track Audition Studio
- **Aligned Stacked Waveforms:** View the original **Source Track** waveform directly above the generated **MRT3 Render** waveform with preview slices aligned to their exact timeline offsets, shared playhead, and click-to-seek.
- **Sample-Locked A/B Mixer:** Synchronized dual-deck playback with an equal-power **Dry / Wet** crossfader, **Solo Source**, **Solo Render**, **Mute Render**, and **Slice Loop**.
- **250 Hz Source High-Pass Filter:** Engage a 250 Hz Butterworth HPF on the source track channel only to audition how generated drums or bass layer once the original low end is EQ'd out.
- **A/B Rating & Keep Flags:** Rate renders **1–5 stars** and mark favorites as **Keep / Export Ready** right in the audition deck.

### Overnight Batch Queue & MacBook Air Thermal Discipline
- **Strict Serial Execution (`concurrency = 1`):** Processes one render at a time so fanless Macs stay thermally stable, while automatically prioritizing **Preview** slices ahead of pending **Full Track** renders.
- **Warm Persistent Engine:** Keeps model weights loaded in memory across consecutive renders, clears GPU buffer caches between jobs, and supports responsive mid-render cancellation with automatic temporary-file cleanup.
- **Thermal Cooldown & Sleep Prevention:** Configure a **0–60s** inter-job cooldown countdown between consecutive full-track renders (skipped for quick previews) and toggle **Awake** to keep macOS from sleeping while the queue is active.
- **Disk Space & Safe Exit Guards:** Displays a low-space warning below **2 GB** free, pauses the queue automatically below **500 MB** free, and prompts before quitting while a render is in progress.

### Gig-Ready DJ Library Export
- **Deterministic WAV + Recipe Sidecar:** Exports **48 kHz, 24-bit stereo PCM `.wav`** files using deterministic `<source>__<roles>__<hash>` naming into per-track folders alongside a matching **`.mrt3.json`** recipe sidecar.
- **Optional Peak Normalization:** Export raw unclipped 24-bit audio by default, or enable optional peak normalization in Settings.
- **Bulk Starred Export:** Click **Export Starred** after an overnight session to export all starred or keep-flagged full-track renders in one click.

---

## Keyboard Shortcuts

Designed for rapid auditioning across large catalogues:

| Shortcut | Action |
| :--- | :--- |
| `Space` | Play / Pause synced A/B audition |
| `L` | Toggle Preview Slice loop playback |
| `1` | Solo Source Track |
| `2` | Solo MRT3 Render |
| `0` | Reset to 50/50 Dry/Wet blend (clears solo & mute) |
| `H` | Toggle 250 Hz High-Pass Filter on Source Track |
| `M` | Mute / Unmute MRT3 Render |
| `↑` / `↓` | Navigate Catalogue tracks (when Catalogue has focus) |
| `⌘F` | Focus Catalogue search bar |
| `⌘Enter` | Dispatch Preview Slice render |

---

## Requirements & Supported Formats

| Category | Details |
| :--- | :--- |
| **Platform** | Apple Silicon Mac (M-series) running macOS |
| **Input Audio Formats** | `.wav`, `.flac`, `.aiff` / `.aif`, `.mp3`, `.m4a` (mono, stereo, or multichannel; any standard sample rate) |
| **Output Audio Format** | 48 kHz stereo 24-bit PCM `.wav` + UTF-8 `.mrt3.json` sidecar |
| **Disk Space** | ~2.7 GB for base model weights + shared resources; keep at least 2 GB free for batch renders |
| **Network** | Required only once during initial setup to download model weights; **100% offline** thereafter |

---

## Exported Sidecar Format (`*.mrt3.json`)

Every exported `.wav` is paired with a `.mrt3.json` file so you (or external DJ playlist tools and scripts) can inspect track provenance, recipe settings, and render timing:

```json
{
  "schemaVersion": "1.0",
  "app": "MRT3-Lite",
  "model": "string",
  "sampleRate": 48000,
  "channels": 2,
  "sourceTrack": {
    "title": "string",
    "originalPath": "string",
    "durationSec": 0.0
  },
  "styleTrack": null,
  "recipe": {
    "mode": "layer | remix | bridge | custom",
    "prompt": "string",
    "roles": ["drums | bass | other"],
    "audioGuidance": 0.0,
    "styleGuidance": 0.0,
    "roleGuidance": 0.0,
    "temperature": 0.0,
    "topK": 0,
    "seed": 0
  },
  "renderStats": {
    "durationSec": 0.0,
    "renderTimeSec": 0.0,
    "rtf": 0.0,
    "createdAt": "ISO-8601 UTC"
  }
}
```

When **DJ Bridge Mode** is used, `styleTrack` contains the same `{ title, originalPath, durationSec }` object for Source Track B.

---

## Glossary

- **Source Track:** An original full-mix audio file indexed from your local library folder.
- **Preview Slice:** A 5–60 second window of a Source Track rendered quickly for A/B auditioning before queuing a full-length render.
- **Render:** A generated 48 kHz stereo accompaniment, stem, remix, or bridge `.wav` linked to a Source Track and Recipe.
- **Recipe:** The complete generation settings (mode, prompts, roles, guidance scales, temperature, top-K, seed, and slice bounds) used to produce a Render.
- **DJ Bridge Mode:** Uses Track A for rhythm/harmony and Track B as an audio style reference for timbre and genre.
- **Mirror (Audio Guidance):** Controls how closely generated audio tracks the structure and harmony of the Source Track.
- **RTF (Real-Time Factor):** Ratio of wall-clock render time to generated audio length (e.g., `1.50x` means a 20s preview takes ~30s to render offline).

---

## Feedback & Issues

Download installers and report bugs or feature requests at [github.com/MushroomFleet/mrt3-desktop-macos](https://github.com/MushroomFleet/mrt3-desktop-macos/issues).
