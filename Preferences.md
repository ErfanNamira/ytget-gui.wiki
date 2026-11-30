# Preferences

**Settings → Preferences…** (`Ctrl+P`) — every page explained. Changes apply on **OK**; most take effect immediately, a few (binary locations) after a restart.

The dialog has a section list on the left. `Ctrl+Tab` / `Ctrl+Shift+Tab` cycle pages, `Ctrl+R` reverts to the last saved values, `Ctrl+Return` accepts. Since 2.8.6 the dialog wears the refreshed dark-glass look — every field has a visible focus ring and every button a pressed state.

## Network

- **Proxy URL** — route downloads through a proxy (`http://host:port`).
- **Ignore SSL errors** — for broken corporate filters; off by default.
- **Custom CA certificate** — trust one specific self-signed CA instead of disabling validation entirely (takes precedence over "Ignore SSL errors").
- **Rate limiting / retries** — limit download speed, and configure the automatic retry behavior.
- See [Network & Privacy](./Network-and-Privacy) for the full picture.

## Cookies

Needed for private / age-restricted content:

- import cookies **from a browser** (Chrome, Firefox, Edge, …),
- or point YTGet at a `cookies.txt` file (**Settings → Set Cookies File…**),
- optional **auto-refresh** of imported browser cookies.

## SponsorBlock

Skip sponsors, intros, outros, self-promotions, interaction reminders, non-music segments, previews and filler — each category individually toggleable.

## Subtitles

Fetch subtitle tracks when available, choose languages, include auto-generated captions, convert to SRT.

## Playlist

Playlist item selection, reverse order, and date filters (only videos uploaded after a set date).

## Output

- Download filename templates — the default plus per-source (YouTube / YouTube Music / other) and per-type (video / audio) overrides.
- Video container (MKV / MP4 / WebM) and codec preference (AV1 / VP9 / AVC / Auto).
- Organize by uploader, archive tracking.

## Processing

Post-processing for finished downloads:

- embed metadata, YouTube Music metadata variant,
- audio normalization,
- **crop audio covers to 1:1** (runs automatically over each finished item),
- custom ffmpeg arguments.

## Thumbnails

Write thumbnail files, convert their format, embed them into audio/video.

## Watcher

The clipboard watcher — see [Automation](./Automation#clipboard-watcher).

## Tray

System tray: enable, minimize to tray, close to tray, notifications. See [Automation](./Automation#system-tray).

## Scheduler

Timed queue start/stop and a scheduled power action — see [Automation](./Automation#scheduler).

## Advanced

- **Request pacing** — the recommended anti-429 sleep spacing as a one-click preset, or fully custom values. Off by default (it slows large queues). See [Network & Privacy](./Network-and-Privacy#rate-limiting).
- **yt-dlp player client** — normally leave on **Auto**; only pin a client if you know why.
- **Extra yt-dlp arguments** — parsed with shlex and appended after every built-in flag, so anything typed here overrides the defaults.
- Console log volume and the log line cap.

## Spotify

The spotdl pipeline — see [Spotify & SpotDL](./Spotify-and-SpotDL).

## Where settings live

Everything is stored in `config.json` in YTGet's data folder (see [Installation](./Installation#-where-ytget-keeps-its-files)). The file is written atomically, is human-editable, and every value is re-validated on load — a typo can never reach a downloader. The [Lyrics tool](./Lyrics-Tool) keeps its options under the `LYRICS` key in the same file.
