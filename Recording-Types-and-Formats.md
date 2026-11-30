# Recording Types & Formats

Every queue item has a **recording type** — the format preset it will download as. This page explains the presets and the per-item options that refine them.

## Video presets

Picked from the format selector before adding a link (or changed later — see [Queue Management](./Queue-Management#changing-an-items-type)).

- Resolutions from **480p up to 8K (4320p)**.
- The best video stream at or below your chosen height is merged with the best audio stream (yt-dlp's `bestvideo+bestaudio` chain).
- Container: **MKV** by default (most compatible with mixed codecs); MP4 and WebM selectable in **Preferences → Output**.

### Codec preference

In **Preferences → Processing** you can prefer **AV1**, **VP9** or **AVC (H.264)** within the resolution you picked:

- AV1 / VP9 give smaller files at the same quality;
- AVC is the most universally playable.

Queue-card size estimates follow your codec choice, so the number you see is the number you get.

## Audio presets

- **MP3, FLAC and Opus** extractions, with:
  - embedded cover art (center-cropped to a 1:1 square automatically — see [Tools](./Tools#crop-audio-covers)),
  - tags and metadata (optionally the accurate YouTube Music variant),
  - optional loudness normalization for uniform volume.

Spotify links are handled by the separate spotdl pipeline — see [Spotify & SpotDL](./Spotify-and-SpotDL).

## Per-item options (ADVANCED)

Press the **ADVANCED** button before adding a link to arm options that apply to the next items only:

| Option | What it does |
|---|---|
| **Clip start / end** | Download only a portion, by timestamp (e.g. `1:20` to `2:45`) |
| **Playlist items** | yt-dlp `--playlist-items` selection, e.g. `1-5,8,11-13` |
| **Reverse playlist** | Download a playlist from newest to oldest |

The button shows **ADVANCED •** while options are armed, with a tooltip describing exactly what's armed.

## Chapters

For videos that carry chapter markers (**Preferences → Processing**):

- **Embed chapters** in the output file (default), or
- **Split into one file per chapter**, or
- **Ignore chapters** entirely.

## SponsorBlock

**Preferences → SponsorBlock** can skip sponsors, intros, outros, self-promotions, interaction reminders, non-music segments, previews and filler in YouTube videos — each category individually toggleable.

## Subtitles

**Preferences → Subtitles**:

- fetch subtitle tracks when available, in the languages you list;
- include auto-generated captions;
- optionally convert to plain SRT.

A rate-limited subtitle download (HTTP 429) disables subtitles for that item's retries instead of failing the whole download.

## Filename rules

**Preferences → Output** controls naming:

- a default template plus per-source (YouTube / YouTube Music / other) and per-type (video / audio) overrides;
- "organize by uploader" to auto-sort into channel folders;
- archive tracking (`archive.txt`) so re-adding a downloaded item skips it.
