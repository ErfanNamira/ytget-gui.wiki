# Troubleshooting

Start here before opening an issue — most problems have a one-click fix.

## Downloads fail with "Requested format is not available"

Even though the video clearly has formats. Since yt-dlp 2026.10.26+, this has three known causes:

1. **The bundled Deno is too old.** yt-dlp needs Deno ≥ 2.3.0 to solve YouTube's JS challenges; an older runtime silently falls back to JS-less clients that can expose no downloadable formats. YTGet only uses the bundled Deno when it's new enough and warns in the startup console otherwise — fix: **Help → Check for Updates → Deno → Update**.
2. **A pinned player client stopped working.** Some clients (android, ios) are now PO-token-gated. YTGet drops a pinned client automatically after such a failure and retries; if you pinned one manually in Preferences → Advanced, switch back to **Auto**.
3. **The EJS challenge-solver crash** (late-November 2026 players): `TypeError: a.addOnDisposeCallback is not a function`. This is an upstream bug fixed in **yt-dlp 2026.11.23** — update yt-dlp via **Help → Check for Updates → yt-dlp → Update**. No amount of retrying helps.

The queue log keeps the yt-dlp warning lines that explain *why* formats went missing — include them in any bug report.

## HTTP 429: Too Many Requests

YouTube is rate-limiting you. Fixes, in order of effectiveness:

1. Enable **Request pacing** (**Preferences → Advanced → Sleep preset**).
2. Slow down large queues; run them overnight.
3. Sign in with cookies for age-gated or bot-checked sessions (**Preferences → Cookies**).
4. A 429 on *subtitles* only disables subtitles for that item's retries — the video itself still downloads.

## "yt-dlp not found" / "ffmpeg not found" at startup

- Standalone builds bundle both in `_internal/`. If you moved the executable out of its folder, put it back or update the app.
- From source: `pip install yt-dlp` and install ffmpeg on PATH.
- You can point YTGet at specific binaries with `YTGET_YT_DLP_PATH` / `YTGET_FFMPEG_PATH` environment variables, or by placing them in the data folder's `bin/` directory.

## "spotdl not found"

Spotify links need the spotdl binary: install it with `pip install spotdl`, or place `spotdl(.exe)` next to the application / in its `bin` folder. It also needs ffmpeg and Deno — both managed by YTGet.

## "syncedlyrics not found"

The [Lyrics tool](./Lyrics-Tool) can't search without the `syncedlyrics` package. Standalone builds bundle it (update the app); from source run `pip install syncedlyrics`. The startup console and the tool dialog both warn when it's missing.

## Lyrics: many tracks report "Tag error"

The audio files are missing artist or title tags — the tool searches by tags, not filenames. Fix the tags in your music manager and re-run; tracks that already have an `.lrc` are skipped, so only the gaps are fetched. See `lyrics_failed.txt` in the scanned folder for the exact list.

## Downloads are slow / stall at the merge step

- Merging video+audio is ffmpeg's job — a stall there is disk or CPU, not network.
- Check **Preferences → Network** for a rate limit you forgot about.
- Very long videos with SponsorBlock + chapters do multiple passes; that's normal.

## Antivirus false positives

The Windows build packages Python + Qt + yt-dlp into one `.exe`, which some engines flag generically. The release page links a VirusTotal scan for every build. If your engine complains, add an exclusion for the YTGet folder — the file is the one from the release, verified by the scan.

## macOS: "YTGet is damaged and can't be opened"

That's Gatekeeper quarantine on the unsigned build:

```bash
xattr -d com.apple.quarantine /path/to/YTGet.app
```

## Linux: blank window / crash at launch

The Qt xcb libraries are missing — see the install command in [Installation](./Installation#-linux).

## Something else

1. **Help → Open Logs Folder** — `ytget.log` (and `crash.log` if one exists) contain the full story.
2. Search the [issues](https://github.com/ErfanNamira/ytget-gui/issues) — odds are someone hit it first.
3. Still stuck? [Open an issue](https://github.com/ErfanNamira/ytget-gui/issues/new) with the log excerpt, your OS, and the YTGet version (Help → About).
