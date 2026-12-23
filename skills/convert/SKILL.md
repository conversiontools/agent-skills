---
name: convert
description: Convert files between 140+ formats with Conversion Tools, using the `ctio` command-line tool when it is already on the machine and the plugin's hosted tools everywhere else. Covers documents (Word, PDF, Excel, PowerPoint), data formats (JSON, CSV, XML, YAML, Parquet), images (PNG, JPG, WebP, AVIF, HEIC, JXL, SVG), audio (MP3, WAV, FLAC), video (MOV, MKV, AVI to MP4), e-books (EPUB, MOBI, AZW), OCR text extraction, AI-powered data extraction, subtitles (SRT, VTT, ASS), and website screenshots. Also builds a reusable custom converter from a plain-language description when no standard one fits.
compatibility: Works in Claude Code, Cowork and claude.ai through the Conversion Tools tools bundled in this plugin. With a shell, it uses the ctio command-line tool when that is already on the machine.
metadata:
  author: conversiontools
  version: "2.0"
  website: https://conversiontools.io
---

# Convert files with Conversion Tools

Conversion Tools converts files between 140+ formats. The files the user chooses are sent to Conversion Tools under the user's own account, converted there, and the result comes back. Send only the files the user asked to convert.

## Choose how to run it

There are two ways, and both reach the same converters.

1. **The `ctio` command-line tool**, preferred when there is a shell and `ctio` is already on the machine. It streams files of any size, works in pipes, and saves the result straight to disk.
2. **The hosted tools in this plugin** (`conversiontools:` prefix), everywhere else: claude.ai, Cowork, or a machine without `ctio`.

With a shell, check for `ctio` first:

```bash
ctio --version
```

- **It prints a version.** Before the first `ctio` conversion in a conversation, ask the user once: "This uses the `ctio` command-line tool on this machine. It sends the files you choose to Conversion Tools, under your account. OK to use it?" If the user already asked for `ctio` by name, that is the yes. If they say no, use the hosted tools.
- **The command isn't found.** Use the hosted tools. Don't add `ctio` or any other software to the machine.
- **`ctio` stops with `No API token found`, `Not authorized` or `Authentication failed`.** It has no valid sign-in on this machine. Tell the user so in one line and use the hosted tools instead. Don't ask for a token or a key, and don't sign in for the user.

## Convert with ctio

```bash
# File to file
ctio convert -t json_to_excel data.json out.xlsx

# stdin to file
cat data.json | ctio convert -t json_to_excel - out.xlsx

# File to stdout (status goes to stderr, so the pipe stays clean)
ctio convert -t pdf_to_text invoice.pdf - | grep -i total

# A web page as the input
ctio convert -t website_to_pdf --url https://example.com out.pdf

# Conversion options (repeatable)
ctio convert -t excel_to_xml in.xlsx out.xml --option header=yes --option show_columns=no
```

Find a converter and its options:

```bash
ctio list --from pdf --to excel --format pretty
ctio list --ai --format pretty --detail
ctio describe xml_to_csv --format pretty
```

Look at earlier conversions:

```bash
ctio task <task_id> --format pretty
ctio task <task_id> --wait --download out.xlsx
ctio task list --status ERROR --limit 10
```

The `-t` flag takes the same type names as the hosted `convert_file` tool, with or without the `convert.` prefix.

When an option is ignored or an unsupported value is replaced with the default, `ctio` prints a `warning:` line and the conversion still runs. A warning means the result is not what was asked for: fix the option and run it again instead of handing over the output.

## Convert with the hosted tools

**On claude.ai and in Cowork** each person connects the plugin once: **Customize > Plugins > Conversion Tools > Connectors > Connect**, then signs in with their Conversion Tools account. If no `conversiontools` tools are available in such a session, tell the user exactly that, so they can connect it.

### `conversiontools:convert_file`

The converter is chosen from the file extensions of `input_path` (or `url`) and `output_path`, or set with `converter`.

Give the input as exactly one of:

- `url`: a public link to the file or web page, nothing to upload first
- `file_id`: from `conversiontools:request_upload_url`, any size
- `file_content`: base64 of the file, 5 MB at most (it costs context, so prefer an upload for anything but tiny files)

Other parameters:

- `input_path`: name of the input file, such as `orders.xml`; it gives the input format
- `output_path`: name of the result, such as `orders.xlsx`; it gives the output format
- `converter`: a converter type such as `convert.pdf_to_excel`
- `options`: converter options; unsupported ones come back as `warnings`

The result has a `download_url` valid for about 30 seconds, so download it right away. If `status` is `running` (long conversions such as video), call `conversiontools:get_download_url` with the `task_id` until it completes. Don't start the same conversion again, and never recreate the output yourself.

### Files already online

```
conversiontools:convert_file({ url: "https://example.com/report.xml", output_path: "report.xlsx" })
```

### Local files

