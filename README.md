<p align="center">
  <img src="assets/logo-full-dark.png" alt="Rapid Ceylon Cloud Solution â€” RapidCUT" width="380" />
</p>

<h1 align="center">RapidCUT â€” AI Video Studio</h1>

<p align="center">
  <strong>Local-first AI-powered Windows desktop video editor by Rapid Ceylon Cloud Solution</strong>
</p>

<p align="center">
  <a href="https://github.com/ChamikaSamaraweera/RapidCut-AI-Video-Studio/releases/latest">
    <img src="https://img.shields.io/github/v/release/ChamikaSamaraweera/RapidCut-AI-Video-Studio?style=for-the-badge&color=2d8cff&label=Download%20Latest" alt="Download Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=for-the-badge" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/FFmpeg-Bundled%20%2B%20NVENC-22c55e?style=for-the-badge" alt="FFmpeg Bundled" />
  <img src="https://img.shields.io/badge/Auto%20Updates-Enabled-f59e0b?style=for-the-badge" alt="Auto Updates Enabled" />
</p>

---

> **Official Binary Releases & Documentation Repository**
> This public repository hosts **RapidCUT Windows installers**, release notes, auto-update manifests (`version.json`), and user documentation. Source code is proprietary and maintained privately by **Rapid Ceylon Cloud Solution**.

---

## Download & Install

**[Download RapidCUT Setup v1.0.10 (Windows x64)](https://github.com/ChamikaSamaraweera/RapidCut-AI-Video-Studio/releases/latest)**

- **No separate FFmpeg installation required** â€” `ffmpeg.exe` and `ffprobe.exe` are bundled inside the installer.
- **Built-in Auto-Updater** â€” RapidCUT automatically checks this repository when launched and notifies you when a new version is available so you can download and install updates in one click.

---

## Highlights

- **Premiere-Inspired Matte Charcoal Studio UI** â€” Clean, distraction-free dark workspace (`#0e0e0e` / `#1a1a1a`) with `#2d8cff` accents.
- **Multi-Track Non-Linear Timeline** â€” Video, overlay/PiP, graphics, text, captions, voiceover, music, and SFX tracks with smooth double-buffered zero-black-screen playback.
- **24 CapCut-Style Transitions** â€” Dissolve, fade, slide, wipe, zoom, blur, spin, whip, camera shake, glitch cut, flash burn/strobe, circle/diamond open, and split vertical.
- **22 Video Effects & 30 Animations** â€” Flash cut, RGB split, VHS retro, film grain, glow bloom, CRT scanlines, anamorphic flare, neon edge, prism ghost, In/Out/Combo animations, and keyframes.
- **Sinhala, Tamil & English AI Auto-Captions** â€” Speech pre-analysis (`silencedetect` + EQ/denoise/loudnorm), Gemini native audio priority for accurate **Sinhala (à·ƒà·’à¶‚à·„à¶½)** and mixed **Sinhala + English (Singlish)** transcription, Groq Whisper fallback with hallucination filtering, and crisp native Windows `Nirmala UI` rendering.
- **Magic Edits & Local AI Tools** â€” One-click beat-synced reels, offline beat detection, scene splitting, highlight extraction, loudness normalization (`-14 LUFS`), and procedural SFX synthesis.
- **AI Co-Editor & Remote Control** â€” Works with **Google Gemini**, **Groq**, **Anthropic Claude**, **OpenAI ChatGPT**, **ElevenLabs**, **Local Ollama**, **MCP Server**, and **Telegram Bot**.
- **GPU-Accelerated Export** â€” NVIDIA NVENC H.264/HEVC, libx264, libx265, VP9 WebM, MP3, and WAV with safe color balance clamping.

---

## System Requirements

| Component | Minimum | Recommended |
| --- | --- | --- |
| **OS** | Windows 10 (64-bit) | Windows 11 (64-bit) |
| **CPU** | Quad-core x64 processor | 6+ core Intel/AMD CPU |
| **RAM** | 8 GB | 16 GB or higher |
| **GPU** | DirectX 11 compatible | NVIDIA GTX/RTX (for NVENC H.264/HEVC) |
| **Disk Space** | 500 MB free | 5 GB+ free (for media cache & exports) |
| **Fonts (Sinhala/Tamil)** | Windows built-in `Nirmala UI` | Pre-installed on Windows 10/11 |

---

## Documentation

| Guide | Description |
| --- | --- |
| [Installation Guide](docs/INSTALLATION.md) | Download, install, Windows SmartScreen steps, and auto-update behavior |
| [Features Overview](docs/FEATURES.md) | Transitions, effects, animations, Sinhala/English captions, color grading, and export |
| [AI & Integrations Setup](docs/AI_SETUP.md) | Configuring Gemini, Groq, Claude, OpenAI, Ollama, MCP Server, and Telegram |
| [Troubleshooting & FAQ](docs/TROUBLESHOOTING.md) | Common questions, Sinhala fonts, GPU export, and update troubleshooting |
| [Seasonal Banners](docs/SEASONAL_BANNERS.md) | Change or schedule Home Screen banners remotely (`banners.json`) with zero app updates |
| [Changelog](CHANGELOG.md) | Full release history from `v1.0.0` to `v1.0.10` |

---

## Quick Start

1. Download and run **`RapidCUT Setup 1.0.10.exe`** from the [Releases page](https://github.com/ChamikaSamaraweera/RapidCut-AI-Video-Studio/releases/latest).
2. Launch **RapidCUT** from the Desktop or Start Menu shortcut.
3. Click **New Project** and choose `9:16` (Reels/Shorts/TikTok), `16:9` (YouTube), `1:1`, or `4:5`.
4. Drag & drop your videos, images, and audio into the **Media** panel.
5. *(Optional)* Open **Settings â†’ AI Providers** to add your **Gemini** or **Groq** API key for Sinhala/English AI captions and AI Co-Editor chat.
6. Click **Export** to render your final MP4 with bundled FFmpeg / NVIDIA NVENC.

---

<p align="center">
  <sub>Â© 2026 Rapid Ceylon Cloud Solution. All Rights Reserved. See <a href="LICENSE">LICENSE</a>.</sub>
</p>
