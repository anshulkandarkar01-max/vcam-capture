<p align="center">
  <img src="./docs/vcam-logo.png" alt="Vcam Capture" width="64" height="64">
</p>

<h1 align="center">Vcam Capture</h1>

<p align="center">
  Turn your Android phone into a low-latency USB or Wi-Fi webcam for Windows — or stream directly to another phone.
</p>

<p align="center">
  <a href="https://vcam-capture.netlify.app"><img src="https://img.shields.io/badge/Website-vcam--capture.netlify.app-0d7a52?style=flat-square" alt="Website"></a>
  <a href="https://github.com/anshulkandarkar01-max/vcam-capture/releases/tag/v2.0.0"><img src="https://img.shields.io/badge/Release-v2.0.0-1f2328?style=flat-square" alt="Version 2.0.0"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-1f2328?style=flat-square" alt="Windows 10/11">
  <img src="https://img.shields.io/badge/Android-8.0%2B-1f2328?style=flat-square" alt="Android 8.0+">
</p>

<p align="center">
  <img src="./docs/preview-live.webp" alt="Vcam Capture Windows receiver streaming live H.264 video alongside Android fullscreen controls" width="900">
</p>

---

## Downloads (`v2.0.0`)

| Platform | File | Size | Notes |
| --- | --- | --- | --- |
| **Windows 10 / 11 (x64)** | [VcamCapture_Setup_v2.0.0.exe](https://github.com/anshulkandarkar01-max/vcam-capture/releases/download/v2.0.0/VcamCapture_Setup_v2.0.0.exe) | 72 MB | Self-contained app, 64-bit & 32-bit virtual camera drivers, bundled `adb.exe`, firewall rules & uninstaller |
| **Android 8.0+** | [VcamCapture-Android-v2.0.0.apk](https://github.com/anshulkandarkar01-max/vcam-capture/releases/download/v2.0.0/VcamCapture-Android-v2.0.0.apk) | 16.7 MB | Sender (camera) & Receiver (monitor) modes |

> **SmartScreen note:** v2.0.0 is unsigned, so Windows SmartScreen may prompt on launch — choose **More info → Run anyway**.

---

## Key Features

- **USB (ADB) & Wi-Fi / Hotspot** — Lowest-latency cable mode (no USB tethering, no Android Studio) or wireless auto-discovery on port `4747`.
- **Two-way connection** — Connect from either your phone or Windows.
- **Hardware H.264 video** with automatic JPEG fallback for smooth low-latency streaming.
- **Virtual camera built in** — 64-bit & 32-bit DirectShow drivers registered automatically during setup.
- **Color presets & backgrounds** — Natural, iPhone Vivid, Studio Warm, Cool Crisp, Cinematic, B&W, portrait/scene blur, custom image & green screen.
- **Clear audio** — 48 kHz mono PCM with echo cancellation & mute control.
- **Phone-to-phone mode** — Stream live camera video and audio directly from one Android phone to another.
- **Private & local only** — Zero cloud servers, zero accounts, IP address masked by default.

## Works In

Discord · OBS Studio · Zoom · Microsoft Teams · Google Meet · Chrome · Edge · Firefox

## Quick Setup

### USB cable (recommended)
1. Install `VcamCapture_Setup_v2.0.0.exe` on Windows and the APK on Android.
2. On Android: **Settings → About phone →** tap **Build number** 7 times → enable **USB debugging** in Developer options.
3. Plug in a data USB cable, tap **Allow** on your phone, then open the **USB** tab on Windows → **Refresh → Connect**.
4. Pick **Vcam Capture Virtual Camera** in Discord, OBS, Zoom, or Meet *(fully quit & reopen Discord once if it was already running)*.

### Wi-Fi / Mobile Hotspot
1. Connect both devices to the same Wi-Fi or your phone's Mobile Hotspot.
2. Open Vcam Capture on both devices, pick your discovered phone, and press **Connect** from either side.

---

## Source Code & License

This public repository hosts **official binary releases and documentation only**. Source code is closed. See [LICENSE](./LICENSE) — **All Rights Reserved** (free to download and use; no redistribution, modification, or re-branding).

For bug reports or feature requests, open an issue in this repository or visit **[vcam-capture.netlify.app](https://vcam-capture.netlify.app)**.

---
<p align="center">Made by Anshul &middot; &copy; 2026 Vcam Capture</p>
