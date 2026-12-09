# Privacy Policy — MediaDownloader

**Last Updated:** November 29, 2026

**MediaDownloader** is built with a **100% local-first privacy architecture**.

The maintainers (**TreatACookie / MediaDownloader**) do not operate central tracking servers, do not collect analytics or telemetry, and never receive or see the URLs you inspect, the files you download, or your site sessions.

---

## 1. Local Data Stored on Your Device

All application state stays exclusively on your local PC:

- **Settings & Download History:** `%APPDATA%\MediaDownloader\settings.json` and `history.json` (signed ephemeral CDN stream URLs are never persisted to history).
- **Encrypted Session Vault (Optional):** If you choose to sign into a website inside MediaDownloader's built-in Sign-In window, only allowlisted domain session cookies are stored in `%APPDATA%\MediaDownloader\sessions.vault`, encrypted with Windows DPAPI (and optionally an Argon2id + AES-256-GCM Master Passphrase). MediaDownloader never reads or stores your raw passwords.
- **Local Engines & Thumbnail Cache:** `%LOCALAPPDATA%\MediaDownloader\tools\` and `cache\`.

You can sign out of individual sites or permanently shred all stored sessions anytime via **Settings → Accounts & Vault → Wipe All**.

---

## 2. External Network Connections

MediaDownloader connects to external hosts **only** in two user-driven circumstances:

1. **Inspecting & Downloading URLs You Paste:** Direct connections from your computer to the websites/CDNs you paste (anonymous by default unless you sign in and opt to use a saved session).
2. **Engine Setup & Optional Daily Engine Updates:** Fetching official releases of `yt-dlp`, `FFmpeg`, `Deno` (from GitHub Releases) and `gallery-dl` (from Codeberg Releases). Automatic daily engine checks can be toggled off anytime in **Settings → Engines & Updates**.

---

## 3. Contact

Questions or privacy inquiries can be opened at:
- **GitHub Issues:** [https://github.com/treatacookie/MediaDownloader/issues](https://github.com/treatacookie/MediaDownloader/issues)
