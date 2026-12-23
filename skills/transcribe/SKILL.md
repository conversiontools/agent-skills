---
name: transcribe
description: Transcribe recordings to text (speech to text) with Conversion Tools. Use when the user wants a transcript of an MP3, WAV or FLAC file, or of the sound in a video - an interview, a meeting, a lecture, a podcast episode, a voice memo. 54 languages, detected automatically, plain text output.
compatibility: Works with the Conversion Tools MCP server bundled in this plugin (claude.ai, Cowork, Claude Code and other MCP clients) and with the ctio CLI when the agent has shell access.
metadata:
  author: conversiontools
  version: "2.0"
  website: https://conversiontools.io
---

# Transcribe recordings to text

Turns an MP3, WAV or FLAC recording into a plain text file with the full transcript. 54 languages; the language is detected automatically.

| Converter | Input |
|---|---|
| `convert.ai_mp3_to_text` | MP3 |
| `convert.ai_wav_to_text` | WAV |
| `convert.ai_flac_to_text` | FLAC |

## How to run it

- **Shell available (Claude Code, Codex, terminals):** use the `ctio` CLI if it is installed (`ctio --version`). The `convert` skill covers signing in.
- **No shell (claude.ai, Cowork) or no ctio:** use the Conversion Tools MCP tools from this plugin. On claude.ai and in Cowork the user connects the plugin's connector once first: **Customize > Plugins > Conversion Tools > Connectors > Connect**.

```bash
ctio convert -t ai_mp3_to_text interview.mp3 interview.txt
```

Over MCP: `convert_file` with `converter` `convert.ai_mp3_to_text` and the recording as `url` or `file_id` (upload with `request_upload_url` first; recordings are usually too big for `file_content`).

The result is a download link valid for about 30 seconds. Fetch it right away; if it expired, or the task is still running, call `get_download_url` with the task id. Never write the transcript some other way and present it as the result.

## Recordings inside a video

Extract the sound first with `convert.mp4_to_mp3`, then transcribe the MP3.

## Cost

5 AI credits per minute of audio. A free account gets 100 AI credits a month, about 20 minutes. For a long recording, tell the user the cost before you start. If a conversion fails on a credit or plan limit, say so and point to https://conversiontools.io/pricing instead of retrying.

## Links

- [MP3 to text converter](https://conversiontools.io/convert/ai-mp3-to-text)
- [ctio CLI docs](https://conversiontools.io/docs/ctio)
- [Pricing and AI credits](https://conversiontools.io/pricing)
