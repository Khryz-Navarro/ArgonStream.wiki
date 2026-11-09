> **Status:** Planned · Phase 1 of the [Roadmap](Roadmap) · Issue [#26](https://github.com/Khryz-Navarro/ArgonStream/issues/26)

## What it does

Paste a playlist link and download every video in it, in the quality you pick, as one `.zip` (or a folder). Today a link with `&list=` downloads only the one video, which the README lists as a known limitation.

## How it would work

- **Today:**
  - `info_args` and `download_args` in `src/ytdlp.rs` always pass `--no-playlist`.
  - The tests check for it (`assert!(args.iter().any(|a| a == "--no-playlist"))`).
- **The choice:** when a link has a playlist, the preview offers **This video** or **Whole playlist (N videos)**. A fixed value from the page decides which option is used, never anything typed.
- **Looking up the playlist:** one yt-dlp call with `--flat-playlist` lists the titles quickly, without opening each video.
- **Downloading:**
  - The videos go one by one, or a few at a time, into a folder named after the playlist.
  - Files are named with `%(playlist_index)s` so they keep the playlist's order: `01 Video Title.mp4`.
  - The Downloads History shows one item with "12 of 40" progress. It expands to show each video.
- **Pause and resume:** yt-dlp skips what's already downloaded, with `--download-archive` or simply the existing files. Resume continues where it stopped, as it does for one video today.
- **The zip:**
  - Made after the last video, then the folder is removed.
  - Needs a zip library (the `zip` crate). Videos are already compressed, so the zip stores them without compressing again (`Stored`), which is fast.
- **Errors:** a private or removed video in the playlist is skipped and listed (`--ignore-errors`), so one bad item doesn't stop the rest.

## Open questions

- Zip by default, or a plain folder with a "Make a zip" button? A folder is easier to watch from as it downloads.
- Should you be able to pick which videos to download (`--playlist-items`)?
- How many at once? One at a time is kindest to YouTube's rate limits.

## Risks

- **Big playlists:** downloads can run for hours and need lots of disk space. Show the total size when yt-dlp knows it, and check free space before zipping.
- **Rate limits:** YouTube may slow down or block many downloads in a row. Signed-in cookies help, with the same account cautions as in the README.
- **Zip size:** above 4 GB a zip needs the Zip64 format. The `zip` crate writes it, but very old unzip tools can't read it.
