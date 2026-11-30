Welcome to the **YTGet** wiki — the documentation hub for [YTGet](https://github.com/ErfanNamira/ytget-gui), a modern, cross-platform YouTube downloader powered by [yt-dlp](https://github.com/yt-dlp/yt-dlp).

<p align="center">
  <img src="https://erfannamira.github.io/ytget-gui/assets/img/app-main.jpg" alt="YTGet main window" width="720" />
</p>

YTGet wraps the power of yt-dlp in a clean, friendly queue-based interface: paste a link, pick a format, hit Start — grab a single clip or archive an entire channel, with full control over naming, pacing and output.

## 🚀 Quick links

| Page | What's inside |
|---|---|
| [Installation](./Installation) | Windows, macOS, Linux and PyPI setup |
| [Getting Started](./Getting-Started) | Your first download in two minutes |
| [Recording Types & Formats](./Recording-Types-and-Formats) | Video presets, audio formats, codecs, clips and chapters |
| [Queue Management](./Queue-Management) | The queue, bulk actions, retries, type changes |
| [Tools](./Tools) | The Tools menu: cover cropping, clipboard watcher and friends |
| [Lyrics Tool](./Lyrics-Tool) | Fetch time-synced `.lrc` lyrics for your whole library |
| [Spotify & SpotDL](./Spotify-and-SpotDL) | Downloading Spotify links, tracks and playlists |
| [Preferences Guide](./Preferences) | Every settings page explained |
| [Automation](./Automation) | Clipboard watcher, scheduler, tray, run at sign-in |
| [Network & Privacy](./Network-and-Privacy) | Proxy, cookies, SSL, rate limiting |
| [Keyboard Shortcuts](./Keyboard-Shortcuts) | Every shortcut in one table |
| [Troubleshooting](./Troubleshooting) | Fixes for the most common errors |
| [FAQ](./FAQ) | Frequently asked questions |
| [Development](./Development) | Building from source, running tests, packaging |

## ✨ Feature highlights

- 🖥️ **Cross-platform** — Windows, macOS and Linux, each with standalone builds that bundle every dependency.
- 🎨 **Refined interface** — one dark-glass design system, refreshed in 2.8.6: focus rings, pressed states, graded text tiers and restyled tabs and menus.
- 🎞️ **480p → 8K video, MP3/FLAC/Opus audio** — with embedded art, tags and metadata.
- 🎤 **Synced lyrics** — the built-in [Lyrics tool](./Lyrics-Tool) writes time-synced `.lrc` files next to any music library.
- 🔄 **A real queue** — hundreds of items, live progress and codec-aware size estimates, background saves, instant stop.
- 🤖 **Automation built in** — clipboard watcher, system tray, scheduler, run at sign-in.
- 🛡️ **Keeps up with YouTube** — smart client/Deno handling for recent yt-dlp extractor changes and an anti-429 pacing preset.

## 📦 Download

Grab the latest release from the [releases page](https://github.com/ErfanNamira/ytget-gui/releases/latest) — see [Installation](./Installation) for per-platform steps.

| Platform | Formats |
|---|---|
| 🪟 Windows | Installer (per-user, no admin), portable ZIP / 7z |
| 🐧 Linux | tar.gz / 7z, or `pip install ytget-gui` |
| 🍎 macOS | Apple Silicon & Intel builds |

## 💬 Community

- 🐛 [Report a bug](https://github.com/ErfanNamira/ytget-gui/issues) or request a feature
- 📖 [Changelog](https://github.com/ErfanNamira/ytget-gui/blob/main/CHANGELOG.md) and [release notes](https://github.com/ErfanNamira/ytget-gui/blob/main/RELEASE_NOTES.md)
- 🌐 [Website](https://erfannamira.github.io/ytget-gui/) · [فارسی](https://erfannamira.github.io/ytget-gui/fa.html)

> **Tip:** stuck on an error? Check [Troubleshooting](./Troubleshooting) first — it covers the messages YTGet itself can't fix for you, like "Requested format is not available" and HTTP 429 rate limits.
