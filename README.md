<h1 align="center">Tidal Desktop - Lossless Music Streaming Client for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-e11d48?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Tidal Desktop - lossless audio player, album library, playlist manager, Windows music app</i></p>

<p align="center"><img src="./assets/cover.png" alt="Tidal Desktop on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">⬇️ Windows 10/11 Download</h2>

<p align="center">
  <a href="https://rubydemir33.github.io/tidal-desktop/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a queue history panel so tracks played earlier in a session can be re-added without searching the library again.
* Fixed gapless playback stalling for one to two seconds on albums with mixed 16-bit and 24-bit FLAC tracks.
* Improved library indexing speed by roughly 40 percent on collections above 10,000 saved albums.
* Removed the legacy "Offline Cache" folder setting from Preferences, replaced by the per-device storage selector under Downloads.
* Updated the bundled audio engine to 2.9.1, which corrects sample rate reporting on USB DACs over 96 kHz.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-18 | Queue history panel, gapless FLAC fix, faster library indexing |
| 2026.1 | 2026-01-22 | Per-device storage selector, DAC sample rate reporting, lyric panel scroll fix |
| 2025.6 | 2025-11-14 | Mix builder drag and drop, MQA decoding fix, reduced idle memory use |
| 2025.5 | 2025-09-30 | Album grid sorting options, playlist sync conflict fix, new audio engine |
| 2025.4 | 2025-08-12 | Saved album export to M3U, search filters for playlists, crash fix on resume |

## Core features

* Plays lossless FLAC, ALAC, and WAV files alongside AAC streams, with bit depth and sample rate shown in the now playing bar.
* Keeps saved albums, mixes, and playlists in a single library view with search across artists, releases, and track titles.
* Supports queue management with reorder, play next, and add to queue actions from any list context menu.
* Downloads albums and playlists for offline playback, with a per-device storage selector under Preferences.
* Renders synchronized lyrics in a side panel that follows playback position and scrolls independently.
* Exposes an output device selector for WASAPI, ASIO, and direct sound paths, with exclusive mode support.
* Exports playlists and album track lists to M3U and M3U8 files.
* Syncs library state and queue position across signed-in devices on the same account.

## Migration from previous versions

Version 2026.2 drops the legacy "Offline Cache" path setting and reads downloads from the per-device storage selector introduced in 2026.1. Existing downloads stored in the old cache folder are still playable but are not shown in the Downloads view until they are re-added, and the old folder is no longer cleaned up automatically. The M3U export format is unchanged.

Before upgrading, open Preferences, go to Library, and choose Export Library Backup to save a JSON snapshot of your saved albums, playlists, and output device settings. Run the installer over the existing 2026.x installation, then on first launch use Import Library Backup to restore the snapshot and re-point each device to its download folder under Preferences, Downloads.

## FAQ

### Does Tidal Desktop keep playing when the window is closed to the tray?

Yes. Closing the main window minimizes to the system tray and playback continues. Use Quit from the tray icon menu to stop the app and release the audio device.

### Can I point downloads at an external drive that is sometimes disconnected?
​
Yes. Set the storage location per device under Preferences, Downloads. If the drive is missing at launch, downloaded tracks are marked unavailable until the path returns and playback falls back to streaming.

### How do I move my library to a second Windows machine?

Export Library Backup from Preferences, Library on the first machine, copy the JSON file over, and use Import Library Backup on the second. Download folders are not included in the backup and must be re-selected.
​
### Why does the now playing bar show 16-bit when the album is 24-bit?

The bar reports what the DAC is actually receiving. Check Preferences, Audio and confirm the output device supports the track's sample rate and that exclusive mode is enabled if you want the native rate passed through.

## Notes

Tidal Desktop is an independent Windows client and is not affiliated with, endorsed by, or sponsored by TIDAL. TIDAL and related marks are trademarks of their respective owners. Playback of catalog content requires an active TIDAL subscription and account sign-in.

<!-- m:a91c2b5034 -->
