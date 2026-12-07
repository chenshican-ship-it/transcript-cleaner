---
title: "How to Fix Subtitles That Are Out of Sync (Free, In-Browser)"
description: "Subtitles running early or late? Measure the offset, then shift every timestamp at once — free, in your browser, nothing uploaded. Works with SRT and VTT."
slug: "subtitle-out-of-sync"
published: false
tags: ["subtitles", "video", "productivity", "tooling"]
canonical_url: "https://chenshican-ship-it.github.io/transcript-cleaner/blog/subtitle-out-of-sync"
---

# How to Fix Subtitles That Are Out of Sync (Free, In-Browser)

Subtitles out of sync seems to have a hundred causes and two answers: either the timing is off by a constant amount (easy — fix it in seconds), or the error grows the longer you watch (harder, and no one-click fix is honest about it). This article shows you how to tell the two apart, measure your actual offset, and shift subtitle timing with the smallest tool that works — free, in your browser.

## Why subtitles go out of sync: the real causes

Four common culprits:

- **Frame-rate mismatch.** The classic cause, and the source of the "subtitles drift further behind the longer the video plays" symptom. A file timed for 25 fps played against 23.976 fps (or 29.97) stretches or compresses the timeline by roughly 4% — a few seconds of drift per minute. Neither file is "wrong"; they just disagree about how long a second is.
- **A different cut or release.** You grabbed subtitles for the theatrical cut and you're watching the director's cut. The whole file sits off by a constant amount — or, if scenes were re-timed internally, by different amounts at different points.
- **Audio drift on long files.** On long recordings — screen captures, conference recordings — the audio and video clocks can slowly diverge. Subtitles matched at minute two and don't at minute fifty.
- **A constant offset from the start.** Someone exported with a built-in offset, converted carelessly from another format, or the file simply began 30 seconds after the audio. The easiest case: one shift fixes the entire file.

## First: measure the offset

The subtitle sync fix starts with measurement, not guessing. Find one moment where you *know* the right timing — a line of dialogue that clearly matches the audio at, say, **1:23.5** in the video, while the subtitle shows it at **1:21.0**. The subtitle is 2.5 seconds early, so your offset is **+2.5s** (positive = push later; negative = pull earlier).

Then check a second moment near the *end* of the file. Same delta at both points? You have a **constant offset**, and one shift fixes everything. Different deltas — perfect at 5 minutes, a second off at 40 — mean **drift**, almost always frame-rate mismatch or a re-cut. Be honest here: shifting helps at one point but not the whole file, and true frame-rate conversion needs per-cue re-timing or re-encoding, which a simple shifter cannot fully fix.

## Method 1: One-click with the Subtitle Time Shifter

