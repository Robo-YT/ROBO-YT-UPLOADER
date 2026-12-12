# ROBO YT UPLOADER

Automated **YouTube Shorts & 16:9 Clip Uploader** for live streamers using **OBS Studio**, **Aitum Vertical**, and **Streamer.bot**.

> **Binary-only release:** Download the latest Windows package from the **Releases** tab.

---

## Features
- **3 Clip Modes**:
  - **9:16 Vertical Shorts (Aitum Vertical Backtrack)**
  - **16:9 Landscape Video (OBS Replay Buffer)**
  - **9:16 Short from 16:9 OBS (FFmpeg Auto-Crop)** — *Center Crop* or *Blur Background*, with optional PNG **Watermark/Logo**, low CPU priority, and automatic NVIDIA `h264_nvenc` acceleration.
- **Multi-Platform Chat (`!clip` / `!clip <Your Title>`)**:
  - Viewers trigger `!clip` from **YouTube**, **Twitch**, or **Kick** chat (via Streamer.bot).
  - Video uploads to **YouTube**, and Streamer.bot replies with the YouTube link on the platform where `!clip` was triggered.
- **Smart Auto-Fill Metadata**:
  - Detects your active YouTube live stream title and running game (40+ games built in) across all 15 YouTube categories with 10+ rotating titles & descriptions each.
  - Built-in **Custom Presets** tab to add your own games and title templates.
- **Save Only Mode & Auto-Cleanup**:
  - Save clips locally into `Saved_Clips` without uploading, keep/replace cropped 9:16 copies, or auto-delete old clips (keeping the latest 3).
- **Failed Upload Retry Queue**:
  - Automatically queues failed uploads for 1-click retry from the **History & Logs** tab.
- **Security & Privacy**:
  - Bring-your-own Google OAuth `client_secret.json` (in-app step-by-step guide included).
  - OAuth tokens encrypted locally with **Windows DPAPI** (`token.dpapi`).
  - Zero telemetry, zero tracking, zero ads.
- **Themes & Live Status**:
  - 4 synced themes (*Dark*, *Midnight Blue*, *Gaming Purple*, *Light*) and live header badges for **OBS**, **Streamer.bot**, and **Aitum**.

---

## System Requirements
- **Windows 10 / Windows 11 (64-bit)**
- **OBS Studio** (v28+ recommended for built-in OBS WebSocket)
- **Streamer.bot** (connected to OBS WebSocket and your chat platform(s))
- **FFmpeg** (bundled inside the release package for 9:16 auto-cropping)

> **Windows SmartScreen Note:** Because this release is not yet code-signed with a paid certificate, Windows SmartScreen may show *"Windows protected your PC"* on first launch. Click **More info → Run anyway** after verifying the file hash against `SHA256SUMS.txt`.

---

## Quick Start
1. Extract `ROBO_YT_UPLOADER_v1.0.0_Windows.zip`.
2. Run **`ROBO YT UPLOADER.exe`**.
3. Follow the 7-step guide in **Tab 1 (Account)** to select your `client_secret.json` and connect YouTube.
4. Pick your Clip Mode in **Tab 2 (Clip & Video)**.
5. Apply OBS / Aitum & Streamer.bot settings in **Tab 3 (OBS & Streamer.bot)**.
6. Close the Setup window when streaming — Streamer.bot runs it automatically whenever someone types `!clip`!

---

## Documentation
- [Privacy Policy](PRIVACY.md)
- [Security Policy](SECURITY.md)
- [Release Notes](RELEASE_NOTES.md)
- [License & Third-Party Notices](LICENSE.txt)
- [SHA-256 Checksums](SHA256SUMS.txt)
