---
name: mkt-ad-creative
description: Turn client video and images into ad-ready versions for Meta, Google (Performance Max, Demand Gen, YouTube) and LinkedIn using FFmpeg on the command line: resize and crop to 9:16, 4:5, 1:1 and 16:9, trim 6, 15 and 30-second cuts, burn in captions (including FFmpeg's built-in whisper transcription), normalise loudness, keep text in safe zones, and export within file limits. Checks each file against Specwell's format specs. HyperFrames for simple motion ads. Use when given a video or image to adapt for paid placements, when a platform rejects a file, or when asked for cut-downs or captions.
---

# Ad creative

Most creative work in an agency is adapting what the client already has: one landscape video becomes a vertical Reel, a 15-second cut, a captioned square for the feed. FFmpeg does all of it locally, for free, and the same command works every time.

## How to use this skill

**What you need first:** the source files, the placements they're for, and any brand rules (fonts, logo position, required text). Check FFmpeg is installed with `ffmpeg -version`. For exact limits per placement, call Specwell `get_format_spec` or the platform's own spec page; platforms change limits often.

1. Inspect the source with `ffprobe` (section 1).
2. Make each version (sections 2 to 5), writing new files. Never overwrite the original.
3. Check every output (section 6) and list them with their specs.

---

## 1. Inspect first

```bash
ffprobe -v error -show_entries stream=codec_name,width,height,r_frame_rate,duration -show_entries format=duration,size -of compact input.mp4
```

Note resolution, frame rate, duration and whether there's audio. A 720p source won't become a sharp 1080×1920; say so.

## 2. Aspect ratios

| Ratio | Size | Common placements |
| --- | --- | --- |
| 9:16 | 1080×1920 | Reels, Stories, TikTok, YouTube Shorts, Demand Gen vertical |
| 4:5 | 1080×1350 | Meta and LinkedIn feeds |
| 1:1 | 1080×1080 | Feeds, PMax square image |
| 16:9 | 1920×1080 | YouTube in-stream, LinkedIn, PMax landscape video |
| 1.91:1 | 1200×628 | PMax and Demand Gen landscape image |

Crop when the subject is central (fills the frame); pad when cropping would cut something important (keeps everything, adds bars or a blurred background).

```bash
# Crop 16:9 to 9:16, centred
ffmpeg -i input.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920" -c:a copy out-9x16.mp4

# Crop with the subject off-centre: shift x (0 = left edge)
ffmpeg -i input.mp4 -vf "crop=ih*9/16:ih:x=200:y=0,scale=1080:1920" -c:a copy out-9x16.mp4

# Fit inside 1:1 with a blurred background instead of cropping
ffmpeg -i input.mp4 -filter_complex "[0:v]scale=1080:1080:force_original_aspect_ratio=increase,crop=1080:1080,boxblur=20[bg];[0:v]scale=1080:1080:force_original_aspect_ratio=decrease[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2" -c:a copy out-1x1.mp4

# Images
ffmpeg -i photo.jpg -vf "scale=1200:628:force_original_aspect_ratio=increase,crop=1200:628" out-191x1.jpg
```

Watch the frame after cropping (section 6): auto-centring cuts off faces and logos more often than you'd expect.

## 3. Cut-downs

```bash
# 15 seconds from 0:04, re-encoded so the cut is frame-accurate
ffmpeg -ss 4 -i input.mp4 -t 15 -c:v libx264 -crf 20 -c:a aac out-15s.mp4
```

- The first 2 seconds decide whether anyone watches. Start on the strongest shot or the hook line, not a logo.
- Common lengths: 6 seconds (YouTube bumper, can't be skipped), 15 seconds, 30 seconds. Check the placement's maximum in Specwell.
- End on the offer and the call to action, held long enough to read.

## 4. Captions

Most feed video is watched with the sound off, so burn captions in.

```bash
# Transcribe with FFmpeg's whisper filter (needs a whisper.cpp model file, e.g. ggml-base.en.bin)
ffmpeg -i input.mp4 -vn -af "whisper=model=ggml-base.en.bin:language=en:destination=captions.srt:format=srt" -f null -

# Burn in, styled: large, bold, with an outline, placed in the safe zone
ffmpeg -i out-9x16.mp4 -vf "subtitles=captions.srt:force_style='FontName=Arial,FontSize=14,Bold=1,Outline=2,MarginV=180'" -c:a copy out-9x16-captioned.mp4
```

- The whisper filter is in recent FFmpeg builds (8.0 and later, including the Gyan full build). Models download free from the whisper.cpp project. If the filter isn't available, write the SRT from the script.
- **Always read the transcript before burning it in.** Check names, prices, pay rates and the brand name; transcription gets these wrong.
- On Windows, a path inside `subtitles=` needs escaping (`C\:/path/captions.srt`). Running from the same folder avoids it.

## 5. Sound and export

```bash
# Normalise loudness for social and online video
ffmpeg -i in.mp4 -af "loudnorm=I=-14:TP=-1.5:LRA=11" -c:v copy out.mp4

# Final export: H.264, widely accepted, starts playing before it fully downloads
ffmpeg -i in.mp4 -c:v libx264 -crf 20 -preset slow -pix_fmt yuv420p -r 30 -c:a aac -b:a 128k -movflags +faststart final.mp4
```

- Keep text and logos out of the edges on vertical video: Reels and Stories cover the top and bottom of the frame with the interface. Use Meta's safe-zone guidance for the exact margins.
- Check file size against the placement limit; raise `-crf` (lower quality) if a file is too big.

## 6. Check every output

- `ffprobe` each file: right size, ratio, duration, frame rate, audio present.
- Pull three frames and look at them: `ffmpeg -i final.mp4 -vf "select='eq(n,0)+eq(n,90)+eq(n,300)'" -fps_mode vfr frame-%d.png`. Check nothing important was cropped and captions sit clear of the interface.
- Check against Specwell `get_format_spec` for the placement.

## Motion graphics

For a short animated ad from text (a price reveal, a stat count-up, a logo sting), HyperFrames turns HTML into MP4 locally and is free (Apache-2.0). Install it from [CONNECTORS.md](../../CONNECTORS.md) and use its `hyperframes` skill. Canva and Adobe Express (both connected) suit designed statics and template edits.

---

## Output format

```
## Ad creative: Northline summer drivers video (source 1920×1080, 42s, 25fps)

| File | Placement | Size | Length | Captions | Checked |
| --- | --- | --- | --- | --- | --- |
| northline-9x16-15s.mp4 | Reels, Stories, Shorts | 1080×1920 | 15s | Burned in | Specwell OK, frames checked |
| northline-4x5-15s.mp4 | Meta feed | 1080×1350 | 15s | Burned in | OK |
| northline-16x9-6s.mp4 | YouTube bumper | 1920×1080 | 6s | None | OK |

Notes
- Transcript fixed: "£13.20" was transcribed as "£30.20".
- 9:16 crop shifted 200px left to keep the driver's face in frame.
```
