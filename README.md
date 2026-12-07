# MarkShots

**Decide what happens to every screenshot, the moment you take it.**

MarkShots watches your screenshot folders and asks, for each new screenshot, whether to **keep it forever** or **delete it after a chosen time**. Expired screenshots go to the Recycle Bin, so you can always restore them.

## MarkShots screenshot
<img width="692" height="545" alt="main" src="https://github.com/user-attachments/assets/552f3acc-ec80-459b-9388-ce993b19f156" />
<img width="1022" height="734" alt="Screenshot 2026-12-07 150101" src="https://github.com/user-attachments/assets/065c86a0-8aff-4fa0-9dd6-6cc83da5f7a5" />



## Download

**[⬇ Download MarkShots 1.0.0 for Windows](../../releases/latest)**

Requires Windows 10/11 (64-bit). No administrator rights needed.

| File | Purpose |
|---|---|
| `MarkShotsSetup.exe` | Recommended installer |
| `MarkShots-1.0.0-Windows.zip` | Portable package with install/uninstall scripts |
| `MarkShots.exe` | Run directly, no install |
| `SHA256SUMS.txt` | Checksums to verify your download |

## Features

- Watches your screenshot folders automatically
- Prompts you on every new screenshot: keep forever or set an expiry
- Expired screenshots go to the Recycle Bin, never permanently deleted
- Runs quietly in the system tray
- Uninstalling never deletes your screenshots

## Installation

1. Download **MarkShotsSetup.exe** from the [Releases page](../../releases/latest) and run it.

   *Prefer a portable install? Download `MarkShots-1.0.0-Windows.zip`, extract it, and run **Install MarkShots.cmd**.*
2. The installer:
   - Installs to `%LOCALAPPDATA%\Programs\MarkShots`
   - Adds Start Menu and Desktop shortcuts
   - Registers MarkShots in Apps & features
   - Starts the app in the system tray
3. Open MarkShots from the Start menu or tray icon.
4. Check your folders in **Settings** and click **Save settings**.
5. Take a screenshot and choose **Keep forever** or an expiry period.

You can also run `MarkShots.exe` directly without installing.

### Using Win+Shift+S

Enable **Auto save original screenshots** in the Snipping Tool. Otherwise Windows only copies the image to the clipboard and never saves a file for MarkShots to detect.

## Uninstall

Run **Uninstall MarkShots.cmd** (portable package), or go to **Settings > Apps > Installed apps > MarkShots**.

Your settings and history stay in `%APPDATA%\MarkShots`. Your screenshots are never deleted by uninstalling.

## Windows SmartScreen warning

MarkShots is not code-signed, so Windows SmartScreen may show a warning the first time you run it. Choose **More info > Run anyway** only if you downloaded it from this official repository.

## Verify your download

Compare your file's hash with `SHA256SUMS.txt` from the release. In PowerShell:

```powershell
Get-FileHash .\MarkShotsSetup.exe -Algorithm SHA256
```

## License

Copyright © 2026 MUHAMMAD ZAIM. All rights reserved.
This is proprietary software. The source code is not publicly available.
