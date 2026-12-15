<h1 align="center">Soundcloud For Creators - Track Upload and Fan Engagement Desktop App on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0a7ea4?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><i>Soundcloud For Creators - music upload tool, fan engagement manager, track analytics, creator desktop app</i></p>

<p align="center"><img src="./assets/cover.png" alt="Soundcloud For Creators on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Grab the Installer</h2>

<p align="center">
  <a href="https://elijahadams5222.github.io/soundcloud-for-creators/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added batch upload queue with per-track metadata editing for WAV, FLAC, and AIFF files before publishing.
* Fixed comment notifications not refreshing in the Activity panel when switching between multiple artist profiles.
* Improved waveform generation speed for long mixes, cutting render time on 60 minute sets by roughly half.
* Added a coverage map view in Stats that breaks down plays, likes, and reposts by country and city.
* Removed the legacy private share link dialog and replaced it with the current share menu options.
​
## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3.1 | 2026-02-19 | Batch upload queue, coverage map, faster waveform rendering |
| 2026.3 | 2026-02-03 | Profile switcher redesign, comment inbox filters, FLAC fix |
| 2026.2.2 | 2026-01-14 | Scheduling timezone fix, stats export to CSV, upload retries |
| 2026.2.1 | 2025-12-09 | Playlist reordering, repost feed refresh, memory leak patch |
| 2026.2 | 2025-11-21 | New stats dashboard, bulk comment replies, dark theme |
​
## Core features
​
* Upload finished tracks in WAV, FLAC, MP3, and AIFF with embedded artwork and tags carried over from your DAW exports.
* Schedule releases ahead of time and set track permissions, including private links and timed public access.
* Manage fan comments, replies, and reposts from a unified inbox across all connected artist profiles.
* Track plays, likes, reposts, and listener geography in the stats dashboard, with CSV export for offline analysis.
* Organize releases into playlists and reorder or re-tag tracks without re-uploading audio.
* Switch between multiple artist accounts without signing out, keeping upload queues separate per profile.
* Monitor storage limits and track quotas from the account panel before starting a large upload.

## Migration from previous versions

Version 2026.3 moves the settings store from the roaming AppData folder to a per-profile location under your Documents folder, so each artist profile keeps its own upload presets and notification rules. The older private share link dialog is gone, but existing links created with it still resolve; any saved link templates in preferences will need to be recreated in the new share menu. The stats database schema was updated and old play counts are read-only in the dashboard.

To upgrade, run the installer over your existing 2026.2 installation. On first launch, choose Import Settings from the profile menu and point it at the backup file the installer writes to `Documents\SoundcloudForCreators\backup-2026.2\settings.json`. If you skipped the backup during a clean install, export stats and queue presets from 2026.2 before uninstalling.

## FAQ
​
### Can I upload a track and keep it private until a release date?
Yes. Set the track to scheduled in the upload dialog, pick a date and time, and it stays private until that moment. You can edit or cancel the schedule from the Uploads panel at any point before it goes live.

### How does the stats dashboard count a play?
A play is counted once per track per listener session, matching the reporting you see on the web dashboard. Exports from the stats CSV include the same deduplication rules, so figures line up between the app and the browser.

### Can I manage more than one artist profile from a single install?
Yes. Add profiles from the account panel and switch between them from the profile menu. Each profile keeps its own upload queue, notification rules, and settings file, and you stay signed in to all of them until you sign out manually.

### What happens to a scheduled upload if my machine is offline at release time?
The upload stays queued and publishes automatically the next time the app connects. Scheduled times are stored locally, so a reboot or network drop does not cancel the release; check the Uploads panel for the current status.

## Notes

SoundCloud is a trademark of SoundCloud Global Limited and its affiliates. Soundcloud For Creators is an independent desktop client for Windows and is not published by or affiliated with SoundCloud. Version numbers and release dates shown here refer to this desktop app only.

<!-- m:4c820d66dc -->

