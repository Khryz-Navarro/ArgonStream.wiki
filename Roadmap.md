What's planned for ArgonStream, in the order it's likely to be built. **None of it is in the app yet.** Each feature has a plan page here and an issue on GitHub (label [`roadmap`](https://github.com/Khryz-Navarro/ArgonStream/issues?q=label%3Aroadmap)). Comment on the issue to say what you'd use it for.

The phases go from what reuses the most of today's app to what needs the most new work.

## Phase 1: More from the links you paste

These extend the download flow that exists today, using yt-dlp only.

| Feature | What it does | Issue | Status |
|---|---|---|---|
| [Clips](Clips) | Download a YouTube clip as just that part of the video, named with its start and end | [#25](https://github.com/Khryz-Navarro/ArgonStream/issues/25) | Planned |
| [Playlists](Playlists) | Download a whole YouTube playlist, saved as a zip or a folder | [#26](https://github.com/Khryz-Navarro/ArgonStream/issues/26) | In progress: into a folder in [#40](https://github.com/Khryz-Navarro/ArgonStream/pull/40); the zip is next |
| [GIFs from X](GIFs-from-X) | Recognize GIFs posted on X (Twitter) and save them as real `.gif` files | [#27](https://github.com/Khryz-Navarro/ArgonStream/issues/27) | Planned |

## Phase 2: Tools for files on your computer

A new **Tools** tab that works on files you already have, using the ffmpeg the app already bundles.

| Feature | What it does | Issue | Status |
|---|---|---|---|
| [Convert](Convert) | Convert a video or audio file to another format, with the codec you choose | [#28](https://github.com/Khryz-Navarro/ArgonStream/issues/28) | Planned |
| [Compress for Discord](Compress-for-Discord) | Shrink a video to a target file size, such as Discord's upload limit | [#29](https://github.com/Khryz-Navarro/ArgonStream/issues/29) | Planned |
| [Trim & crop](Trim-and-crop) | Cut a video to a start and end, crop it, or change its aspect ratio | [#30](https://github.com/Khryz-Navarro/ArgonStream/issues/30) | Planned |

## Phase 3: New engines

These need a new program or model that the app downloads and keeps up to date, the way it handles yt-dlp today.

| Feature | What it does | Issue | Status |
|---|---|---|---|
| [Image galleries](Image-galleries) | Download image galleries from the sites gallery-dl supports | [#31](https://github.com/Khryz-Navarro/ArgonStream/issues/31) | Planned |
| [Transcribe](Transcribe) | Make a text transcript, SRT or ASS subtitles, or burned-in captions | [#32](https://github.com/Khryz-Navarro/ArgonStream/issues/32) | Planned |

## Phase 4: Beyond the desktop

Separate projects that reuse what the app does. These are still being explored.

| Feature | What it does | Issue | Status |
|---|---|---|---|
| [Mobile app (PWA)](Mobile-app) | Install ArgonStream as a mobile app and share links to it from your phone | [#33](https://github.com/Khryz-Navarro/ArgonStream/issues/33) | Exploring |
| [Discord bot](Discord-bot) | Use ArgonStream from Discord: `/argonstream`, `/convert`, `/compress` | [#34](https://github.com/Khryz-Navarro/ArgonStream/issues/34) | Exploring |

## How a feature moves

**Exploring** (is it worth building, and how?) → **Planned** (the plan page says how) → **In progress** (a pull request is open) → **Shipped in vX.Y.Z** (in a release).

When the status changes, update the table here, the feature's page and its issue. The issue closes when the feature ships.

## What doesn't change

Every feature follows the rules in [CONTRIBUTING](https://github.com/Khryz-Navarro/ArgonStream/blob/main/CONTRIBUTING.md#rules-that-keep-the-app-safe):

- links are checked and passed after `--`, so they're never read as options;
- values from the page are checked against fixed lists;
- the app only deletes files it made;
- files the user picks come from the system's file dialog, opened by the backend.

Each feature ships in its own pull request (or a stack of small ones) with a new version.
