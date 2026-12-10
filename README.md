# MarkShots

**Decide what happens to every screenshot, the moment you take it.**

MarkShots watches your screenshot folders and asks, for each new screenshot,
whether to **keep it forever** or **delete it after a chosen time**. Expired
screenshots go to the Recycle Bin, so you can always restore them.

![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20%2B%20Android-2563EB)
![Version](https://img.shields.io/badge/version-1.3.0-2563EB)

## Screenshots

<p align="center">
  <img src="docs/screenshots/main-window.png" alt="MarkShots main window" width="55%" />
  <img src="docs/screenshots/prompt.png" alt="MarkShots screenshot prompt" width="41%" />
</p>
<p align="center">
  <img src="docs/screenshots/settings.png" alt="MarkShots settings" width="82%" />
</p>

## Download

**[⬇ Download MarkShots 1.3.0 for Windows & Android](../../releases/latest)**

Requires Windows 10/11 (64-bit) for desktop (no administrator rights needed), and Android 8.0+ (API 26+) for the companion app.

| File | Purpose |
|---|---|
| `MarkShotsSetup.exe` | **Recommended.** One double-click installs MarkShots for the current user. |
| `MarkShots-1.3.0-Windows.zip` | Portable package with install/uninstall scripts. |
| `MarkShots.exe` | Run directly, no install. |
| `SHA256SUMS.txt` | Checksums to verify your download. |

## What's new in 1.3.0

- **MarkShots Mobile for Android**: native Kotlin + Jetpack Compose companion app (`android/`) to manage phone screenshots, send screenshots to your PC, and share your clipboard in real time.
- **Encrypted PC <-> Phone shared clipboard**: bidirectional text and image clipboard sync encrypted with AES-256-GCM over Wi-Fi/LAN (HTTP + live SSE + UDP auto-discovery) with automatic Classic Bluetooth RFCOMM fallback.
- **Clipboard tab & Link Phone UI**: new **Clipboard** tab in the Windows app with history, pinning, image previews, and a **Link phone** dialog featuring QR code & 6-digit PIN pairing.
- **Echo-loop protection**: SHA-256 deduplication ensures clips pushed between PC and Android never bounce back.

See [CHANGELOG.md](CHANGELOG.md) for the full history.

## Features

- Watches your screenshot folders automatically
- Prompts you on every new screenshot: keep forever or set an expiry
- Optional clipboard capture for Win+Shift+S even without Snipping Tool autosave
- Quick 30 min / 4 hours / 3 days timers, plus any custom duration
- Expired screenshots go to the Recycle Bin, never permanently deleted
- Runs quietly in the system tray, with timed pause
- Remembers your choice and supports a default action
- Uninstalling never deletes your screenshots

## Installation

1. Download **MarkShotsSetup.exe** from the [Releases page](../../releases/latest)
   and run it.

   *Prefer a portable install? Download `MarkShots-1.3.0-Windows.zip`, extract
   it, and run **Install MarkShots.cmd**.*

2. The installer:
   - Installs to `%LOCALAPPDATA%\Programs\MarkShots`
   - Adds Start Menu and Desktop shortcuts
   - Registers MarkShots in Apps & features
   - Starts the app in the system tray

3. Open MarkShots from the Start menu or the tray icon. Windows 11 may put the
   tray icon under the hidden-icons chevron (`^`) first.
4. Check your folders in **Settings** and click **Save settings**.
5. Take a screenshot and choose **Keep forever** or an expiry period.

You can also run `MarkShots.exe` directly without installing.

### Using Win+Shift+S

Enable **Auto save original screenshots** in the Snipping Tool, or tick
**Capture screenshots copied to the clipboard** in MarkShots Settings. Without
one of those, Windows only copies the image to the clipboard and never saves a
file for MarkShots to detect.

Clipboard capture is off by default. When it is on, MarkShots saves the copied
image to `%APPDATA%\MarkShots\clipboard` and prompts for it like any other
screenshot. It waits a moment first so it can skip the duplicate when Windows
did save a file.

## What it watches

- **Folders**: `Pictures\Screenshots`, `OneDrive\Pictures\Screenshots`, and
  `Desktop` by default, plus anything you add.
- **Names**: by default a new image counts as a screenshot if its filename
  contains `screenshot`, `snip`, `screen shot`, `screen_capture`, or
  `screencap` (case-insensitive). Turn on **Watch every new image** to prompt
  for every new image in the watched folders.
- **Only new files**: files that already exist when the app starts are ignored,
  so it never floods you with old screenshots.
- **Complete files only**: the app waits until the file stops growing before
  prompting.
- **While it is running**: it is a desktop process, not a Windows service. Use
  the autostart option so screenshots taken after sign-in are covered.

## Everyday use

- **Prompt**: choose a quick timer (30 min, 4 hours, 3 days), keep it forever,
  delete it now, or set a custom duration. **Edit | Crop** opens the image in
  Paint. If you ignore the prompt, the default action is applied after 45
  seconds (7 days by default — both configurable in Settings). Keys pressed in
  the first 0.7 seconds are ignored so typing in another app cannot trigger a
  decision.
- **Full-screen apps**: when another program covers the whole screen (game,
  video, presentation), the prompt moves to a small bottom-right card and does
  not take keyboard focus.
- **Main window**: shows every tracked screenshot, its capture time, size,
  status, and expiry. Select a row to keep, re-time, open, reveal, or delete it.
  The list refreshes automatically; countdowns update live.
- **Tray icon**: double-click to open, right-click for
  **Open MarkShots / Pause watching / Pause for 1 hour / Pause until tomorrow /
  Keep last screenshot / Open screenshots folder / Settings / Quit**.
- **Closing the window** keeps the app running in the tray (unless you turn
  that off in Settings).
- **Pause watching** stops prompting for new files but still expires the ones
  already scheduled.
- **Undecided screenshots** (for example after a crash) are shown in orange and
  ask again the next time the app starts.

## Expiry and safety

- Expired files are **moved to the Recycle Bin** using the Windows shell, so
  `Restore` still works until you empty it.
- Expiry is checked every ~20 seconds and once at startup, which means timers
  that expired while the app was closed are handled at the next launch.
- If Windows refuses to delete a file (locked by another program, permissions,
  …), the file is left alone and the row is marked **Delete failed**.
- Only screenshots tracked by this app are ever deleted.
- Everything is local. The app makes no network requests.

## Settings

| Setting | Meaning |
| --- | --- |
| Watched folders | Where to look for new screenshots. Subfolders are not scanned. |
| Watch every new image | Prompt for all new images, not only screenshot-like names. |
| Capture screenshots copied to the clipboard | Saves images copied with Win+Shift+S when Windows does not save a file (off by default). |
| Apply after … seconds | How long the prompt waits before using the default. |
| Then | Default decision: keep forever, a retention period, or “Decide later”. |
| Play a sound | Play the standard notification sound when a prompt appears. |
| Keep running in the tray | Closing the main window hides it instead of exiting. |
| Start automatically | Adds/removes the app from the current user's Windows startup. |

Settings and the screenshot database live in:

```
%APPDATA%\MarkShots\
├─ config.json   # folders, defaults, preferences
├─ shots.db      # SQLite database of tracked screenshots
└─ app.log       # rotating log file (helpful for troubleshooting)
```

If you used an earlier build called *Screenshot Keeper*, its
`%APPDATA%\ScreenshotKeeper` folder is moved to `%APPDATA%\MarkShots`
automatically the first time MarkShots starts. The old autostart registry entry
is replaced as well.

Deletion history is kept for 90 days, then purged from the database.

## Uninstall

Run **Uninstall MarkShots.cmd** (portable package), or go to
**Settings → Apps → Installed apps → MarkShots**.

Your settings and history stay in `%APPDATA%\MarkShots`. Your screenshots are
never deleted by uninstalling.

## Windows SmartScreen warning

MarkShots is not code-signed, so Windows SmartScreen may show a warning the
first time you run it. Choose **More info → Run anyway** only if you downloaded
it from this official repository.

## Verify your download

Compare your file's hash with `SHA256SUMS.txt` from the release. In PowerShell:

```powershell
Get-FileHash .\MarkShotsSetup.exe -Algorithm SHA256
```

## Requirements

- Windows 10 or Windows 11
- Python 3.10+ from [python.org](https://www.python.org/downloads/) only if you
  run the source. The downloadable installer needs **no Python**.
- **No required third-party packages.** Everything uses the Python standard
  library (`tkinter`, `sqlite3`, `ctypes`, `winsound`). Pillow is optional and
  only improves thumbnail loading if it is already installed.

## Run from source

1. Double-click **`windows\run.cmd`** (or run `pythonw windows\run.pyw`).
2. The MarkShots icon appears in the system tray and the main window opens.
   Windows 11 may place it under the hidden-icons chevron (`^`) first.
3. In **Settings**, check the watched folders, then click **Save settings**.
4. Take a screenshot. The prompt appears in the middle of the screen.

To make it start with Windows, tick **Start automatically when I sign in to
Windows** in Settings.

## Testing

Run the built-in checks (config, database, watcher, pattern matching, Recycle
Bin):

```bat
cd windows
python run.pyw --selftest
```

Run the UI end-to-end smoke test (creates a fake screenshot, clicks
*Keep forever*, checks the timer and the expiry sweep):

```bat
python tools\ui_smoke.py
```

Run the clipboard capture test (puts a bitmap on the clipboard, waits for
MarkShots to save and track it):

```bat
python tools\clipboard_smoke.py
```

`tools\ui_shot.py` and `tools\make_icon.py` are development helpers that
capture the app windows and regenerate the icon from
`windows\assets\app-logo.png`. The icon generator needs Pillow
(`python -m pip install pillow`); the app itself does not.

## Project layout

```
screenshot-keeper/
├─ README.md
├─ CHANGELOG.md
├─ android/                # MarkShots Mobile native Android companion app (Kotlin + Compose)
├─ docs/screenshots/       # README screenshots
├─ packaging/
│  ├─ build_release.ps1   # builds exe + installer + zip into release/
│  ├─ README.md
│  └─ windows/            # installer/uninstaller scripts used in the package
├─ release/               # built MarkShots.exe, setup, zip, checksums
├─ tools/
│  ├─ make_icon.py        # generates windows/assets/app.ico
│  ├─ ui_smoke.py         # end-to-end UI test
│  ├─ clipboard_smoke.py  # clipboard capture test
│  └─ ui_shot.py          # dev screenshots of the UI
└─ windows/
   ├─ run.cmd             # launch in the background (pythonw)
   ├─ run_debug.cmd       # launch with a console + debug logs
   ├─ run.pyw             # entry point
   ├─ requirements.txt    # cryptography, qrcode, pillow
   ├─ version_info.txt    # EXE properties (name, version, description)
   ├─ assets/             # app.ico, app-logo.png, MaterialSymbolsRounded.ttf
   └─ markshots/
      ├─ app.py           # controller, prompt queue, expiry sweeper
      ├─ clips.py         # clipboard text + image capture/sync helpers
      ├─ config.py        # JSON settings (+ sync config & migration)
      ├─ store.py         # SQLite model (screenshots + clipboard history)
      ├─ sync.py          # AES-256-GCM LAN HTTP/SSE + UDP + Bluetooth RFCOMM server
      ├─ watcher.py       # folder polling / new-file detection
      ├─ winutil.py       # Recycle Bin, autostart, single instance, clipboard
      ├─ tray.py          # Win32 tray icon via ctypes
      ├─ theme.py         # dark theme, rounded widgets, Material Symbols, logo
      ├─ ui.py            # prompt, manager, clipboard tab & Link Phone dialog
      └─ selftest.py      # headless checks
```

## Optional: build a single .exe

The app runs directly from Python (`pip install -r windows\requirements.txt`), or you can build a standalone executable:

```bat
cd windows
python -m pip install -r requirements.txt pyinstaller
python -m PyInstaller --noconsole --onefile --name MarkShots ^
  --icon assets\app.ico --add-data "assets;assets" ^
  --hidden-import cryptography.hazmat.primitives.ciphers.aead ^
  --collect-submodules cryptography --collect-submodules qrcode run.pyw
```

The result is `windows\dist\MarkShots.exe`. Keep the `assets` folder bundled as
shown. (Autostart automatically uses the .exe path when the app is frozen.)

## Troubleshooting

| Problem | What to try |
| --- | --- |
| No prompt after a screenshot | Check that the app is not **Paused**; confirm the screenshot is actually saved to a watched folder (Snipping Tool autosave); check its filename matches, or turn on “Watch every new image”. |
| “Watching 0 folders” | Add a folder in Settings and save. |
| Tray icon disappeared | Explorer may have restarted; it normally comes back automatically. Launch the app again — it focuses the running copy instead of starting a second one. |
| App won't start | Open `%APPDATA%\MarkShots\app.log`, or run `windows\run_debug.cmd` to see the error. |
| “Delete failed” | The file is locked or in a protected folder; close the program using it. The screenshot is not deleted. |
| Prompt steals focus | It is designed to appear immediately after capture; keys are ignored for 0.7 seconds so a stray key cannot decide. In a full-screen app it appears as a corner card instead. |

## Notes

- Desktop targets **Windows 10/11 (64-bit)**; the companion app under `android/`
  targets **Android 8.0+ (API 26–35)**.
- Windows path length limits and network drives are inherited from the OS; the
  Recycle Bin must be available for expiration to work.

## License

Copyright © 2026 MUHAMMAD ZAIM. All rights reserved.
This is proprietary software. The source code is not publicly available.
