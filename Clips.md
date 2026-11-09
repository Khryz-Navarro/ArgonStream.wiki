> **Status:** Planned · Phase 1 of the [Roadmap](Roadmap) · Issue [#25](https://github.com/Khryz-Navarro/ArgonStream/issues/25)

## What it does

Paste a YouTube clip link (`youtube.com/clip/…`) and get just that part of the video, not the whole thing. The file name shows where the clip comes from: `Video Title (1:23–1:45).mp4`.

## How it would work

- **Recognizing a clip:** yt-dlp recognizes clip links and reports the clip's start and end along with the original video. The preview can show "Clip, 1:23–1:45 of *Video Title*".
- **Downloading only the clip:** check on the current yt-dlp whether it downloads just the clip by itself. If it doesn't, pass the times with `--download-sections "*START-END"`. That needs ffmpeg, which the app bundles.
- **Where it goes in the code:**
  - `download_args` in `src/ytdlp.rs` gets the section option, before `--` like every other option.
  - The clip times come from yt-dlp's own lookup, never from the page.
  - The `NAME|` print line gains the start and end, so `styled_name` can add them in every file-name style.
- **Quality choices:** stay the same. Audio-only clips work too.

## Open questions

- Should clips be cut at the exact frame, which means re-encoding and is slower, or at the nearest keyframe, which is fast but can start a second early? yt-dlp has `--force-keyframes-at-cuts` for the exact cut.
- Should a pasted clip link offer "download the whole video" as well?

## Risks

- YouTube changes how clips are served from time to time. The feature depends on yt-dlp keeping up, which it does through its daily updates.
