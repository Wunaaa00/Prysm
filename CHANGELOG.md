# Changelog

All notable changes to Prysm are listed here. Downloads for every version are on the [Releases](https://github.com/Wunaaa00/Prysm/releases) page.

## 1.0.2 — 14 December 2026

### New
- **Prysm now updates itself.** When a new version is released, **Update to Prysm x.y.z** appears in Start and in Prysm settings › Updates. One click downloads it, checks it against the release's SHA-256 checksum and restarts Prysm on the new version, keeping your pins and settings. You can turn off automatic checks, or check by hand any time.

### Fixed
- Right-clicking a file or folder could freeze Prysm and then crash it. Some right-click add-ons from other apps change program code in ways that a Windows security feature Prysm had switched on treats as an attack, so Windows closed Prysm. Prysm now hosts these add-ons the same way Explorer does.
- Prysm now respects the list of right-click add-ons blocked in Windows. Before, a blocked add-on could still load into Prysm Files and make every folder right-click take over ten seconds.
- Fixed a rare crash when an app closed while you were dragging its icon along the bar.

## 1.0.1 — 2 December 2026

### Fixed
- Maximised apps could slide underneath the bar, hiding their bottom edge. Windows sometimes drops the screen space the bar reserves, for example after a game changes the display mode. Prysm now notices within a few seconds, takes the space back, and maximised windows fit above the bar again.
- The bar keeps its screen space on every monitor after Explorer restarts.

## 1.0.0 — 26 November 2026

The first public release.

### The bar
- A full-width frosted-glass bar on every monitor that sits flush with the bottom edge, with an optional floating style.
- Pinned and running apps with "open" and "in front" indicators. Brings over your existing taskbar pins on first launch.
- Drag icons to reorder them. Dropping a running app among your pins pins it.
- Jump lists in a glass menu: recent files, custom sections and tasks (for example Steam's recent games and Store/Library/Friends).
- Widgets: a clock with seconds, weather, network, Bluetooth and volume, today's screen time with a seven-day chart, and now playing tinted to match the album art.
- A glass tray with every app's tray icon, which respond to clicks exactly as on the taskbar.
- Right-click menus on the volume, network and Bluetooth icons, matching Windows.
- Steps aside for full-screen games and videos. The Windows key brings it back with Start.

### Prysm Start
- A classic two-column Start menu in glass: apps on the left, places on the right.
- Search apps, settings and files, run commands and paths, and work out sums.
- Opens with the Windows key, while Windows' other key shortcuts keep working.

### Prysm Files
- A glass file manager with breadcrumbs, a sidebar, a details pane and a This PC page showing how full each drive is.
- Browse inside `.zip`, `.7z`, `.rar`, `.tar`, `.gz` and `.cab` archives, with Extract all.
- Explorer's own right-click menu, drag and drop, type-to-jump and the usual shortcuts.
- Opens with Win+E, and optionally for folders opened by other apps.

### Everything else
- A per-user installer (no admin rights needed) with a proper entry in Settings › Apps and a clean uninstall.
- Starts as soon as you sign in. The bar appears in under a second once Prysm starts.
- Puts the normal taskbar back exactly as it was whenever Prysm closes.
