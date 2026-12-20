# Troubleshooting & FAQ

## Windows SmartScreen warns about the installer
Because the installer is not yet signed with a paid EV certificate, Windows Defender SmartScreen may display *"Windows protected your PC"*. Click **More info → Run anyway**.

## Sinhala / Tamil captions appear wrong or garbled
1. Make sure you have a **Google Gemini API key** configured under **Settings → AI Providers** — Gemini native audio is significantly more accurate for Sinhala and mixed Sinhala + English (`si-en`) speech than Whisper alone.
2. Set the source dropdown to **Edited Timeline Dialogue (Recommended)** so background music is excluded when possible.
3. Choose **Sinhala (සිංහල)** or **Sinhala + English (Mixed)** explicitly if auto-detection picks the wrong language.
4. For rendering, RapidCUT automatically uses Windows' built-in **`Nirmala UI`** font. Ensure you have not manually removed `Nirmala UI` from `C:\Windows\Fonts`.

## Auto-Update check fails or shows offline
- Verify your internet connection and firewall allow HTTPS connections to `github.com`, `api.github.com`, and `raw.githubusercontent.com`.
- If GitHub's hourly API rate limit is reached, RapidCUT automatically falls back to `version.json` on the public release repository.
- You can always download the latest installer directly from the [Releases page](https://github.com/ChamikaSamaraweera/RapidCut-AI-Video-Studio/releases/latest).

## NVIDIA NVENC option is unavailable
- Update your NVIDIA GeForce/Studio driver.
- Open **Settings → Engine & GPU** to check `NVENC H.264: Supported`.
- If your PC does not have an NVIDIA GPU, RapidCUT automatically uses bundled **`libx264`** CPU encoding.

## Gemini API error 404 (`gemini-2.5-flash` no longer available)
- Open **Settings → AI Providers** and select **`gemini-3.5-flash-lite`** (default in `v1.0.3+`). RapidCUT also auto-migrates retired Gemini model IDs on startup.

## Where are my projects and settings stored?
```
%APPDATA%\RapidCUT\
```
Your original video, image, and audio files remain in their original folders on your PC and are never uploaded when editing locally.
