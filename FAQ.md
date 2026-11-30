# FAQ

## Is YTGet free?

Yes — MIT licensed, free and open source. All builds are published on the [releases page](https://github.com/ErfanNamira/ytget-gui/releases).

## Which sites are supported?

Anything [yt-dlp](https://github.com/yt-dlp/yt-dlp) supports (1000+ sites). YTGet recognizes YouTube, YouTube Music and Spotify links specially — with per-site format presets and metadata handling — and about 76 known sites get automatic type detection. Everything else can be pasted as a generic link.

## Does it download 4K / 8K?

Yes — presets run from 480p to 4320p (8K). The queue card shows the estimated size for the resolution *and codec* you picked, so an 8K AV1 download doesn't surprise you with an AVC-sized file.

## Can I get the same video in two formats?

Add it twice. Each queue row is an independent download with its own recording type — one row as 1080p MKV, another as MP3, both from the same URL.

## How do I download only part of a video?

Use the **ADVANCED** button before adding the link: set a clip start/end time. See [Recording Types & Formats](./Recording-Types-and-Formats#per-item-options-advanced).

## How do I download a private or age-restricted video?

Import cookies — **Preferences → Cookies** (from a browser) or **Settings → Set Cookies File…** (`cookies.txt`). See [Network & Privacy](./Network-and-Privacy#cookies).

## Where are my downloads?

In the folder shown in the bottom bar (default: your Downloads folder). Change it with **Settings → Set Download Folder…**.

## Where are the settings / logs / queue?

In YTGet's data folder — per-platform locations in [Installation](./Installation#-where-ytget-keeps-its-files). Settings in `config.json`, the queue in `queue.json`, logs in `logs/`.

## Does the queue survive a restart?

Yes. The queue is saved continuously; close YTGet (or crash) mid-run and every pending item is back when you reopen, with its type, options and details.

## Can YTGet download overnight and shut down the PC?

Yes — see the overnight recipe in [Automation](./Automation#the-overnight-recipe): schedule the start, enable request pacing, set "When the Queue Finishes" to Sleep or Shut Down. The power action is skipped if any item failed.

## How do I get lyrics for my music?

Two ways, both built in: the [Lyrics tool](./Lyrics-Tool) (**Tools → Fetch Synchronized Lyrics…**) scans any folder and writes time-synced `.lrc` sidecars, and Spotify downloads can fetch lyrics per-track during the download. They combine — the Lyrics tool skips tracks that already have an `.lrc`.

## Why is one file downloading at a time?

By design — serial downloads are the single best defense against YouTube's rate limits. Bulk throughput comes from the queue running unattended, not from parallel connections.

## Is there a portable version?

Yes — the Windows ZIP/7z builds are fully portable; extract and run. No installation, no admin, nothing in the registry.

## Does YTGet phone home?

No telemetry, no analytics. Update checks query GitHub for the latest release tag, and only when you open the update manager. See [Network & Privacy](./Network-and-Privacy#privacy).

## How do I update yt-dlp without updating the app?

**Help → Check for Updates** — app, yt-dlp and Deno update independently, one click each. Keeping yt-dlp current is the first fix for most YouTube breakages (see [Troubleshooting](./Troubleshooting)).

## I found a bug / have an idea

[Open an issue](https://github.com/ErfanNamira/ytget-gui/issues) — include the log (Help → Open Logs Folder), your OS and the YTGet version. Pull requests are welcome too (see [Development](./Development)).
