<h1 align="center">Cinesamples Musio - Cloud Instrument Streaming Client for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-6366f1?style=flat&labelColor=555" alt="Version v1.0"></p>

<p align="center"><i>Cinesamples Musio - cloud sample library, orchestral instruments, articulation streaming, Windows composer tool</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cinesamples Musio on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Grab the Installer</h2>

<p align="center">
  <a href="https://emekac1.github.io/cinesamples-musio/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added offline articulation caching so previously streamed patches load from local disk when the connection drops.
* Fixed a crash when switching between two orchestral sections while a legato transition was still decoding.
* Improved streaming throughput by prefetching the next articulation in the browser list before a note is played.
* Reworked the Library browser to group instruments by articulation family and show per-patch download size.
* Updated the bundled audio engine to 2.8.4 with faster sample rate conversion on 96 kHz sessions.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Offline articulation cache, browser grouping, engine 2.8.4 |
| 2026.1 | 2026-01-14 | Prefetch streaming, legato stability fixes, bandwidth meter |
| 2025.9 | 2025-09-23 | New brass articulations, resizable browser panel, login fix |
| 2025.7 | 2025-07-08 | Patch search filters, sample cache cleanup tool |
| 2025.5 | 2025-05-20 | First 2025 engine refresh, faster library index sync |

## Core features
​
* Streams orchestral instruments and articulations from the cloud library on demand without downloading whole sections.
* Browses the full catalog by instrument family, articulation type, and patch size.
* Supports MIDI input, keyswitch articulation changes, and velocity mapped round robins.
* Runs as a standalone Windows application or as a VST3 and AAX plugin inside a host.
* Keeps a local sample cache with size limits and manual or automatic cleanup.
* Adjusts buffer size and streaming quality per session in the audio settings panel.
* Signs in with a Cinesamples account and syncs library access across machines.

## Migration from previous versions

Library index files from 2025.x are re-read on first launch, but the old single-file patch list is replaced by per-family index files stored under the Musio data folder. Custom keyswitch maps and audio settings are carried over automatically, and the legacy cache location is no longer scanned, so previously downloaded samples must be fetched again.
​
Before upgrading, open Settings, Audio and export your current audio configuration, or copy the Musio data folder to a backup location. Run the 2026.2 installer from the download button, sign in, and use Settings, Library to verify the index finished rebuilding; the offline cache then repopulates as instruments are played.

## FAQ

### Do streamed articulations work without an internet connection?

Only articulations already played and cached locally. The offline cache keeps recent patches on disk, but uncached instruments need a connection to stream.

### Can I use Musio inside my DAW instead of the standalone app?

Yes. The installer registers a VST3 and an AAX build, so the same library and cache are available from your host of choice.

### Where are downloaded samples stored on Windows?
​
In the Musio data folder under your user profile by default. You can move it to another drive in Settings, Library and the app updates its paths.

### How do I free up disk space used by the sample cache?

Use Settings, Library, Clear cache to remove cached articulations, or set a maximum cache size so older samples are evicted automatically.

## Notes

Cinesamples and Musio are trademarks of Cinesamples, Inc. Windows, VST3, and AAX are trademarks or registered trademarks of their respective owners. Version numbers, release dates, and feature details on this page are illustrative.

<!-- m:3b7f9581f5 -->

