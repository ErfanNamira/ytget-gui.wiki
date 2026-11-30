# Installation

YTGet ships as a standalone app on every platform — no Python, no setup headaches. All builds bundle yt-dlp, ffmpeg and the other dependencies.

Download the latest version from the [releases page](https://github.com/ErfanNamira/ytget-gui/releases/latest).

## 🪟 Windows

**Installer (recommended)** — download `YTGet-<version>-windows-setup.exe` and run it.

- Installs for the current user only — no admin prompt.
- Optional desktop shortcut and "start at sign-in" during setup.

**Portable** — download [`YTGet-windows.zip`](https://github.com/ErfanNamira/ytget-gui/releases/latest/download/YTGet-windows.zip) (`.7z` also available), extract anywhere, run `YTGet.exe`.

> Some antivirus engines occasionally flag the packaged `.exe` as a false positive. See [Troubleshooting](./Troubleshooting#antivirus-false-positives).

## 🐧 Linux

Install the Qt runtime libraries first:

```bash
sudo apt-get update && sudo apt-get install -y ffmpeg python3-mutagen \
  libxcb-cursor0 libxcb-xinerama0 libxcb-xinput0 libxcb-xfixes0 libxcb-shape0 \
  libxcb-render-util0 libxcb-icccm4 libxcb-image0 libxcb-keysyms1 libxcb-randr0 \
  libxcb-render0 libxcb-shm0 libxcb-sync1 libxcb-util1 libxcb-xkb1
```

Then download [`YTGet-linux.tar.gz`](https://github.com/ErfanNamira/ytget-gui/releases/latest/download/YTGet-linux.tar.gz) and:

```bash
tar -xzf YTGet-linux.tar.gz && chmod +x YTGet && ./YTGet
```

## 🍎 macOS

Download the build for your Mac:

- [Apple Silicon (arm64)](https://github.com/ErfanNamira/ytget-gui/releases/latest/download/YTGet-macOS-arm64.tar.gz)
- [Intel (x86_64)](https://github.com/ErfanNamira/ytget-gui/releases/latest/download/YTGet-macOS-x86_64.tar.gz)

<details>
<summary>First-launch setup (quarantine)</summary>

```bash
cd Downloads
tar -xzf YTGet-macOS-*.tar.gz
xattr -d com.apple.quarantine YTGet.app   # bypass Gatekeeper for the unsigned build
```

Then double-click `YTGet.app`, or run it from the terminal:

```bash
./YTGet.app/Contents/MacOS/YTGet
```

</details>

## 🐍 PyPI (from source)

If you already have Python 3.13+:

```bash
pip install ytget-gui
ytget-gui
```

This pulls yt-dlp, PySide6, syncedlyrics and the rest of the dependency list automatically. ffmpeg must be on your PATH.

## 🔄 Updating

- **Standalone builds:** open **Help → Check for Updates** inside YTGet — the update manager can update the app itself, yt-dlp and Deno independently.
- **PyPI:** `pip install -U ytget-gui`.

Your settings (`config.json`), queue (`queue.json`) and archive carry over between versions unchanged.

## 🗂 Where YTGet keeps its files

| Path | Contents |
|---|---|
| Windows | `%APPDATA%\YTGet` |
| macOS | `~/Library/Application Support/YTGet` |
| Linux | `~/.local/share/YTGet` |

Inside you'll find `config.json`, `queue.json`, `cookies.txt`, `archive.txt`, the `bin/` folder for managed tools (yt-dlp, ffmpeg, Deno) and the `logs/` folder.
