# Features Overview

## Studio Interface
- **Premiere-Style Matte Charcoal Theme** — Modern dark editing layout (`#0e0e0e` / `#1a1a1a` / `#2d8cff`) optimized for long editing sessions.
- **Double-Buffered Smooth Playback** — Zero-black-screen clip switching with lookahead pre-warming and high-FPS canvas compositing.
- **Full Undo / Redo History** — Safe editing across both manual actions and AI Co-Editor edits.

## Creative Pack (Transitions, Effects & Animations)
- **24 Categorized Transitions** — Dissolve, fade black/white, slide (L/R/U/D), wipe (L/R), zoom in/out, blur, spin (L/R), whip (L/R), camera shake, glitch cut, flash burn/strobe, circle open, diamond open, and split vertical.
- **22 Video Effects** — Flash cut, RGB split, film grain, glow bloom, VHS retro, zoom blur, strobe beat, blur background, vignette pulse, neon edge, mirror split, prism ghost, CRT scanlines, old film sepia, camcorder REC, glitch wave, chromatic pulse, anamorphic flare, warm halations, fisheye pop, and night vision.
- **30 In / Out / Combo Animations** — Smooth motion presets plus custom transform keyframes (`x`, `y`, `scale`, `rotation`, `opacity`).

## Sinhala, Tamil & English AI Auto-Captions
- **Edited Timeline Dialogue** — Transcribes the actual edited dialogue mix while automatically excluding music and SFX tracks.
- **Speech Pre-Analysis** — Cleans audio (`highpass`, `lowpass`, `afftdn`, `loudnorm`) and analyzes active speech regions before transcribing.
- **Language Modes**:
  - `Auto Detect`
  - `Sinhala (සිංහල)`
  - `Sinhala + English (Mixed)` (Singlish)
  - `English`
  - `Tamil (தமிழ்)`
- **Native Windows Rendering** — Uses Windows **`Nirmala UI`** for clean Sinhala and Tamil glyph shaping in both live preview and burned-in ASS exports.
- **SRT / VTT Support** — Import and export standard `.srt` and `.vtt` subtitle files.

## Magic Edits & Offline Local AI Tools
- **Beat-Synced Reels** — Auto-detects audio beats and aligns cuts, transitions, SFX, and progress rings.
- **Local AI Tools (No API Key Needed)** — Beat detection, scene split, highlight extraction, silence removal, loudness normalization (`-14 LUFS`), and procedural SFX generator.

## Export Formats & Encoders
- **Formats**: `MP4`, `WebM`, `MP3`, `WAV`
- **Encoders**: `h264_nvenc` (NVIDIA GPU), `libx264`, `libx265`, `libvpx-vp9`
- **Aspect Ratios**: `9:16` Vertical, `16:9` Landscape, `1:1` Square, `4:5` Portrait
