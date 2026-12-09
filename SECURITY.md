# Security Policy & Architecture — MediaDownloader

**Last Updated:** November 29, 2026

MediaDownloader is engineered with a defense-in-depth security model for local media extraction and optional site authentication.

---

## 1. 6-Layer Session Vault Architecture

1. **OS-Bound Encryption at Rest:** Saved site sessions are stored in `%APPDATA%\MediaDownloader\sessions.vault`, encrypted on Windows via **Windows DPAPI** (`CryptProtectData` bound to the current Windows user account + application-specific entropy). Plaintext `cookies.txt` files are never used, and any legacy file is zero-overwritten and removed on startup.
2. **Optional Master Passphrase Lock:** Users can optionally layer a Master Passphrase derived via **Argon2id** + **AES-256-GCM** on top of DPAPI, with in-memory `Zeroizing` key material and instant manual lock.
3. **Isolated Login WebView + Profile Auto-Wipe:** In-app sign-in opens an isolated temporary WebView2 profile (separate from Chrome/Edge), extracts only allowlisted domain cookies via Tauri's native `cookies()` API, clears browsing data, and deletes the temporary profile folder. MediaDownloader never handles raw passwords.
4. **Domain-Scoped Ephemeral Hand-Off & RAII Shredding:** Native HTTP requests inject `Cookie:` headers purely in RAM. When `yt-dlp` or `gallery-dl` requires a session, only that single site's cookies are written to a randomized temp file wrapped in an RAII guard that overwrites the file with zeros and deletes it immediately on completion/drop (plus a startup crash sweep).
5. **Anonymous-First Policy:** Links are probed anonymously first by default; encrypted sessions only engage on login walls or when explicitly enabled per site.
6. **Zero Open Local Ports & CSP-Immune Capture Browser:** MediaDownloader opens no local TCP/HTTP listening ports. The built-in Capture Browser communicates discovered media URLs via a randomized per-window title channel without exposing Tauri IPC to untrusted remote web pages.

---

## 2. Least-Privilege Installation

- The Windows NSIS installer runs with `RequestExecutionLevel user` (no Administrator / UAC elevation required) and installs under `%LOCALAPPDATA%\Programs\MediaDownloader`.

---

## 3. Supported Versions

| Version | Supported |
| :--- | :--- |
| **`0.1.x` (Latest Release)** | ✅ Supported |

---

## 4. Reporting a Vulnerability

Please do not disclose security vulnerabilities in public issues before a fix is available. Report privately via [GitHub Security Advisories](https://github.com/treatacookie/MediaDownloader/security/advisories/new) or open a minimal contact issue on [https://github.com/treatacookie/MediaDownloader/issues](https://github.com/treatacookie/MediaDownloader/issues).
