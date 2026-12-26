<p align="center">
  <img src="assets/logo-full-dark.png" alt="Rapid Ceylon Cloud Solution — RapidCUT" width="380" />
</p>

<h1 align="center">RapidCUT — AI Video Studio</h1>

<p align="center">
  <strong>Local-first AI-powered Windows desktop video editor by Rapid Ceylon Cloud Solution</strong>
</p>

<p align="center">
  <a href="https://github.com/ChamikaSamaraweera/RapidCut-AI-Video-Studio/releases/latest">
    <img src="https://img.shields.io/github/v/release/ChamikaSamaraweera/RapidCut-AI-Video-Studio?style=for-the-badge&color=2d8cff&label=Download%20Latest" alt="Download Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=for-the-badge" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/FFmpeg-Bundled%20%2B%20NVENC-22c55e?style=for-the-badge" alt="FFmpeg Bundled" />
  <img src="https://img.shields.io/badge/Offline%20AI-100%25%20Free-8b5cf6?style=for-the-badge" alt="Offline AI 100% Free" />
  <img src="https://img.shields.io/badge/Auto%20Updates-Enabled-f59e0b?style=for-the-badge" alt="Auto Updates Enabled" />
</p>

---

> **Official Binary Releases & Documentation Repository**
> This public repository hosts **RapidCUT Windows installers**, release notes, auto-update manifests (`version.json`), and user documentation. Source code is proprietary and maintained privately by **Rapid Ceylon Cloud Solution**.

---

## Download & Install

