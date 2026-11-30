# Lyrics Tool

> New in **YTGet 2.8.6** — the standalone `get_lyrics` script is now a built-in tool.

**Tools → Fetch Synchronized Lyrics…** opens a dedicated dialog that scans a music folder, reads the artist/title tags off every audio file and fetches **time-synced `.lrc` lyrics** for it, writing a matching sidecar file next to each track.

<p align="center"><em>Artist - Title.opus</em> → <em>Artist - Title.lrc</em></p>

It's the perfect last step after a music queue finishes: point it at your download folder and every track that has synced lyrics available gets them.

## Quick start

1. **Tools → Fetch Synchronized Lyrics…**
2. Pick a folder — it defaults to your download folder.
3. Press **Start**.
4. Watch the run pane — progress bar, percent and the live **Found / Not found / Skipped / Errors** counters; press **Stop** any time.

Tracks that already have an `.lrc` are skipped, so re-running the tool only fetches what's new.

## Reading the run pane

The right side of the dialog is a live dashboard:

- **Progress bar + percent chip** — how far through the library the pass is (busy animation while the folder is still being scanned).
- **Four color-coded counters** — Found (green), Not found (amber), Skipped (blue) and Errors (red), updated straight from the engine after every track.
- **Live log** — a dark terminal with every lookup; **Copy** puts the whole log on the clipboard, **Clear** wipes the view.
- **syncedlyrics chip** (top right) — green when the lyrics engine is importable, red with install advice when it isn't.

The options on the left scroll, so the dialog works at any window size.

## What it does carefully (and why)

- **Synced-only, verified twice.** The provider is asked for synced lyrics, and a result that doesn't really contain `[mm:ss.xx]` line timestamps is refused inside the search *and again on the write path* — a plain-text answer can never be saved as a bogus `.lrc`. `[ar:…]`/`[ti:…]` header tags are never mistaken for timing.
- **Query cleaning with a raw retry.** `(feat. …)`, `(Remastered 2011)`, `[Explicit]`, `(Live …)` and similar noise is stripped from the search query; if the cleaned query misses, the raw tags are tried.
- **Resilient network behavior.** Network errors retry with exponential backoff + jitter. An optional **Min interval** spaces out provider requests so you stay under rate limits — raise it if a provider starts throttling you.
- **Your files are never modified.** Audio files are opened read-only; only new `.lrc` sidecars are written, via a temp file + atomic rename (an interrupted write can never leave a corrupt file).
- **Clean Stop.** Stop finishes the in-flight lookups, cancels the unstarted ones, and still writes reports for everything completed.

## The options

| Option | Default | Meaning |
|---|---|---|
| **Folder** | download folder | Scanned recursively for audio files |
| **Extensions** | `opus mp3 flac m4a ogg wma wav aac` | Which files count as audio (any format mutagen can tag-read) |
| **Overwrite existing .lrc** | off | Re-fetch tracks that already have lyrics |
| **Accept plain lyrics** | off | Fall back to unsynced text when no synced version exists |
| **Prefer word-level lyrics** | off | Prefer karaoke-style word-by-word timing when offered |
| **Clean queries** | on | Strip feat./remaster/explicit noise before searching |
| **Workers** | 3 | Simultaneous searches (1–16) |
| **Retries / Retry delay** | 2 / 2 s | Per query, on network errors; exponential backoff |
| **Min interval** | 0 s | Minimum spacing between provider requests |
| **Providers** | all | Restrict to specific syncedlyrics providers, e.g. `Lrclib NetEase` |
| **Translation** | none | ISO 639-1 code (e.g. `de`, `fa`) to request a translated version alongside |
| **Dry run** | off | Search but write nothing |
| **Write report files** | on | See below |

Every option persists in `config.json` (under the `LYRICS` key) and reappears exactly as you left it.

## Reports

After a real run (not dry-run), the scanned folder gets up to three files:

| File | Contents |
|---|---|
| `lyrics_report.json` | Every processed file with its status (`found`, `not_found`, `skipped`, `metadata_error`, `error`), the query used, and any error detail |
| `lyrics_not_found.txt` | Tracks with no lyrics found — the query and the file path |
| `lyrics_failed.txt` | Tracks that hit a tag or network/write error, with the reason |

Tracks listed as `metadata_error` are missing artist or title tags — fix their tags and run the tool again; only the gaps are fetched.

## A note on providers

Lyrics come from the providers of the [`syncedlyrics`](https://pypi.org/project/syncedlyrics/) package (Lrclib, NetEase, Musixmatch, Genius and others, depending on the installed version). If the startup console reports `syncedlyrics not found`:

- standalone builds bundle it — update the app;
- from source: `pip install syncedlyrics`.

## Playing .lrc files

The `.lrc` format is supported by most music players (foobar2000, MusicBee, Poweramp, Symfonium, …) and by karaoke tooling. Keep the `.lrc` next to the audio file with the same base name and the player picks it up automatically.