For the constant-offset case — which is the common one — the [Subtitle Time Shifter](https://chenshican-ship-it.github.io/transcript-cleaner/time-shift/) does the whole job in one pass:

1. Open your `.srt` or `.vtt` file (or paste its contents).
2. Enter the offset you measured — `+2.5s`, `-30s`, anything — or choose "reset first cue" and type the time that cue should actually start at.
3. Copy or download the shifted file.

It rewrites every timestamp and preserves the format: an SRT stays an SRT with comma-milliseconds, and a VTT stays a VTT with dot-milliseconds plus its `WEBVTT` header, `NOTE` blocks, and cue IDs intact. Negative results are clamped at zero, so the first cue never ends up with an impossible `-00:03:12` timestamp.

**🔒 Your subtitle file is never uploaded.** The tool runs 100% client-side — parsing and shifting happen in your browser, and nothing leaves your machine. That matters: subtitle files for unreleased films, internal training videos, or client deliverables are exactly the content you shouldn't paste into an unknown "free subtitle tool" that might log your text server-side. Verify with your DevTools Network tab: load the file and watch — zero uploads.

## Method 2: Manual and script approaches

If you'd rather do the offset math yourself:

- **Player hotkeys for viewing only.** VLC lets you nudge subtitle timing live (Tools → Effects → Synchronization). Fine for watching one video; it doesn't fix the file.
- **A short script.** Shifting SRT timestamps is a regex away. Here's a minimal Python version that adds 2.5 seconds to every timestamp and clamps at zero:

```python
import re

def shift_ms(ms, delta):
    ms = max(0, ms + delta)
    h, rem = divmod(ms, 3_600_000)
    m, rem = divmod(rem, 60_000)
    s, milli = divmod(rem, 1_000)
    return f"{h:02}:{m:02}:{s:02},{milli:03}"

def shift_ts(line, delta_ms):
    def repl(m):
        h, mi, s, ms = (int(x) for x in m.groups())
        return shift_ms(((h * 3600 + mi * 60 + s) * 1000 + ms), delta_ms)
    return re.sub(r"(\d{2}):(\d{2}):(\d{2}),(\d{3})", repl, line)

delta = 2_500  # +2.5 seconds
text = open("subs.srt", encoding="utf-8").read()
print("\n".join(shift_ts(line, delta) for line in text.splitlines()))
```

**Honest caveats:** the snippet is SRT-only — VTT uses dot-milliseconds, a `WEBVTT` header, and cue IDs, so the pattern needs adjusting. It won't fix cue overlap the shift creates, and hand-editing hundreds of cues invites a typo that silently breaks parsing. If you need this more than once, the browser tool does the same math, format-aware, in one pass.

## When shifting isn't enough

If your subtitles are ahead *and* behind at different points, no constant shift will save you — that's progressive desync:

- **Frame-rate mismatch:** rescale all timestamps by the ratio (e.g. × 25/23.976) rather than adding a constant. Editors like Subtitle Edit can do this; so can an ffmpeg rescale. An offset-only shifter cannot.
- **Internal re-cuts:** if scene lengths changed, even proportional scaling won't be right everywhere — re-time cues around the changed scenes, or re-encode the video to match the subtitle timing.
- **Audio drift:** the honest fix is on the audio side (re-sync or re-record), because subtitle timing can't track a clock that wanders.

The good news: the constant offset is the common case, and it's fully fixable in seconds.

## Constant offset vs. drifting desync

| Symptom | Likely cause | Fix |
|---|---|---|
| Consistently early or late by the same amount, start to finish | Constant offset from a different export, cut, or converter | One shift — fixes the whole file |
| Perfect for a few minutes, then steadily worse | Frame-rate mismatch (23.976 vs 25 vs 29.97 fps) | Rescale timestamps proportionally or re-encode — a constant shift only fixes one point |
| Fine early, off in the middle, fine again | Re-cut with internal scene-length changes | Per-cue re-timing around the changed scenes |
| Fine at first, audio slowly slides away over an hour | Audio clock drift on a long capture | Fix on the audio side; subtitle timing can't follow a wandering clock |

## FAQ

**Why do my subtitles get more out of sync the longer I watch?**
Almost certainly a frame-rate mismatch. If the subtitles assume 25 fps but the video plays at 23.976 fps (or vice versa), the error compounds at roughly 4% — a couple of seconds per minute. A constant shift fixes one moment and re-breaks the rest; the real fix is rescaling timestamps by the frame-rate ratio, or re-encoding at the subtitle file's frame rate.

**Can I shift subtitles by a fixed amount for free?**
Yes. The [Subtitle Time Shifter](https://chenshican-ship-it.github.io/transcript-cleaner/time-shift/) adds or subtracts any offset (like +2.5s or −30s) to every timestamp in an SRT or VTT file, or resets the first cue to a target time. No signup, no install, and the file never leaves your browser.

**Will shifting break my subtitle file format?**
No. The tool preserves the input format: SRT stays SRT with comma-milliseconds; VTT stays VTT with dot-milliseconds plus the `WEBVTT` header, `NOTE` blocks, and cue IDs. Negative timestamps are clamped at zero.

**My subtitles are ahead AND behind at different points — can I fix that?**
That's drifting desync, not a constant offset, so a single shift won't fix it. You need proportional re-scaling (frame-rate mismatch) or per-cue re-timing (re-cuts). If the error only appears on one long file, suspect audio drift and fix the sync at the source.

---

*Want the one-click version? [Subtitle Time Shifter](https://chenshican-ship-it.github.io/transcript-cleaner/time-shift/) adjusts subtitle timing for any SRT or VTT file — free, 100% in your browser, with nothing uploaded.*