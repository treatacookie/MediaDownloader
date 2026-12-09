# MediaDownloader

[![Latest Release](https://img.shields.io/github/v/release/treatacookie/MediaDownloader?label=Latest%20Release&color=0ea5e9)](https://github.com/treatacookie/MediaDownloader/releases/latest)
[![Platform: Windows 10/11](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078D6)](https://github.com/treatacookie/MediaDownloader/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-34d399)](./LICENSE)

**MediaDownloader** is a fast, lightweight, multi-threaded desktop media downloader built with **Tauri 2 + Rust + Svelte 5** (`~7.3 MB` native executable, zero Electron bloat, cross-platform architecture ready for Windows and macOS).

---

## Downloads

Grab the latest Windows release from [**GitHub Releases**](https://github.com/treatacookie/MediaDownloader/releases/latest):

- **`MediaDownloader-Setup-v0.1.2-x64.exe`** — Lightweight per-user Windows GUI installer (no admin rights required; installs to `%LOCALAPPDATA%\Programs\MediaDownloader`).
- **`MediaDownloader-Portable-v0.1.2-x64.zip`** — Zero-install portable bundle.
- **`SHA256SUMS.txt` & `latest.yml`** — Cryptographic SHA-256 and SHA-512 verification manifests.

On first launch, MediaDownloader automatically installs and keeps up to date its local media engines (`yt-dlp`, `FFmpeg`, `gallery-dl`, and `Deno`/`Node` JS runtime) inside `%LOCALAPPDATA%\MediaDownloader\tools\`.

---

## Key Features

- **Central Link Hub & Instant Site Identification:** Paste a link (or a multi-line batch) to immediately recognize the website and media type, preview thumbnail & metadata in `< 300 ms`, and browse every available resolution, codec (`H.264`, `VP9`, `AV1`), exact/estimated combined file size, audio stream, and image.
- **Multi-Engine Reliability Pipeline:**
  1. **Direct Media Fast-Path & Multi-Threaded Acceleration** — Native 8–32 thread segmented HTTP byte-range downloader for direct files and progressive single-file streams.
  2. **`yt-dlp` (`onedir` build) + `FFmpeg` + JS Runtime** — Video, audio, playlist, and chapter/metadata/thumbnail embedding across 1,800+ websites with parallel fragment downloads (`-N 8`).
  3. **Anonymous Fallback Resolvers** — Automatically resolves public Vimeo videos (`player.vimeo.com` embed config) and public X/Twitter videos & original-resolution photos with zero login required.
  4. **`gallery-dl`** — Multi-image carousels, galleries, and photo posts (Instagram, X/Twitter, Pinterest, Reddit, Pixiv, Imgur, DeviantArt, etc.).
  5. **HTML Media Scraper + Built-In Capture Browser** — Static HTML media extraction plus an isolated in-app Capture Browser to detect live `.m3u8`, `.mpd`, `.mp4`, audio, and high-resolution images on JavaScript-heavy sites.
- **Built-In In-App Sign-In & 6-Layer Encrypted Session Vault:**
  - Zero browser extensions and zero plaintext `cookies.txt` files.
  - Anonymous-first by default; sign into login-walled sites (Instagram, LinkedIn, Facebook, Vimeo, X, YouTube, or custom domains) in an isolated WebView window supporting 2FA & passkeys.
  - Sessions are encrypted at rest with **Windows DPAPI** (user-bound) + optional **Argon2id / AES-256-GCM Master Passphrase Lock**, injected purely in RAM for native requests, and zero-overwritten/shredded on drop for single-site engine hand-offs.
- **Thoughtful Desktop Ergonomics:** Launches in **Day (Light) mode** on first run (remembers Light/Dark theme thereafter), sizes symmetrically to **75% of the desktop work area** (excluding taskbar), and provides a concurrent download queue with live speed, ETA, Pause/Resume, Cancel, Retry, Open File, and Reveal in Explorer.

---

## Documentation

- [Security Policy & Vault Architecture](./SECURITY.md)
- [Privacy Policy](./PRIVACY.md)
- [Terms of Use](./TERMS.md)
- [Third-Party Notices](./THIRD_PARTY_NOTICES.md)
- [Changelog](./CHANGELOG.md)
- [License (MIT)](./LICENSE)
