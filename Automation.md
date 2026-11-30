# Automation

YTGet can run itself: watch your clipboard, start and stop on a schedule, live in the tray and launch at sign-in.

## Clipboard Watcher

**Tools → Clipboard Watcher** (`Ctrl+Shift+V`) queues supported links automatically as you copy them — browse a channel page, copy every video link, watch the queue fill.

Configuration in **Preferences → Watcher**:

- **Poll interval** — how often the clipboard is checked (default 2 s).
- **Enabled sites** — YouTube, YouTube Music, Spotify and other known sites, individually toggleable.
- **Per-site format presets** — e.g. always queue YouTube Music links as Opus; empty means "use whatever the main window's format box is set to".
- **Unlisted / unknown links** — allow, block, or only allow the enabled sites.
- **Skip playlists** — queue playlist links as a single item or refuse them.
- **Ignore duplicates** — don't re-queue a link already in the queue.
- **Notifications** — a toast when a link is auto-queued.
- **Auto-start the queue** when the first item lands.

## Queue Clipboard Now

**Tools → Queue Clipboard Now** — the one-shot version: queue whatever supported link is in the clipboard right now, watcher off.

## Scheduler

**Preferences → Scheduler** runs the queue unattended:

- **Days** — which days of the week (empty = daily).
- **Start / stop times** — e.g. start at 22:00, stop at 06:00, so downloads happen while the connection is idle.
- **Scheduled power action** — shut down, sleep or restart the machine at a set time.

Combined with the post-queue action ([Queue Management](./Queue-Management#when-the-queue-finishes)) you can build "download overnight, sleep when done" setups. Power actions are cancelled if anything failed — YTGet won't power off a machine with a half-finished queue unless you force it.

## System Tray

**Preferences → Tray**:

- keep YTGet in the system tray,
- minimize to tray instead of the taskbar,
- close to tray instead of quitting,
- tray notifications for finished items.

The tray menu shows the queue's overall progress and can start/stop the queue without opening the window.

## Run at sign-in

Available during the Windows install, or later in Preferences / the app's settings:

- launch YTGet at sign-in,
- start minimized (to tray),
- with an optional startup delay, so it doesn't compete with everything else loading.

## The overnight recipe

A complete unattended setup looks like this:

1. Queue your links (manually, from a link file via **File → Import Links**, or with the clipboard watcher).
2. Enable **Request pacing** in Advanced (see [Network & Privacy](./Network-and-Privacy#rate-limiting)) for long runs.
3. Set **When the Queue Finishes** to **Sleep** or **Shut Down**.
4. Optionally schedule a start time so it all begins after you're asleep.

In the morning: everything is in your download folder, and the [Lyrics tool](./Lyrics-Tool) can top the music off with `.lrc` files.
