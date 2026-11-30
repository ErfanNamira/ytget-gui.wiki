# Queue Management

The queue is the heart of YTGet: a live list of everything you've added, downloading one item at a time, saved continuously so it survives restarts.

## Queue cards

Each row shows:

- thumbnail and title (elided if long — the full text is in the tooltip),
- URL and recording type,
- live progress: percentage, speed, ETA and a codec-aware size estimate,
- status: Pending, Downloading, Completed, Failed, Cancelled.

Select rows to enable the bulk bar; right-click a row for its context menu.

## Bulk actions

With one or more rows selected:

- **TYPE** — change the recording type of the selected items (see below);
- **retry** failed items, remove items, clear completed items;
- copy or export the selected URLs.

## Changing an item's type

Select rows and use the bulk bar's **TYPE** button (or right-click → **Change recording type…**) to switch them to any preset. This is a true in-place change:

- items keep their position, details, thumbnail and per-item options;
- the item currently downloading is skipped;
- duplicates are refused;
- completed items are reset to **Pending** so the new type actually downloads;
- size estimates refresh.

## Drag to reorder

Drag rows to reorder the queue. The next item to download is always the topmost pending one. Pausing leaves the current item running; stopping cancels it.

## Retries

When an item fails, YTGet distinguishes between:

- **transient failures** (dropped connection, expired signed URL, momentary missing format) — retried in-process automatically;
- **rate limits and hard errors** — the item is moved to the back of the queue for another attempt (queue-level retries), so one bad item doesn't block the rest.

Some failures carry an automatic repair instead of a blind retry — a "Requested format is not available" failure drops the pinned player client for the next attempt, and a 429 on subtitles disables subtitles for that item's retries. See [Troubleshooting](./Troubleshooting) for the manual fixes.

## When the queue finishes

**Settings → When the Queue Finishes…** (also in the bottom bar) chooses what happens after the last item:

- **Keep Running** (default),
- **Shut Down / Sleep / Restart** the machine,
- **Close YTGet**.

Power actions are cancelled if any item failed or was cancelled — an overnight archive shouldn't shut down a machine with half the queue missing. The choice is remembered between runs for unattended schedules.

## Save / load the queue

- **File → Save Queue As…** (`Ctrl+S`) — the whole queue, with types and options, to a file.
- **File → Load Queue…** (`Ctrl+O`) — restore it.
- **File → Import/Export Links** (`Ctrl+I` / `Ctrl+E`) — plain link lists in and out, for sharing or scripting.

The queue is also saved to `queue.json` continuously, so a crash loses nothing.

## Search and filter

Type in the console filter box to filter queue rows and console lines by text; the log-level selector (All / Info / Warning / Error) filters the console pane.
