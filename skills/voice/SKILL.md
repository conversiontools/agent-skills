---
name: voice
description: Turn text, scripts and documents into natural speech, or transcribe recordings, with Voice by Conversion Tools. Use when the user wants narration, a voice-over, an audio version of a document, a podcast or YouTube script read aloud, or a transcript of an MP3, WAV or FLAC recording. 73 built-in voices in 22 languages, MP3 or WAV output; transcription in 54 languages.
compatibility: Works with the Conversion Tools MCP server bundled in this plugin (claude.ai, Cowork, Claude Code and other MCP clients) and with the ctio CLI when the agent has shell access.
metadata:
  author: conversiontools
  version: "1.1"
  website: https://voice.conversiontools.io
---

# Voice: text to speech and transcription

Two jobs, one account:

- **Text to speech:** narrate a text, a script, or a whole PDF, Word or Markdown file, in one of 73 built-in voices.
- **Speech to text:** transcribe an MP3, WAV or FLAC recording into a plain text file. 54 languages, detected automatically.

## How to run it

- **Shell available (Claude Code, Codex, terminals):** use the `ctio` CLI if it is installed (`ctio --version`). The `convert` skill covers signing in.
- **No shell (claude.ai, Cowork) or no ctio:** use the Conversion Tools MCP tools from this plugin: `convert_file` with a `converter`, the input (`url`, or `file_id` from `request_upload_url`, or base64 `file_content` for small files) and `options`. On claude.ai and in Cowork the user connects the plugin's connector once first: **Customize > Plugins > Conversion Tools > Connectors > Connect**.

The result is a download link valid for about 30 seconds. Fetch it right away; if it expired, call `get_download_url` with the task id. Never produce the audio or the transcript some other way and present it as the result.

## Text to speech

| Converter | Input |
|---|---|
| `convert.ai_text_to_mp3` (also `convert.ai_text_to_speech`) | Plain text |
| `convert.ai_pdf_to_mp3` (also `convert.ai_pdf_to_speech`) | PDF |
| `convert.ai_docx_to_mp3` (also `convert.ai_docx_to_speech`) | Word |
| `convert.ai_md_to_mp3` (also `convert.ai_md_to_speech`) | Markdown (fenced code blocks are skipped) |

Options:

- `voice_tts`: a built-in voice id.
- `output_tts`: `mp3` or `wav`. With ctio the output file name picks it.

**Language.** The voice sets the spoken language; there is no language option. The 73 built-in voices speak 22 languages: pick a voice whose language matches the text. If no built-in voice speaks the language of the text, tell the user so instead of narrating it with a voice of another language.

An unknown voice or format is an error that names the value, never a silent fallback.

**Choosing a voice.** List the voices before picking one: `ctio voice --format pretty` (every voice with its language), or `get_converter_info` with `convert.ai_text_to_mp3` over MCP (every `voice_tts` value with its label). Match the language first, then the style the user asked for.

```bash
# A script, narrated; the output name picks the format
ctio convert -t ai_text_to_speech script.txt narration.mp3 --option voice_tts=gb_jane_neutral

# A whole document
ctio convert -t ai_pdf_to_speech handbook.pdf handbook.wav --option voice_tts=fr_marie_neutral
```

Over MCP, the same job is one `convert_file` call: `converter` `convert.ai_text_to_mp3`, the text file as `file_content`, `file_id` or `url`, and `options` `{"voice_tts": "gb_jane_neutral", "output_tts": "mp3"}`.

**The audio.** Spoken-word loudness (about -16 LUFS), 24 kHz mono, ready to drop into a video or podcast without a loudness pass.

**Write for the ear before you convert.** The voice reads exactly what is on the page:

- Short sentences; one idea each.
- Spell out what should be said: "two thousand twenty-six", "per cent", "doctor", not codes or symbols the listener cannot see.
- Commas and full stops make the pauses. A paragraph break makes a longer one.
- Remove headings, footnote markers, URLs and table remnants that would be read aloud verbatim.

**Cost and length.** 10 AI credits per 1,000 characters. A free account gets 100 AI credits a month, about 10,000 characters, which is roughly 6 to 10 minutes of audio: voices narrate at about 1,000 to 1,600 characters a minute. For a long document, run one paragraph first to check the voice, then the whole file. If a conversion fails on a credit or plan limit, say so and point to https://conversiontools.io/pricing instead of retrying.

## Speech to text

| Converter | Input |
|---|---|
| `convert.ai_mp3_to_text` | MP3 |
| `convert.ai_wav_to_text` | WAV |
| `convert.ai_flac_to_text` | FLAC |

```bash
ctio convert -t ai_mp3_to_text interview.mp3 interview.txt
```

Over MCP: `convert_file` with `converter` `convert.ai_mp3_to_text` and the recording as `url` or `file_id` (upload with `request_upload_url` first; recordings are usually too big for `file_content`).

The result is a plain text file with the full transcript. For a video, extract the audio first with `convert.mp4_to_mp3`, then transcribe the MP3. Transcription costs 5 AI credits per minute of audio, so the free 100 credits a month cover about 20 minutes.

## Links

- [Voice by Conversion Tools](https://voice.conversiontools.io): the Voice product site
- [Text to speech converter](https://conversiontools.io/convert/ai-text-to-mp3)
- [ctio CLI docs](https://conversiontools.io/docs/ctio)
- [Pricing and AI credits](https://conversiontools.io/pricing)
