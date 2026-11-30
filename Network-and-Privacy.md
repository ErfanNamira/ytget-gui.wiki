# Network & Privacy

How YTGet talks to the network — and what it does and doesn't do with your data.

## Proxy

**Preferences → Network → Proxy URL** routes downloads (and spotdl, when "use main proxy" is on) through a proxy: `http://host:port`, `socks5://host:port`, with or without credentials.

## SSL

Two options, in order of preference:

1. **Custom CA certificate** — validation stays on, it just *also* trusts this one certificate. For a local MITM/domain-fronting proxy.
2. **Ignore SSL errors** — the blunt hammer, for broken corporate filters. Avoid it unless nothing else works.

## Cookies

Cookies are only needed for private, age-restricted or members-only content:

- **Import from a browser** (Chrome, Firefox, Edge, …) in **Preferences → Cookies** — the browser must be closed on some platforms.
- Or use a `cookies.txt` export (**Settings → Set Cookies File…**).
- **Auto-refresh** keeps imported browser cookies current.
- The cookies file lives in YTGet's data folder and is passed to yt-dlp / spotdl automatically.

## Rate limiting

YouTube rate-limits aggressive clients with **HTTP 429**. YTGet's defenses, in layers:

1. **One download at a time** — the queue is serial by design.
2. **Request pacing** (**Preferences → Advanced**) — the recommended anti-429 sleep spacing (`--sleep-subtitles 5 --sleep-requests 0.75 --sleep-interval 10 --max-sleep-interval 20`) as a one-click **Sleep** preset, or four custom spin boxes. Off by default, because pacing slows large queues down.
3. **Subtitle resilience** — a 429 on a subtitle download disables subtitles for that item's retries instead of failing the whole download.
4. **Retries** — network-level retry counts, in **Preferences → Network**.

If you regularly hit 429, enable the Sleep preset and leave it on.

## Privacy

- **YTGet makes no telemetry calls.** No analytics, no crash reporting to a server, no "phone home".
- **Logs stay local** — `ytget.log` and crash logs in the app's `logs/` folder (Help → Open Logs Folder). Download commands are logged without credentials.
- **Credentials are never logged.** Worker logs deliberately omit command-line arguments that could contain cookies or proxy passwords.
- **Your settings are yours** — one local `config.json`, human-readable, validated on load.
- Update checks contact GitHub for the latest release tag only, and only when you open the update manager.

## Data retention

The archive (`archive.txt`, if enabled) and queue (`queue.json`) contain the URLs you downloaded — delete them to wipe the history. The thumbnail cache lives in the app data folder's `cache/thumbs` and can be deleted freely.