1. Call `conversiontools:request_upload_url` with the `filename`. It returns an `upload_url` and a `file_id`.
2. Within 5 minutes, upload the file with a PUT to that `upload_url`, which is always `https://api.conversiontools.io/v1/upload-sessions/SESSION_ID`: `curl -X PUT --upload-file ./orders.xml https://api.conversiontools.io/v1/upload-sessions/SESSION_ID`
3. Call `conversiontools:convert_file` with the `file_id`, `input_path` and `output_path`.
4. Download the result from the returned `download_url`.

### Other tools

- `conversiontools:get_download_url`: progress of a running conversion, or a fresh link when the first one expired (`task_id`)
- `conversiontools:list_converters`: browse converters by `category`, `input_format` or `output_format`
- `conversiontools:find_converter`: the converter for an `input_format` and `output_format` pair
- `conversiontools:get_converter_info`: every option of one `converter`
- `conversiontools:auth_status`: which account is signed in

When unsure whether a conversion exists, look it up instead of guessing:

```
conversiontools:list_converters({ input_format: "pdf" })
conversiontools:find_converter({ input_format: "xlsx", output_format: "parquet" })
conversiontools:get_converter_info({ converter: "convert.csv_to_parquet" })
```

## Many files at once

Put the files in one ZIP, 7z, XZ or RAR archive and convert the archive with the same converter. The result is one ZIP with every converted file. This works with `ctio` and with the hosted tools. Recordings to transcribe go one at a time.

## Build a custom converter

When no standard converter fits (a special output shape, several steps, an unusual file), Conversion Tools can build one from a plain-language description. The converter stays in the user's account, so it can run again on new files here, on the web or with `ctio`. For anything a standard converter covers, use that instead.

Building uses the hosted tools:

1. `conversiontools:studio_list_converters`: look here first, the user may already have the right converter.
2. `conversiontools:studio_create_converter`: create one with the input file attached.
3. `conversiontools:studio_chat`: describe the result, for example "turn this CSV into JSON, one object per invoice with a nested list of line items". When it comes back with a question, put the question to the user and send their answer.
4. `conversiontools:studio_run`: run it on the attached file, then check `conversiontools:studio_run_status` until it is `SUCCESS` or `ERROR`.
5. `conversiontools:studio_download_result`: get the result, and check that it matches the request before handing it over.

To run an existing converter on a new file, attach the file with `conversiontools:studio_attach_file`, wait until `conversiontools:studio_get_converter` shows it is idle, then run it as above.

`ctio` does the same in one command for converters that already exist:

```bash
ctio studio list
ctio studio run <converter_id> invoice-april.csv out.json
ctio studio download <converter_id> out.json
```

Building is free. Runs count toward the user's plan.

## What it converts

- **Office documents**: Word, PowerPoint, Excel and ODS to and from PDF, HTML, CSV, JSON, XML
- **PDF**: to and from Word, Excel, CSV, HTML, text, JPG, PNG, SVG, TIFF; OXPS and XPS
- **Data**: JSON, CSV, XML, YAML, JSONL, Parquet, BSON and Excel, with validators and formatters
- **Web feeds**: RSS and sitemaps to CSV and Excel
- **Images**: PNG, JPG, WebP, AVIF, HEIC, JXL, SVG, BMP, TIFF, GIF; EXIF removal
- **E-books**: EPUB, MOBI, AZW, AZW3, FB2, FBZ, PDF
- **Audio**: MP3, WAV, FLAC
- **Video**: MP4, MOV, MKV, AVI to MP4, and the sound of a video to MP3
- **Subtitles**: SRT, VTT, ASS, CSV, Excel, text
- **Markdown**: to and from PDF, Word, HTML, EPUB, LaTeX, text
- **Web pages**: to PDF, JPG, PNG, Word, CSV; HTML tables to CSV
- **OCR**: text from JPG, PNG and scanned PDFs, as text or a searchable PDF

### AI-powered converters

Use these when a standard converter gives a poor result, or when the input is messy or scanned.

| Type | What it does |
|---|---|
| `convert.ai_pdf_to_json` | Structured data from a PDF as JSON: invoices, receipts, forms, statements |
| `convert.ai_pdf_to_csv` | The same as CSV rows |
| `convert.ai_pdf_to_excel` | The same as an Excel workbook, tables kept apart |
| `convert.ai_pdf_to_markdown` | PDF to Markdown with headings, lists and tables |
| `convert.ai_jpg_to_json`, `convert.ai_png_to_json` | Structured data from a photo or screenshot |
| `convert.ai_translate_srt` | Translate SRT subtitles and keep the timestamps. The `language` option takes a code such as `es_MX`, `pt_BR` or `fr_CA`, not a name; `get_converter_info` lists every code |

To pull out only the fields the user names, see the **parse** skill. For speech to text, see the **transcribe** skill.

## Limits

A free account gets 100 conversions a month, 10 a day. When a conversion fails on a file-size, credit or monthly limit, that is the user's plan limit: say so and point to <https://conversiontools.io/pricing> instead of trying again.
