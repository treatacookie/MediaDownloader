# Third-Party Notices — MediaDownloader

MediaDownloader is built with and orchestrates the following open-source software:

## Bundled / Compiled Dependencies
- **Tauri v2** (MIT / Apache-2.0) — https://tauri.app
- **Svelte 5** (MIT) — https://svelte.dev
- **Tokio** (MIT) — https://tokio.rs
- **reqwest** (MIT / Apache-2.0) — https://github.com/seanmonstar/reqwest
- **rustls** (Apache-2.0 / ISC / MIT) — https://github.com/rustls/rustls
- **aes-gcm / argon2 / zeroize** (RustCrypto, MIT / Apache-2.0) — https://github.com/RustCrypto
- **serde / serde_json / regex / url / zip / dirs / base64 / windows-sys** (MIT / Apache-2.0)

## External Engines Managed Locally at Runtime
These independent projects are downloaded on demand from their official release channels into `%LOCALAPPDATA%\MediaDownloader\tools\` and are not statically linked into `MediaDownloader.exe`:

- **yt-dlp** (Unlicense) — https://github.com/yt-dlp/yt-dlp
- **gallery-dl** (GPL-2.0) — https://codeberg.org/mikf/gallery-dl
- **FFmpeg / FFprobe** (LGPL / GPL — BtbN official builds) — https://ffmpeg.org
- **Deno** (MIT) — https://deno.com