**[Download RapidCUT Setup v1.0.10 (Windows x64)](https://github.com/ChamikaSamaraweera/RapidCut-AI-Video-Studio/releases/latest)**

- **No separate FFmpeg or Python required** — `ffmpeg.exe`, `ffprobe.exe`, and bundled `Noto Sans Sinhala` fonts ship right inside the installer.
- **Built-in Auto-Updater** — RapidCUT automatically checks this repository on launch and notifies you when a new version is available for one-click download and install.

---

## What's New in v1.0.10

- **Premiere Pro-Style Timeline Overhaul** — Vertical timeline panel resize handle, mouse-drag marquee box selection, **Select All** (`Ctrl+A`), multi-clip drag move, Premiere left tool dock (`V/A/B/C/R/H/T`), live 60fps blue SMPTE timecode, `C1 / V2 / V1 | A1 / A2` track stack with per-track resize & target badges, draggable audio volume rubberbands, clip label colors, ruler markers (`M`), Shortcuts modal, and a live stereo `dB` Audio Level Meter.
- **CapCut-Style Visual Gallery Preview Cards** — Large `4:3` visual cards paused at each effect's signature mid-frame by default and playing smoothly on mouse hover across **Transitions (24)**, **Clip Motion Animations (In / Out / Combo)**, **Text Presets (28)**, and **AI Motion Graphics (18)**.
- **28 Text Presets Across 7 Categories** — Filterable **Viral**, **Cinema**, **Neon**, **Social**, **News**, **Sinhala**, and **Tamil** presets with click-to-add and contextual **Apply Style**.
- **18 AI Motion Graphics + YouTube Creator Suite** — 6 dedicated YouTube channel overlays (**YT Subscribe + Bell**, **Like · Share · Sub**, **Channel Lower Third**, **Watch Next Card**, **Sub Milestone Plaque**, **Bell Alert Pop**) plus Social, Broadcast, HUD, and Music overlays with live 60fps rendering, FFmpeg export burning, and editable Channel Name & `@Handle` fields.
- **Player Controls & Fullscreen Fix** — Proper Fullscreen enter/exit toggle with header **Exit Fullscreen** button, upward-opening **Playback Quality** (`Full / Half / Quarter`) and **Aspect Ratio** popovers that work inside Electron Fullscreen, and uniform aspect-ratio scaling with zero portrait distortion.

---

## Highlights

- **Premiere-Inspired Matte Charcoal Studio UI** — Distraction-free dark workspace (`#0e0e0e` / `#1a1a1a`) with `#2d8cff` accents, resizable timeline, and keyboard shortcuts modal.
- **Pro Multi-Track Non-Linear Timeline** — `C1` captions, `G1` AI graphics, `T1` text, `V2/V1` video & overlay/PiP, and `A1/A2` audio tracks with marquee drag-select, `Ctrl+A`, multi-clip drag, rubberband volume envelopes, markers, and live stereo `dB` level meter.
- **Visual Hover Preview Galleries** — Paused-by-default, hover-to-play `4:3` preview cards for **Transitions**, **Animate**, **Text**, and **Graphics** with zero idle CPU/GPU overhead.
- **24 CapCut-Style Transitions** — Dissolve, fade black/white, warm flash burn, triple strobe, dream blur, slide, wipe, zoom punch/pull back, spin, whip pan, camera shake, glitch cut, iris circle, diamond open, and split reveal.
- **22 Video Effects, 16 LUT Grades & 30 Animations** — Flash cut, RGB split, VHS retro, 35mm film grain, glow bloom, CRT scanlines, anamorphic flare, neon edge, prism ghost, In/Out/Combo clip animations, and keyframe animation.
- **18 AI Motion Graphics & YouTube Creator Suite** — Live 60fps procedural overlays (**YT Subscribe + Bell**, **Like · Share · Sub**, **Channel Lower Third**, **Watch Next Card**, **Sub Milestone Plaque**, **Bell Alert Pop**, **Social Handle Pill**, **Link/Bio Callout**, **Pro Lower Third**, **REC/LIVE HUD**, **Breaking News Bar**, **Progress Ring/Bar**, **Countdown**, **Chapter Marker**, **Audio Visualizer**, **Now Playing HUD**) burned into exports with editable Channel Name and `@Handle`.
- **28 Multilingual Text Presets** — Ready-to-use typography across **Viral**, **Cinema**, **Neon**, **Social**, **News**, **Sinhala (සිංහල)**, and **Tamil (தமிழ்)**.
- **100% Free Offline AI Captions (`whisper.cpp`)** — Built-in `whisper.cpp` `v1.9.2` primary caption engine (**zero Python**, **zero API keys**) with on-demand quantized GGML models (**Small Q5**, **Medium Q5**, **Large-v3 Turbo Q5** for best Sinhala accuracy), free zero-Python **ONNX MDX-Net** vocal separation for songs, **Paste-My-Text** & **Tap-to-Sync**, bundled **Noto Sans Sinhala** font, and UTF-8 SRT/VTT import/export. Also supports optional **ElevenLabs Scribe**, **Azure AI Speech (`si-LK`)**, **Groq Whisper**, and **OpenAI Whisper**.
- **Media Bin Organization** — Create, rename, and delete folders, drag-and-drop media between folders, search/filter assets, and resilient FFprobe/extension import fallback.
- **Auto Cut Studio & Local AI Tools** — One-click beat-synced reels, offline beat detection, scene splitting, highlight extraction, loudness normalization (`-14 LUFS`), and procedural SFX synthesis.
- **AI Co-Editor & Remote Control** — Works with **Google Gemini**, **Groq**, **Anthropic Claude**, **OpenAI ChatGPT**, **ElevenLabs**, **Local Ollama**, **MCP Server**, and **Telegram Bot**.
- **GPU-Accelerated Export** — NVIDIA NVENC H.264/HEVC, `libx264`, `libx265`, VP9 WebM, MP3, and WAV with safe color balance clamping.

---

## System Requirements

| Component | Minimum | Recommended |
| --- | --- | --- |
| **OS** | Windows 10 (64-bit) | Windows 11 (64-bit) |
| **CPU** | Quad-core x64 processor | 6+ core Intel/AMD CPU |
| **RAM** | 8 GB | 16 GB or higher |
| **GPU** | DirectX 11 compatible | NVIDIA GTX/RTX (for NVENC H.264/HEVC) |
| **Disk Space** | 500 MB free | 5 GB+ free (for media cache & offline AI models) |
| **Fonts (Sinhala/Tamil)** | Bundled `Noto Sans Sinhala` + Windows `Nirmala UI` | Included automatically with installer |

---

## Documentation

| Guide | Description |
| --- | --- |
| [Installation Guide](docs/INSTALLATION.md) | Download, install, Windows SmartScreen steps, and auto-update behavior |
| [Features Overview](docs/FEATURES.md) | Transitions, effects, animations, Sinhala/English captions, color grading, and export |
| [AI & Integrations Setup](docs/AI_SETUP.md) | Configuring Local Whisper, ElevenLabs, Gemini, Groq, Claude, OpenAI, Ollama, MCP Server, and Telegram |
| [Troubleshooting & FAQ](docs/TROUBLESHOOTING.md) | Common questions, Sinhala fonts, GPU export, and update troubleshooting |
| [Seasonal Banners](docs/SEASONAL_BANNERS.md) | Change or schedule Home Screen banners remotely (`banners.json`) with zero app updates |
| [Changelog](CHANGELOG.md) | Full release history from `v1.0.0` to `v1.0.10` |

---

## Quick Start

1. Download and run **`RapidCUT Setup 1.0.10.exe`** from the [Releases page](https://github.com/ChamikaSamaraweera/RapidCut-AI-Video-Studio/releases/latest).
2. Launch **RapidCUT** from the Desktop or Start Menu shortcut.
3. Click **New Project** and choose `9:16` (Reels/Shorts/TikTok), `16:9` (YouTube), `1:1`, `4:5`, `21:9`, or `4K 16:9`.
4. Drag & drop your videos, images, and audio into the **Media** panel.
5. Open **Captions** to generate free offline Sinhala/English captions with **Local AI (`whisper.cpp`)**, or optionally add cloud keys in **Settings → AI Providers**.
6. Explore **Transitions**, **Animate**, **Text**, and **Graphics** (including the **YouTube** creator overlays) — hover any card to preview live.
7. Click **Export** to render your final MP4 with bundled FFmpeg / NVIDIA NVENC.

---

<p align="center">
  <sub>© 2026 Rapid Ceylon Cloud Solution. All Rights Reserved. See <a href="LICENSE">LICENSE</a>.</sub>
</p>
