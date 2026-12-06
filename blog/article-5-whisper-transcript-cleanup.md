---
title: "How to Clean Up a Whisper Transcript (or Any AI Transcription Output)"
description: "Whisper and other AI transcriptions still leave duplicates, hallucinated tags, and filler words. Here's how to clean them — one click, or by hand."
slug: "whisper-transcript-cleanup"
published: false
tags: ["transcription", "ai", "productivity", "tooling"]
canonical_url: "https://chenshican-ship-it.github.io/transcript-cleaner/blog/whisper-transcript-cleanup"
---

# How to Clean Up a Whisper Transcript (or Any AI Transcription Output)

OpenAI's Whisper and its peers — AssemblyAI, Deepgram, otter.ai, and the dozens of apps built on them — are a real step up from YouTube's auto-captions. They add punctuation, keep up with fast speech, and handle accents far better. But "better than auto-captions" is a low bar. A raw Whisper export is still messy in specific, predictable ways, and if you're publishing the transcript, feeding it to an LLM, or archiving meeting notes, that mess matters.

The good news: most of Whisper's mess is mechanical junk a script or cleaner can remove. The bad news: one kind is semantic, and no tool can fix it. This article covers both.

## What Whisper does well — and what it leaves behind

Whisper's strengths are exactly what you paid the transcription for: accurate words, real punctuation, sensible sentence breaks, and decent handling of names and technical terms. It transcribes what was actually said.

What it leaves behind is the residue of *how* it works:

- **Duplicate lines at silences.** Whisper processes audio in 30-second windows. When a pause stretches across a window boundary, the model often re-transcribes the tail of the previous phrase — so you get "…and that's why / and that's why / and that's why" scattered through the file, usually near quiet moments.
- **Hallucinated tags during silent gaps.** During silence or background noise, Whisper sometimes invents caption-style text: `[Music]`, `[Applause]`, `[BLANK_AUDIO]`, or even full sentences that were never spoken.
- **Filler words.** Whisper transcribes faithfully — which means every "um," "uh," "you know," and "sort of" from natural speech is in the file, because people actually said them.
- **Timestamps.** If you exported `.srt` or `.vtt`, you have cue numbers and `00:01:23,456 --> 00:01:27,120` lines everywhere. Even plain `.txt` exports from some wrappers include them.
- **Occasional punctuation oddities.** Missing periods at pauses, odd commas, or capitalized fragments mid-sentence — especially with background music or crosstalk.

Whisper gives you an accurate record of the audio; cleanup turns that record into readable text.

## Method 1: One-click cleanup with a browser-based cleaner

