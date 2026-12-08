# Changelog

All notable changes to MarkShots are documented here.

## 1.1.0 — 2026-12-08

### Added

- New MarkShots logo and application icon, generated from the supplied artwork
  and applied to the EXE, shortcuts, main window, taskbar, and system tray.

### Fixed

- The taskbar button no longer merges into the Python/IDLE button or shows the
  Python icon. MarkShots now registers its own AppUserModelID and window icons.
- The tray icon now uses the new MarkShots mark at every icon size.

### Changed

- The screenshot retention prompt opens in the exact centre of the screen
  instead of the bottom-right corner.
- Updated installer messages and documentation to match the new branding.

## 1.0.0 — 2026-12-07

- First public release.
- Watches screenshot folders and asks what to do with each new screenshot.
- Keep forever, delete now, or expire after 1 hour to 30 days (plus custom).
- Expired screenshots are moved to the Windows Recycle Bin.
- Runs in the system tray with optional start-at-sign-in.
- Per-user installer, portable ZIP, and standalone EXE.
