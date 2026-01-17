# Kodi Library Refresh (Fork)

⚠️ **This is a fork of https://github.com/LinogeFly/kodi-library-refresh**

This fork adds **network media source support** for Kodi VFS paths such as `smb://` and `nfs://` by introducing a safe polling-based watcher.

---

## About

A service add-on for Kodi that helps keep its libraries up to date.

The add-on watches for changes in media sources and automatically refreshes Kodi libraries by performing library scans and clean-ups depending on how files and directories were changed.

- New files → library scan
- Deleted or moved files → library clean
- Mixed changes → scan + clean

Local filesystem paths use native filesystem events.  
**Network paths use polling with an offline guard** to prevent accidental mass deletions when a NAS or share disconnects.

---

## Features

- Supports **video**, **music**, or **both** libraries
- Refreshes only when nothing is playing
- **Local paths**: watchdog filesystem events
- **Network paths (`smb://`, `nfs://`)**: polling via Kodi VFS
- Offline-share protection to avoid false deletes
- Works on LibreELEC / Kodi service add-on model

---

## Network Media Sources (Fork enhancement)

This fork supports network media sources using a polling watcher:

- `smb://`
- `nfs://`
- other Kodi VFS paths

Because Kodi VFS paths do not reliably emit filesystem events, polling is used instead.  
Polling is debounced and guarded to prevent cleanup when a network share temporarily disappears.

---

## Installation

The add-on is not published in the official Kodi repository and must be installed from a ZIP file.

### Install from zip file

1. Download a release ZIP from this fork’s **Releases** page.
2. Enable **Unknown sources** in Kodi:
   - Settings → System → Add-ons → General
3. Go to:
   - Settings → Add-ons → Install from zip file
4. Select the downloaded ZIP.

---

## Usage

There is intentionally minimal configuration.

- Install and enable the add-on
- Choose whether to refresh:
  - Videos
  - Music
  - Both

**Note:**  
If you add new media sources after installation, restart Kodi or restart the add-on so the new sources are picked up.

---

## Versioning

- Add-on ID: `service.library-refresh`
- Fork version: **0.1.2**
- Base version: 0.1.1 (LinogeFly)

---

## Credits

Original add-on by **LinogeFly**  
Inspired by the [Library Watchdog](https://kodi.tv/addons/nexus/service.librarywatchdog) add-on.