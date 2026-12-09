# Changelog

All notable public release changes to **MediaDownloader** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.1.2] - 2026-12-09

### Initial Public Release
- **MediaDownloader Setup Installer (`MediaDownloader-Setup-v0.1.2-x64.exe`) & Portable Bundle (`MediaDownloader-Portable-v0.1.2-x64.zip`):**
  - Lightweight native Windows desktop media downloader built with **Tauri 2 + Rust + Svelte 5** (`~7.3 MB` executable), launching in Day (Light) mode on first run (and remembering Light/Dark preference thereafter) sized symmetrically to **75% of the desktop work area**.
  - Central Link Hub with instant website & media type identification, fast preview peek, multi-URL batch paste, and clipboard detection.
  - Smart Format Picker: Video (grouped resolutions, FPS/HDR badges, `H.264`/`VP9`/`AV1` codec chips, exact/estimated combined file sizes, and Facebook `HD`/`SD` HTTP `HEAD` sizes), Audio (zero-reencode original streams + FFmpeg MP3/M4A/Opus/FLAC/WAV presets), Images/Thumbnails with Rust proxy, and Playlist batch queuing.
  - Multi-threaded download queue (1–10 parallel jobs) with 8–32 thread segmented HTTP byte-range downloads for direct & progressive streams plus `-N` parallel DASH/HLS fragments.
  - Anonymous-first pipeline with automatic Vimeo (`player.vimeo.com`) and X/Twitter (`api.fxtwitter.com`) anonymous fallbacks, `gallery-dl` integration, HTML media scraping, and an isolated built-in **Capture Browser** for JavaScript-heavy sites.
  - Built-in isolated in-app Sign-In with a **6-layer encrypted session vault** (Windows DPAPI + optional Argon2id / AES-256-GCM Master Passphrase Lock, in-RAM headers, and RAII zero-overwrite shredding — zero browser extensions or `cookies.txt` files).
