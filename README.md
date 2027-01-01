# 🍃 Tanuyomi - Official Releases

<p align="center">
  🌐 <strong>English</strong> | <a href="./README.ja.md">日本語</a>
</p>

<p align="center">
  <strong>Your personal library, right in any browser on your home Wi-Fi.</strong><br>
  A lightweight, zero-config portable media server for browsing large manga/book archives (ZIP / CBZ / PDF) and streaming videos to PCs, phones, tablets, and VR headsets.
</p>

<p align="center">
  <a href="https://github.com/nullPonta/tanuyomi-release/releases"><img src="https://img.shields.io/github/v/release/nullPonta/tanuyomi-release?include_prereleases&label=Latest%20Release&color=2ea44f" alt="Latest Release"></a>
  <a href="https://nullponta.github.io/tanuyomi-website/"><img src="https://img.shields.io/badge/Website-Live-brightgreen" alt="Official Website"></a>
  <a href="https://ci-en.net/creator/40053"><img src="https://img.shields.io/badge/Ci--en-Official%20Creator-orange" alt="Ci-en"></a>
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-blue" alt="Platform">
</p>

---

## 📌 Official Links

- 🌐 **Official Website**: [https://nullponta.github.io/tanuyomi-website/](https://nullponta.github.io/tanuyomi-website/)
- 📦 **Downloads & Changelog (GitHub Releases)**: [https://github.com/nullPonta/tanuyomi-release/releases](https://github.com/nullPonta/tanuyomi-release/releases)
- 🐛 **Bug Reports & Feature Requests (GitHub Issues)**: [https://github.com/nullPonta/tanuyomi-release/issues](https://github.com/nullPonta/tanuyomi-release/issues)
- 🍃 **Ci-en Official Creator Page (Devlog / Announcements, mainly in Japanese)**: [https://ci-en.net/creator/40053](https://ci-en.net/creator/40053)

---

## 📖 What is Tanuyomi?

**Tanuyomi** is a self-hosted, local-first media server that lets you browse manga/book archives (`ZIP` / `CBZ` / `PDF`), image folders, and video collections stored on your PC or home server — directly from standard web browsers on PCs, smartphones, tablets, and VR headsets (such as Meta Quest) over your home Wi-Fi.

No installer, Docker stack, or external database setup is required. Just extract the archive, launch the app, and start reading or watching.

### ✨ Key Features

- **📖 Smooth Manga, Image & PDF Viewer**:
  - Read `ZIP` / `CBZ` / `PDF` and image formats (`WebP`, `AVIF`, `BPG`, `PNG`, `JPG`, `GIF`, etc.) directly without extracting archives.
  - Supports single-page and double-page spread modes (right-to-left & left-to-right) with automatic cover detection and spread alignment.
  - Fast touch swipe gestures on mobile and keyboard shortcuts on PC (`F` for fullscreen, `R` for 90° rotation, `L` for thumbnail drawer, etc.).
  - Thumbnail overview drawer for instant page jumping, plus PWA support.
- **🎬 Video Player with 100-Scene Seek & On-Demand HLS**:
  - Generates **100 evenly-spaced scene thumbnails** per video so you can scrub visually and jump straight to the scene you want.
  - Plays `MP4` / `WebM` / `MKV` directly, and streams browser-unsupported containers (`AVI`, `FLV`, `WMV`, `MPEG`, `TS`, `MOV`, etc.) or incompatible codecs on demand via bundled **FFmpeg HLS**.
  - Prefers hardware encoding (`NVENC`, `QSV`, `AMF`, `VideoToolbox`, `VA-API`, etc.) with automatic software fallback.
  - Multi-audio track switching, playback speed control (`0.5x` – `2.0x`), fullscreen playback, and keyboard shortcuts.
- **💻 Desktop Control Panel, Easy Connect & VR Support**:
  - Graphical control panel displaying server status, local LAN IP address, and port (default: `5005`).
  - Built-in **QR code connection** and mDNS (`tanuyomi.local`) so phones and tablets can connect instantly without typing URLs.
  - Works smoothly in the built-in browser of **Meta Quest** and other VR headsets for big-screen viewing — no dedicated VR app or link cable required.
  - Includes `--headless` / `--no-gui` console mode for servers and NAS devices.
- **📁 Built-in Web Filer & Background Jobs**:
  - Create folders, rename files, and organize your library directly from the web UI.
  - Run background jobs safely with CPU load control: extract high-resolution images from PDFs into ZIP archives, batch-convert archive images to WebP, and compress or trim videos.
- **🔒 Home LAN Security & Multilingual UI**:
  - Optional password login, login rate limiting, and local device-approval prompt right from Settings.
  - 100% local-only — no accounts, no cloud sync, and no telemetry.
  - UI available in **English**, **Japanese**, and **Simplified Chinese**.
- **🚀 Portable & Fast**:
  - Built with .NET 10, ASP.NET Core Blazor Server, SQLite WAL, and Avalonia UI for low memory usage and snappy response times.
  - Windows builds bundle FFmpeg, Poppler, libbpg, and SQLite. Linux builds (`x64` / `ARM64`) also bundle FFmpeg (`poppler-utils` needed only for PDF rendering).
  - Makes zero registry changes — move the folder freely or run from portable storage.
- **🔄 In-App One-Click Auto-Update**:
  - Check for updates directly from Settings and apply verified updates with automatic restart.

---

## 📦 Download Packages

Download the archive for your platform from [GitHub Releases](https://github.com/nullPonta/tanuyomi-release/releases).

| Package                                     | Platform                              | Approx. Size | Notes & Requirements                                                                 |
| :------------------------------------------ | :------------------------------------ | :----------- | :----------------------------------------------------------------------------------- |
| **`tanuyomi-<version>-win-x64.zip`**        | **Windows 10 / 11 (64-bit)**          | ~149 MB      | **Recommended** — Bundles FFmpeg, Poppler, libbpg & SQLite; unzip and run            |
| **`tanuyomi-<version>-osx-arm64.tar.gz`**   | **macOS (Apple Silicon: M1–M4)**      | ~80 MB       | Uses Homebrew tools (`brew install ffmpeg poppler`)                                  |
| **`tanuyomi-<version>-linux-x64.tar.gz`**   | **Linux x64 (Ubuntu / Debian, etc.)** | ~151 MB      | **FFmpeg bundled** (install `poppler-utils` for PDF rendering)                       |
| **`tanuyomi-<version>-linux-arm64.tar.gz`** | **Linux ARM64 (Raspberry Pi 4/5, etc.)** | ~140 MB   | **FFmpeg bundled** (install `poppler-utils` for PDF rendering)                       |

> [!TIP]
> `version.json` in each release is metadata used automatically by the in-app updater (`AppUpdateService`). You do not need to download it for manual installation.

---

## 🚀 Quick Start

### 1. Download & Extract
1. Download the package for your OS from [GitHub Releases](https://github.com/nullPonta/tanuyomi-release/releases).
2. Extract it to any writable folder (e.g., `C:\Tools\Tanuyomi\` or your Desktop).
   - Avoid protected system folders such as `C:\Program Files\` because settings and caches are stored in `workingData/` next to the executable.

### 2. Launch
- **Windows**: Double-click **`tanuyomi.exe`** to open the desktop control panel.
- **macOS / Linux**: Open a terminal in the extracted folder, grant execute permission if needed, and launch:
  ```bash
  chmod +x ./tanuyomi
  ./tanuyomi
  ```
  For headless servers or NAS devices without a GUI, pass `--headless` (or `--no-gui`):
  ```bash
  ./tanuyomi --headless
  ```

### 3. Open in Your PC Browser
- Your default browser opens automatically, or visit `http://localhost:5005`.
- Open **Settings** (or the first-run dialog) and add your manga/video folder as a **root folder**. Thumbnail generation starts automatically.

### 4. Connect from Phones, Tablets, or VR Headsets
1. Connect your phone, tablet, or VR headset (such as Meta Quest) to the same home Wi-Fi (LAN) as the host PC.
2. Scan the **QR code** shown in the desktop control panel, or open `http://tanuyomi.local:5005` / `http://192.168.x.x:5005` in your browser.
3. No dedicated app installation required — Safari, Chrome, and VR built-in browsers work out of the box!

---

## 🔄 How to Update

### Option A: In-App Auto-Update (Recommended)
1. In Tanuyomi, go to **Settings → Maintenance & Advanced** and click **Check for Updates**.
2. When a new version appears, click **Update Now**.
3. The app downloads, verifies (SHA-256), replaces files, and restarts automatically.

### Option B: Manual Overwrite
1. Stop the running Tanuyomi instance (close the desktop control panel, or click **Stop Server** under **Settings → General**).
2. Extract the new release archive and overwrite the files in your existing folder.
   - Your settings, favorites, reading progress (`workingData/tanuyomi.db`), and thumbnail caches are preserved automatically.
3. Launch `tanuyomi.exe` (or `./tanuyomi` on macOS / Linux) again.

---

## ⚠️ FAQ

<details>
<summary><strong>Q. Windows SmartScreen ("Windows protected your PC") appears on first launch</strong></summary>

Tanuyomi is solo-developed freeware and is not signed with an expensive commercial EV code-signing certificate. It is not malicious software, and you can verify file integrity using the SHA-256 checksums published in `version.json` and the GitHub Release asset digests.  
Click **More info**, then click **Run anyway** to start the app.
</details>

<details>
<summary><strong>Q. I cannot connect from my phone or tablet</strong></summary>

Please check the following:
1. **Same Wi-Fi**: Ensure your PC and mobile device are connected to the same router/LAN (guest Wi-Fi with AP/client isolation blocks local connections).
2. **Windows Firewall**: Allow access on **Private networks** when prompted on first launch.
3. **Network Scope**: In **Settings**, make sure the server listen scope is set to allow LAN devices on the same network.
</details>

<details>
<summary><strong>Q. Can I access Tanuyomi remotely from outside my home network?</strong></summary>

Tanuyomi is designed primarily for **private home LANs**. You can enable password login, login rate limiting, and local device approval from Settings, **however you should never expose it directly to the public internet via router port forwarding**.  
If you need remote access, use a secure mesh VPN such as **Tailscale** or **WireGuard**.
</details>

<details>
<summary><strong>Q. Video thumbnails or PDFs are not showing on Linux / macOS</strong></summary>

- **Linux (`x64` / `ARM64`)**: **FFmpeg is already bundled**, so video thumbnails and HLS playback work out of the box. Install `poppler` only if you need PDF rendering:
  - **Ubuntu / Debian**: `sudo apt update && sudo apt install -y poppler-utils`
  - **Arch Linux**: `sudo pacman -S poppler`
- **macOS (Apple Silicon)**: Both FFmpeg and Poppler need to be installed separately via Homebrew:
  - **macOS**: `brew install ffmpeg poppler`
</details>

---

## 💬 Feedback & Community

Bug reports, feature requests, and feedback are always welcome!

- **Bug Reports & Feature Requests**: [GitHub Issues](https://github.com/nullPonta/tanuyomi-release/issues)
- **Devlog & Inquiries (mainly in Japanese)**: [Ci-en Official Creator Page](https://ci-en.net/creator/40053)

---

## 📜 License & Credits

- **Tanuyomi itself**:
  - **Freeware (closed-source / proprietary)** for personal, non-commercial use.
  - 100% local-only — no accounts, no cloud features, and no telemetry. See the bundled `LICENSE.txt` for full terms.
- **Bundled / Used Third-Party OSS**:
  - [FFmpeg](https://ffmpeg.org/) (`LGPL-3.0-or-later`)
  - [Poppler](https://poppler.freedesktop.org/) (`GPL v2/v3`)
  - [libbpg](https://bellard.org/bpg/) (`LGPL v2.1+ / BSD`)
  - [hls.js](https://github.com/video-dev/hls.js/) (`Apache-2.0`)
  - [SQLite](https://www.sqlite.org/) (`Public Domain`)
- Full license notices and texts are included in the bundled `licenses` folder and in-app under `/docs`.
