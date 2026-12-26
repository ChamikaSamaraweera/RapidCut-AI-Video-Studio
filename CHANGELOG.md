# Changelog

All notable releases of **RapidCUT â€” AI Video Studio** are documented here.

---

## [1.0.12] - 2026-12-26

### Changed
- **Normal Delete + Ripple Delete:** Added side-by-side toolbar buttons (Normal Delete primary, Ripple Delete secondary).
- **Green Shield Markers:** Replaced flag icons with green downward shield markers; click to select and press Delete/Backspace to remove.
- **Natural Mouse-Wheel Scrolling:** Normal wheel scrolls left/right; Shift+wheel scrolls tracks up/down; Ctrl/Alt+wheel zooms.
- **Razor Blade Icon:** Updated Razor Tool (C) to a blade icon while keeping Scissors on Split at Playhead (Ctrl+K).
- **Cleaner Toolbar & Sequence Header:** Moved +V/+A buttons into the sticky Sequence header and removed All, Note, Agent, and right-side Magnet buttons (Ctrl+A still selects all).

### Fixed
- **Playhead Layering:** Fixed z-index stacking so the blue playhead line and cap stay cleanly behind sticky track headers when scrolling horizontally.

## [1.0.11] - 2026-12-26

### Fixed
- **Left Studio Navigation Rail:** Widened the vertical icon rail and clamped tab button labels so longer names like **Transitions** and **Templates** stay cleanly inside their active border boxes with zero overflow.

## [1.0.10] - 2026-12-26

### Added
- **Premiere Pro-Style Timeline Overhaul**: Vertical timeline resize handle, mouse-drag marquee selection, Select All (Ctrl+A), multi-clip drag move, Premiere left tool dock (V/A/B/C/R/H/T), live 60fps blue SMPTE timecode, C1/V2/V1 | A1/A2 track stack with per-track resize & target badges, draggable audio volume rubberbands, clip label colors, ruler markers (M), Shortcuts modal, and live stereo dB Audio Level Meter.
- **CapCut-Style Visual Gallery Preview Cards**: Large 4:3 cards with paused mid-effect thumbnails and smooth hover playback across Transitions (24), Clip Motion Animations (In/Out/Combo), Text Presets (28), and AI Motion Graphics (18).
- **28 Text Presets Across 7 Categories**: Viral, Cinema, Neon, Social, News, Sinhala, and Tamil with category filters, click-to-add, and contextual Apply Style.
- **18 AI Motion Graphics + YouTube Creator Suite**: Added 6 YouTube channel overlays (Subscribe + Bell, Like/Share/Sub, Channel Lower Third, Watch Next Card, Sub Milestone Plaque, Bell Alert Pop) plus Social, Broadcast, HUD, and Music overlays with live 60fps rendering, FFmpeg ASS export burning, and editable Channel Name & @Handle fields.

### Fixed
- **Player Controls & Fullscreen**: Fixed Fullscreen enter/exit toggle with header Exit button, replaced native select dropdowns with custom upward-opening popovers for Playback Quality and Aspect Ratio that work in Electron Fullscreen, and fixed uniform aspect-ratio scaling across Full/Half/Quarter quality modes.
## [1.0.9] - 2026-12-25

### Added
- **Primary Local AI Caption Generator (100% Free Offline, Zero Python)**: Built-in whisper.cpp v1.9.2 (whisper-cli.exe ~8 MB) + selectable quantized GGML models (Small Q5 ~181 MB, Large-v3 Turbo Q5 ~547 MB for best Sinhala, Medium Q5 ~514 MB) downloaded once on demand with Sinhala UTF-8 multi-byte BPE protection.
- **Secondary & Cloud Caption Engines**: ElevenLabs Scribe (scribe_v2) as secondary option, plus Azure AI Speech (si-LK), Groq Whisper, and OpenAI Whisper with explicit transparent Secondary/Backup failover (strict None by default).
## [1.0.8] - 2026-12-25

### Added
- **Reliable Sinhala Captions (ElevenLabs Scribe & Azure Speech si-LK)**: Dedicated STT provider architecture with word-level timestamps, zero LLM hallucination, and strict error reporting (no silent fallback).
- **Verified Timeline Insertion**: Captions panel and AI Co-Editor now share the same pipeline and canonical caption track, reading back verified timeline counts before reporting success.
- **Free Zero-Python Vocal Separation & Backups**: Added native ONNX MDX-Net (Kim_Vocal_2.onnx, ~64 MB on-demand, zero Python), ElevenLabs Audio Isolation, 0 MB FFmpeg Vocal EQ backup, and optional local Demucs.
- **Paste My Text + Tap-to-Sync**: Align pasted Sinhala script/lyrics to real audio word timings with automatic reliability checks and 1-click hand-off to Tap-to-Sync.
- **Pro Caption Editing & Bundled Sinhala Font**: Max 2-line grapheme-safe cues (1-6s), trim/split/speed/reverse time mapping, Shift All Cues, undoable edge dragging, bundled Noto Sans Sinhala font for identical preview & export, UTF-8 SRT/VTT, and API keys kept out of frontend code.
## [1.0.7] - 2026-12-25