The fastest path for most people is to paste the Whisper export into a dedicated cleaner. [Transcript Cleaner](https://chenshican-ship-it.github.io/transcript-cleaner/) auto-detects the format — `.txt`, `.srt`, `.vtt`, or raw pasted text — and strips:

- Duplicate consecutive lines (the silence-repeats Whisper leaves behind)
- Caption tags like `[Music]`, `[Applause]`, `[Laughter]`
- Filler words: *um, uh, you know, I mean…* (the list is editable)
- Timestamp lines and cue numbers from SRT/VTT exports

It can merge the result into readable paragraphs, show word counts, and let you copy or download the cleaned `.txt` — no signup, no install.

**Privacy matters more for Whisper users than for almost anyone else.** People transcribe with Whisper for a reason: unpublished interviews, internal meetings, legal deposition recordings, medical notes, client calls, podcasts before release. That's exactly the content you should not paste into an unknown "free transcription cleanup" site that might log your text server-side. Transcript Cleaner runs 100% client-side — nothing is uploaded, the processing happens in your browser, and it keeps working offline once the page is loaded. You can verify this yourself with the DevTools Network tab: paste a transcript and watch — zero requests leave your machine.

## Method 2: Text editors and scripts for the mechanical parts

If you'd rather not paste into a web tool, or you're cleaning dozens of files, the mechanical junk is easy to handle yourself:

- **Dedupe consecutive lines.** In Notepad++ (View → Show Symbol, or use the "Edit → Operations" or a regex find-replace with `.+$` capturing mode) or VS Code, you can find repeated adjacent lines. In VS Code with regex enabled, a find like `^(.+)\n\1$` replace with `$1` run repeatedly collapses adjacent duplicates.
- **Strip tags.** A simple regex like `\[(Music|Applause|Laughter|BLANK_AUDIO)\]` → empty handles caption artifacts.
- **Strip SRT/VTT scaffolding.** Delete lines matching `^\d+$` (cue numbers), `-->` (time arrows), and timestamp lines.

Or one short script — Python handles it in a dozen lines:

```python
import re
text = open("whisper.txt", encoding="utf-8").read()
text = re.sub(r"\[(?:Music|Applause|Laughter|BLANK_AUDIO)\]", "", text)
lines, out = text.splitlines(), []
for line in lines:
    line = line.strip()
    if not line or line == (out[-1] if out else None):
        continue
    out.append(line)
print("\n".join(out))
```

**Honest caveats:** this collapses only *adjacent* duplicates (a repeat separated by a tag or blank line survives), it won't touch filler words unless you add a list, and every regex is a bet that real speech never matches your pattern — someone might genuinely say "you know" as their point. It works well for batch processing and tinkerers; for a one-off document, Method 1 is faster and catches more.

## Method 3 (the honest part): Whisper's silence hallucinations

Here's what no cleaner — this one or anyone's — can fix: **semantic hallucinations**. During long silences, music, or very quiet audio, Whisper sometimes invents fluent, plausible sentences that were never spoken. The famous examples:

- "Thank you for watching!" / "Thanks for watching!"
- "Subscribe to the channel." / "Please subscribe."
- "Let's begin." or random subtitles at the very start of silent files

They look like real words and pass every dedupe check; only a human catches them. Budget a read-through of any transcript that matters — especially the first and last 30 seconds (the most common hallucination zones) and anywhere you know there was silence, like after an intro jingle or between speakers.

To be clear about what this tool does and doesn't do: it removes mechanical junk — duplicates, tags, fillers, timestamps. It cannot tell that "Thank you for watching" was invented, only that a phrase appears. Treat cleaning as 90% of the work and a human skim as the final 10%. That split is true of every transcript tool on the market; anyone claiming otherwise is selling something.

## What Whisper leaves behind vs. what the cleaner removes

| Junk in Whisper output | Example | Removed by cleaner? |
|---|---|---|
| Duplicate lines at silences | "so we shipped it / so we shipped it / so we shipped it" | ✅ Yes |
| Hallucinated caption tags | `[Music]`, `[Applause]`, `[BLANK_AUDIO]` | ✅ Yes |
| Filler words | "um", "uh", "you know" | ✅ Yes |
| Timestamps / SRT-VTT scaffolding | `00:01:23,456 --> 00:01:27,120` | ✅ Yes |
| Invented sentences in silence | "Thank you for watching!", "Subscribe to the channel" | ❌ No — needs a human read-through |
| Misheard words / wrong names | "session" vs. "session" in context | ❌ No — fix during review |

## FAQ

**Why does Whisper repeat lines during silence?**
Whisper transcribes in ~30-second windows and, when it encounters silence near a window edge, tends to re-emit the previous phrase rather than output nothing — the model is trained to always produce text — so pauses yield duplicated consecutive lines. Deduplicating adjacent repeats removes them.

**Can I clean a Whisper transcript without uploading it?**
Yes. Client-side tools like [Transcript Cleaner](https://chenshican-ship-it.github.io/transcript-cleaner/) run entirely in your browser — no server, no upload, works offline after load. This matters most for Whisper users because Whisper audio is often sensitive: meetings, interviews, legal, medical, or unpublished content. You can confirm with the browser's Network tab that nothing leaves your machine.

**Does the tool fix Whisper's hallucinated phrases?**
No, and be wary of any tool that claims it does. Mechanical junk — duplicates, tags, fillers, timestamps — is removed automatically. Invented phrases like "Thank you for watching!" are grammatically valid text; only a human read-through (especially of the first and last 30 seconds and silent gaps) can catch them.

**Whisper .txt vs .srt vs .vtt — which should I clean?**
For readable prose, export or pick `.txt` — no timestamps to strip, though you still get duplicates, tags, and fillers. If you need timing info, `.srt`/`.vtt` work fine too; the cleaner strips cue numbers, timestamp lines, and duplicates from those formats automatically. Clean whichever format you already have — you don't need to re-export.

---

*Want the one-click version? [Transcript Cleaner](https://chenshican-ship-it.github.io/transcript-cleaner/) turns any Whisper export — `.txt`, `.srt`, `.vtt`, or pasted text — into clean paragraphs, free, 100% in your browser, with nothing uploaded.*