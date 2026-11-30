# Spotify & SpotDL

Paste a Spotify link — track, album or playlist — and YTGet routes it through the [spotdl](https://github.com/spotDL/spotify-downloader) pipeline instead of yt-dlp: the track's metadata is matched against YouTube Music, downloaded from there, and tagged with the full Spotify metadata (art, album, ISRC, …).

## Requirements

- The `spotdl` binary sits next to the app or is installed (`pip install spotdl`). The startup console tells you if it's missing.
- ffmpeg and Deno — both of which YTGet already manages.

## What you get

- **Accurate metadata** — the Spotify entry (album, artists, year, track number, ISRC) is what gets written to the file, not YouTube's often-messy tags.
- **Synced lyrics** — spotdl can fetch `.lrc` sidecars too (see below).
- Whole **albums and playlists** queue up as individual tracks.

## The Spotify settings page

**Preferences → Spotify** configures the pipeline:

| Section | Options |
|---|---|
| **Output** | Format (mp3/flac/ogg/opus/m4a/wav), bitrate, download threads, filename template |
| **Providers** | Lyrics providers, tried in the order you check them; "Write .lrc sidecar files" toggle; audio sources (youtube-music + youtube by default, so one provider hiccup doesn't drop a track) |
| **Behaviour** | Overwrite mode (skip/metadata/force), playlist numbering, skip explicit, SponsorBlock, placeholders for unavailable tracks |
| **Passthrough** | Extra yt-dlp and ffmpeg arguments |
| **Proxy** | Use the main proxy setting or a dedicated one |

Filename templates support the usual tokens — `{artists}`, `{title}`, `{album}`, `{year}`, `{track-number}`, `{isrc}` and more (hover the field for the full list).

## Lyrics for Spotify downloads

Two options, both off-the-shelf in 2.8.6:

- **SpotDL's own lyrics fetch** — enable it plus "Write .lrc sidecar files" in Preferences → Spotify → Providers; lyrics are fetched per track during the download.
- **The [Lyrics tool](./Lyrics-Tool)** — run it over the finished folder afterwards; it skips tracks that already have an `.lrc`, so the two approaches combine without re-downloading anything.

## Troubleshooting spotdl

- **"spotdl not found"** at startup — install it (`pip install spotdl`) or place the binary next to YTGet / in its `bin` folder.
- **Some tracks fail with "Could not match"** — spotdl couldn't find a close-enough YouTube Music match; the track is reported in the log and the rest of the album continues. Re-queue it later; matches improve as YouTube Music's catalog shifts.
- **Everything fails with bot-check / 429 errors** — slow down: lower Threads in Preferences → Spotify, and make sure request pacing (see [Network & Privacy](./Network-and-Privacy#rate-limiting)) isn't disabled.
- Cookies from the main settings apply to spotdl as well when a cookies file is configured.
