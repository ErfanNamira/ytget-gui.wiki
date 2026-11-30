# Getting Started

Your first download takes about two minutes.

## 1. Pick a download folder

On first launch YTGet uses your system Downloads folder. Change it any time:

- **Settings → Set Download Folder…**, or
- click the path button in the bottom bar.

The folder is remembered in `config.json`.

## 2. Paste a link

Paste any supported URL into the input at the top and press **Enter** (or the add button). YTGet recognizes YouTube, YouTube Music and Spotify links automatically, plus ~76 known sites — and anything yt-dlp supports (1000+) can be pasted as an "other" link.

The item appears in the queue immediately; its title, thumbnail and estimated size fill in as the metadata loads.

## 3. Choose a format

The **format selector** on the toolbar picks the recording type for the next items you add:

- **Video presets** — from 480p up to 8K, delivered as MKV / MP4 / WebM with the best audio merged in.
- **Audio presets** — MP3, FLAC and Opus, with embedded cover art, tags and metadata.

Want the same video as 1080p *and* MP3? Add it twice — each queue row is an independent download with its own type.

## 4. Start

Press **Start**. The queue downloads one item at a time (that's what keeps YouTube rate limits happy) with live progress on every card:

- percentage, speed and ETA,
- a codec-aware size estimate,
- per-item logs in the console pane at the bottom.

Pause or stop any time — finished items keep their files, unfinished ones stay in the queue for the next run.

## 5. Post-processing happens automatically

Depending on your settings, finished audio downloads can be:

- tagged with accurate YouTube Music metadata,
- given a 1:1-square embedded cover (the cover-crop pass),
- **given time-synced lyrics** — run the [Lyrics tool](./Lyrics-Tool) over the folder when the queue is done,
- normalized to a uniform volume.

## The queue survives restarts

The queue is saved continuously (`queue.json`). Close YTGet mid-run, reopen it later — every pending item is still there with its type, options and details.

## Next steps

- [Recording Types & Formats](./Recording-Types-and-Formats) — presets, codecs, clips, chapters
- [Queue Management](./Queue-Management) — bulk actions, retries, changing an item's type
- [Automation](./Automation) — let YTGet watch your clipboard and run overnight
- [Lyrics Tool](./Lyrics-Tool) — `.lrc` lyrics for the whole library
