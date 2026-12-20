# Installation Guide

## 1. Download the Installer

Download the latest Windows installer from the [GitHub Releases page](https://github.com/ChamikaSamaraweera/RapidCut-AI-Video-Studio/releases/latest):

- File name: `RapidCUT Setup <version>.exe`
- Architecture: Windows 10 / 11 (64-bit)

## 2. Run Setup

1. Double-click **`RapidCUT Setup 1.0.4.exe`**.
2. If **Windows Defender SmartScreen** appears (*"Windows protected your PC"*), click **More info → Run anyway**. This appears because the installer is not yet signed with a paid EV code-signing certificate.
3. Choose your installation directory (optional) and click **Install**.
4. Desktop and Start Menu shortcuts for **RapidCUT** are created automatically.

## 3. Bundled FFmpeg & GPU Acceleration

- **No extra installs required.** RapidCUT ships with bundled `ffmpeg.exe` and `ffprobe.exe` inside `resources\bin\`.
- If your PC has an NVIDIA GPU with up-to-date drivers, RapidCUT automatically detects **NVENC H.264 / HEVC** for fast hardware-accelerated exports.
- You can verify detected capabilities anytime under **Settings → Engine & GPU**.

## 4. Automatic Updates

RapidCUT automatically checks this repository shortly after launch:

- When a newer version is released, an **Update Available** alert appears showing the version jump, installer size, and release notes.
- Click **Download & Install Update** to download the installer in-app with live progress and launch the upgrade automatically.
- You can also click **Skip This Version**, **Remind Me Later**, or disable startup checks under **Settings → Engine & GPU → Software Updates**.
- To check manually at any time, click the **`v1.0.4`** badge on the Home screen or click **Check for Updates Now** in Settings.

## 5. Updating Over an Existing Version

You do **not** need to uninstall the previous version before upgrading. Running the newer `RapidCUT Setup <version>.exe` upgrades the application in place while keeping your saved projects and settings in:

```
%APPDATA%\RapidCUT\
```