### Added
- **Animated AI Captions Loading Experience**: Upgraded the Generate AI Captions button with a diagonal shimmer sweep, spinning loader, live transcription stage indicator, 4-bar audio equalizer animation, and an animated progress bar with elapsed timer.
- **Media Bin Folder Management & Drag-and-Drop**: Added inline folder rename (double-click or pencil button), safe folder delete (keeping media in All), per-folder media counts, drag-and-drop media moving between folders and All, and a 1-click folder selector on media cards.
## [1.0.6] â€” 2026-12-25

### Added
- **Per-Setting Reset (â†º) Buttons** â€” Added individual reset buttons next to every setting (highlighted blue when modified) and double-click-to-reset on every slider across **Project**, **Basic**, **Color**, **Anim**, **Cutout**, **Speed**, **Audio**, and **Layer** tabs.
- **Section Reset Headers & Nirmala UI Font Option** â€” Added section-level reset buttons on **Anim**, **Cutout**, **Speed**, **Audio**, and **Layer**, plus **Nirmala UI (Sinhala/Tamil)** in the font selector.

---
## [1.0.5] â€” 2026-12-20

### Changed
- **Redesigned Auto Cut Studio Panel** (formerly *Magic Edits*) â€” Clean matte dark layout with left-accent style cards, 4-cell Media Pool metric strip, visual aspect ratio selector (9:16, 16:9, 1:1, 4:5, 21:9), target length pill bar, custom toggle switches, and pinned **Build Auto Cut** action bar.

---
## [1.0.4] â€” 2026-12-20

### Added
- **Remote-Controlled Animated Seasonal Banners (Zero App Update Required)** â€” Home Screen now displays a live animated seasonal banner fetched from anners.json (with offline cache and built-in fallback).
- **Animated Christmas Banner** â€” Festive pine/crimson gradient, twinkling top fairy lights, 3-layer CSS snowfall, glowing SVG Christmas tree with ornaments & gifts, and English + Sinhala (*"à·ƒà·”à¶¶ à¶±à¶­à·Šà¶­à¶½à¶šà·Š à·€à·šà·€à·!"*) greeting.
- **Built-in Seasonal Themes** â€” Scheduled themes for **Christmas**, **New Year** (ireworks), **Avurudu** (lanterns), **Vesak** (lanterns), **Halloween** (sparkles), and **Promo/Studio** (confetti).

---
## [1.0.3] â€” 2026-12-20

### Added
- **Auto-Update Detection & In-App Update Alert** â€” RapidCUT automatically checks `ChamikaSamaraweera/RapidCut-AI-Video-Studio` on startup (and manually from **Home** version badge or **Settings â†’ Engine & GPU â†’ Software Updates**).
- **One-Click Download & Install** â€” Update Alert modal displays version delta, release date, installer size, changelog notes, live download progress bar, **Skip This Version**, **Remind Me Later**, and **Download & Install Update**.
- **Public Update Manifest Fallback** â€” Automatically falls back to `version.json` if GitHub's API rate limit is reached.
- **Upgraded Sinhala & English Auto-Captions** â€”
  - Speech pre-analysis (`silencedetect` + EQ, denoise, and loudnorm) before transcription.
  - **Edited Timeline Dialogue** mode mixes active non-music/non-SFX tracks respecting mute/solo.
  - **Gemini native audio** prioritized for Sinhala (`si`), **Sinhala + English (Mixed)** (`si-en`), Tamil (`ta`), and `auto`.
  - **Groq Whisper** fallback upgraded to `whisper-large-v3` for non-English with `temperature: 0`, Sinhala priming prompt, hallucination filtering, and LLM Unicode cleanup.
  - Native Windows **`Nirmala UI`** font rendering in both live preview and exported ASS subtitles.
  - Added **Sinhala Bold Pop** caption preset and auto-switches Indic captions to `Nirmala UI`.

---

## [1.0.2] â€” 2026-12-20

### Added
- **Premiere-Style Matte Charcoal UI Theme** â€” Redesigned entire workspace with matte charcoal panels (`#0e0e0e` / `#1a1a1a`) and `#2d8cff` accent highlights.
- **CapCut-Style Creative Pack** â€” Expanded to **24 categorized transitions**, **22 video effects**, and **30 In/Out/Combo animations**.

### Fixed
- **FFmpeg `colorbalance` Export Crash** â€” Added safe clamping and automatic Kelvin-to-unit temperature normalization so extreme AI color grades never abort export.

---

## [1.0.1] â€” 2026-12-20

### Fixed
- **Silent Media Import Failure on Fresh PCs** â€” Bundled `ffmpeg.exe` (`6.1.1-essentials`) and `ffprobe.exe` (`4.0.2`) directly inside the Windows installer with fallback probing and clear error toasts.

---

## [1.0.0] â€” 2026-12-18

### Added
- Initial public release of **RapidCUT â€” AI Video Studio** by Rapid Ceylon Cloud Solution.
- Local-first multi-track timeline editor with double-buffered zero-black-screen playback.
- Magic Edits, Local AI offline tools, AI Co-Editor (Gemini/Groq/Claude/OpenAI/Ollama), MCP Server, and Telegram remote control.
- Official Rapid Ceylon branding, icons, and Windows NSIS installer.
