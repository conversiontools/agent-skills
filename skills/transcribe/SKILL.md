---
name: transcribe
description: Transcribe recordings to text (speech to text) with Conversion Tools. Use when the user wants a transcript of an MP3, WAV or FLAC file, or of the sound in a video - an interview, a meeting, a lecture, a podcast episode, a voice memo. 54 languages, detected automatically, plain text output.
compatibility: Works in Claude Code, Cowork and claude.ai through the Conversion Tools tools bundled in this plugin. With a shell, it uses the ctio command-line tool when that is already on the machine.
metadata:
  author: conversiontools
  version: "2.1"
  website: https://conversiontools.io
---

# Transcribe recordings to text

Turns an MP3, WAV or FLAC recording into a plain text file with the full transcript. 54 languages; the language is detected automatically. The recording is sent to Conversion Tools under the user's own account.

| Converter | Input |
|---|---|
| `convert.ai_mp3_to_text` | MP3 |
| `convert.ai_wav_to_text` | WAV |
| `convert.ai_flac_to_text` | FLAC |

## How to run it

The **convert** skill says when to use `ctio` and when to use the hosted tools, and what to ask the user first.

With `ctio`:

```bash
ctio convert -t ai_mp3_to_text interview.mp3 interview.txt
```

With the hosted tools: `convert_file` with `converter` `convert.ai_mp3_to_text` and the recording as `url` or `file_id`. Recordings are usually too big for `file_content`, so upload them with `request_upload_url` first.

The result is a download link valid for about 30 seconds. Fetch it right away; if it expired, or the conversion is still running, call `get_download_url` with the task id. Never write the transcript some other way and present it as the result.

## Recordings inside a video

Extract the sound first with `convert.mp4_to_mp3`, then transcribe the MP3.

## Cost

5 AI credits per minute of audio. A free account gets 100 AI credits a month, about 20 minutes. For a long recording, tell the user the cost before you start. If a conversion fails on a credit or plan limit, say so and point to <https://conversiontools.io/pricing> instead of trying again.
