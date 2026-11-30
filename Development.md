# Development

YTGet is a Python + PySide6 desktop app wrapping yt-dlp. This page covers building it from source, running the tests and packaging.

## Project layout

```
ytget_gui/
├── main_window.py        # the main window: menu, queue list, console
├── queue/                # queue model + controller (workers, retries, saves)
├── workers/              # download workers: yt-dlp, spotdl, cover crop, lyrics, thumbs, titles
├── dialogs/              # preferences, advanced, update manager, lyrics tool, about
├── lyrics_core.py        # Qt-free lyrics fetch engine (2.8.6+)
├── lyrics_settings.py    # LyricsSettings, persisted under config.json "LYRICS"
├── spotdl_settings.py    # SpotDLSettings, persisted under "SPOTDL"
├── settings.py           # AppSettings: declarative, atomic persistence
├── formats.py            # resolution presets, format chains, size estimates
├── naming.py, filename_rules.py
├── watcher.py, scheduler.py, tray.py, autostart.py
└── styles.py, theme.py   # design tokens (Palette) + main-window QSS;
                          # dialogs/common.py holds the shared dialog QSS
tests/                    # unittest suites, one per release/feature area
packaging/windows/       # Inno Setup script
docs/                     # the GitHub Pages website
```

## Setup

Python **3.13+**:

```bash
git clone https://github.com/ErfanNamira/ytget-gui.git
cd ytget-gui
pip install -r requirements.txt
python -m ytget_gui
```

`requirements.txt` pins the runtime deps (yt-dlp, PySide6, requests, mutagen, syncedlyrics, Pillow, packaging, browser_cookie3, spotdl). ffmpeg must be available on PATH or in the app's `bin/` folder.

## Running the tests

The suite is plain `unittest` and covers everything that can run without YouTube access:

```bash
python -m unittest discover -s tests
```

Conventions worth keeping:

- One test module per feature area / release (`test_v286_release.py` for the lyrics tool, …).
- GUI logic is kept out of the engine modules so tests run headlessly — e.g. `lyrics_core.py` is Qt-free and `workers/lyrics_worker.py` is a thin signal-emitting shell.
- Network-touching suites are marked in their docstrings and skip cleanly when their tools are absent.

## Adding a setting

1. Add the field to the relevant dataclass (`AppSettings`, `SpotDLSettings`, `LyricsSettings`).
2. Serialisation is introspection-driven — nothing else to update for nested dataclasses; for top-level `AppSettings` fields add a validator to `_VALIDATORS` in `settings.py`.
3. `normalise()` must clamp anything a hand-edited config could break.

The UI is driven by the token set in `styles.py` (`Palette`) — every colour, glass overlay and gradient lives there, and `theme.py` / `dialogs/common.py` compile it into the stylesheets. Change colours in the tokens, not in the QSS strings.

## Packaging

### Windows (installer)

```bash
iscc /DAppVersion=2.8.6 packaging\windows\ytget.iss
```

Produces `YTGet-2.8.6-windows-setup.exe` (per-user install, no admin prompt).

### Version metadata

Keep these in sync (a test enforces it):

- `ytget_gui/_version.py` → `__version__`
- `pyproject.toml` → `project.version` (`X.Y.Z.0`)
- `Info.plist` → `CFBundleVersion` / `CFBundleShortVersionString`
- `version_info.txt` → `filevers` / `prodvers` and the version strings

## Release checklist

1. Version bump in the four places above.
2. `CHANGELOG.md` gets a new `### v X.Y.Z` section at the top; `RELEASE_NOTES.md` is rewritten for the release.
3. README.md / README.fa.md "What's New" section updated; website (`docs/`) version pill and feature cards updated.
4. If the UI changed, re-render the docs screenshots (`docs/assets/img/*.jpg`) so the website, READMEs and wiki show the current build.
5. Full test suite green.
6. Tag the release; CI builds and attaches the artifacts.

## Contributing

Pull requests are welcome. For anything non-trivial, open an issue first to discuss the approach. Bug reports should include the log (`Help → Open Logs Folder`), OS, and YTGet version.
