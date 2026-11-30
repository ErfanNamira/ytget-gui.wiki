# Tools

The **Tools** menu holds the utilities that work on your library rather than on a single link.

- **Fetch Synchronized Lyrics…** — has its own page: [Lyrics Tool](./Lyrics-Tool)
- **Crop Audio Covers Now** — see below
- **Clipboard Watcher** — see [Automation](./Automation#clipboard-watcher)
- **Queue Clipboard Now** — see [Automation](./Automation#queue-clipboard-now)

## Crop Audio Covers

**Tools → Crop Audio Covers Now** rewrites the embedded cover art of every audio file in your download folder, center-cropping it to a perfect **1:1 square**.

Why: YouTube thumbnails come in all aspect ratios, and many music players display non-square covers with ugly letterboxing. The crop pass fixes the whole library in one go.

Details:

- Handles **MP3 (ID3 APIC), FLAC, Ogg Opus/Vorbis, MP4/M4A**.
- Runs automatically over each finished download when enabled in **Preferences → Processing**; the menu item is the manual, folder-wide pass.
- Already-square covers are left untouched; unreadable art is skipped, not fatal.
- Safe to cancel — it stops after the current file.
- One bad file never stops the pass.

## Lyrics Tool

Introduced in 2.8.6. Full documentation: **[Lyrics Tool](./Lyrics-Tool)**.

## Clipboard Watcher

Toggles automatic queueing of supported links as you copy them (`Ctrl+Shift+V`). Configuration lives in **Preferences → Watcher** — per-site format presets, unlisted-video policy, notifications and more. See [Automation](./Automation#clipboard-watcher).

## Queue Clipboard Now

One-shot version of the watcher: queue whatever supported link is currently in your clipboard, without enabling the watcher itself. Handy for "paste into the browser, queue from the browser" workflows.
