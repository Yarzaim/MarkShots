# MarkShots

**Decide what happens to every screenshot, the moment you take it.**

MarkShots watches your screenshot folders and asks, for each new screenshot,
whether to **keep it forever** or **delete it after a chosen time**. Expired
screenshots go to the Recycle Bin, so you can always restore them.

![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-2563EB)
![Version](https://img.shields.io/badge/version-1.1.0-2563EB)

## Screenshots

<p align="center">
  <img src="<img width="1034" height="703" alt="main-window" src="https://github.com/user-attachments/assets/0cf8b56f-20d2-43ab-8108-ef766db62f48" />
" width="55%" />
  <img src="<img width="768" height="710" alt="prompt" src="https://github.com/user-attachments/assets/3e9984cd-9227-4ca3-b0e7-7b5c8fbe8558" />
" width="41%" />
</p>

## Download

**[⬇ Download MarkShots 1.1.0 for Windows](../../releases/latest)**

Requires Windows 10/11 (64-bit). No administrator rights needed.

| File | Purpose |
|---|---|
| `MarkShotsSetup.exe` | **Recommended.** One double-click installs MarkShots for the current user. |
| `MarkShots-1.1.0-Windows.zip` | Portable package with install/uninstall scripts. |
| `MarkShots.exe` | Run directly, no install. |
| `SHA256SUMS.txt` | Checksums to verify your download. |

## What's new in 1.1.0

- **New MarkShots logo and app icon** applied throughout the app, shortcuts,
  window, taskbar, and system tray.
- **Fixed the taskbar icon.** MarkShots now has its own taskbar identity and
  shows the MarkShots icon instead of appearing under the Python/IDLE button.
- **Centered screenshot prompt.** The keep-or-delete prompt now opens in the
  exact middle of the screen instead of the bottom-right corner.
- Improved packaging, installer messages, and documentation.

See [CHANGELOG.md](CHANGELOG.md) for the full history.

## Features

- Watches your screenshot folders automatically
- Prompts you on every new screenshot: keep forever or set an expiry
- Expired screenshots go to the Recycle Bin, never permanently deleted
- Runs quietly in the system tray
- Remembers your choice and supports a default action
- Uninstalling never deletes your screenshots

## Installation

1. Download **MarkShotsSetup.exe** from the [Releases page](../../releases/latest)
   and run it.

   *Prefer a portable install? Download `MarkShots-1.1.0-Windows.zip`, extract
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

Enable **Auto save original screenshots** in the Snipping Tool. Otherwise
Windows only copies the image to the clipboard and never saves a file for
MarkShots to detect.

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

- **Prompt**: choose a retention period, keep it forever, or delete it now.
  If you ignore it, the default action is applied after 45 seconds
  (7 days by default — both configurable in Settings).
- **Main window**: shows every tracked screenshot, its capture time, size,
  status, and expiry. Select a row to keep, re-time, open, reveal, or delete it.
  The list refreshes automatically; countdowns update live.
- **Tray icon**: double-click to open, right-click for
  **Open MarkShots / Pause watching / Settings / Quit**.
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

`tools\ui_shot.py` and `tools\make_icon.py` are development helpers that
capture the app windows and regenerate the icon from
`windows\assets\app-logo.png`. The icon generator needs Pillow
(`python -m pip install pillow`); the app itself does not.

## Project layout

```
screenshot-keeper/
├─ README.md
├─ CHANGELOG.md
├─ docs/screenshots/       # README screenshots
├─ packaging/
│  ├─ build_release.ps1   # builds exe + installer + zip into release/
│  ├─ README.md
│  └─ windows/            # installer/uninstaller scripts used in the package
├─ release/               # built MarkShots.exe, setup, zip, checksums
├─ tools/
│  ├─ make_icon.py        # generates windows/assets/app.ico
│  ├─ ui_smoke.py         # end-to-end UI test
│  └─ ui_shot.py          # dev screenshots of the UI
└─ windows/
   ├─ run.cmd             # launch in the background (pythonw)
   ├─ run_debug.cmd       # launch with a console + debug logs
   ├─ run.pyw             # entry point
   ├─ requirements.txt    # “none” — standard library only
   ├─ version_info.txt    # EXE properties (name, version, description)
   ├─ assets/app.ico
   └─ markshots/
      ├─ app.py           # controller, prompt queue, expiry sweeper
      ├─ config.py        # JSON settings (+ old-data migration)
      ├─ store.py         # SQLite model
      ├─ watcher.py       # folder polling / new-file detection
      ├─ winutil.py       # Recycle Bin, autostart, single instance, DPI
      ├─ tray.py          # Win32 tray icon via ctypes
      ├─ ui.py            # prompt + manager window (tkinter)
      └─ selftest.py      # headless checks
```

## Optional: build a single .exe

The app runs directly from Python, but if you want a standalone executable:

```bat
cd windows
python -m pip install pyinstaller
python -m PyInstaller --noconsole --onefile --name MarkShots ^
  --icon assets\app.ico --add-data "assets;assets" run.pyw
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
| Prompt steals focus | It is designed to appear immediately after capture. Choose an answer; it will not appear again for that file. |

## Notes

- This build targets **Windows only**. The Android version was intentionally
  left out of this project.
- Windows path length limits and network drives are inherited from the OS; the
  Recycle Bin must be available for expiration to work.

## License

Copyright © 2026 MUHAMMAD ZAIM. All rights reserved.
This is proprietary software. The source code is not publicly available.
