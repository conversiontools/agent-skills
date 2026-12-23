# Conversion Tools for Claude

Convert files between 140+ formats, pull data out of documents, transcribe recordings, and build custom converters, right inside Claude.

## What you can ask

- "Convert orders.xml to Excel."
- "Pull the invoice number, date and total out of invoice.pdf as JSON."
- "Transcribe interview.mp3 to text."
- "Convert every PNG in this folder to WebP."
- "Turn this supplier file into one row per line item, and keep the converter so I can run it again next month."

## What is in the plugin

| Skill | What it does |
|-------|--------------|
| `convert` | Documents, PDF, data formats, images, audio, video, e-books, subtitles, OCR, web pages, and custom converters |
| `parse` | Named fields from invoices, receipts, statements, forms and scans, as JSON, CSV or Excel |
| `transcribe` | MP3, WAV and FLAC recordings to text, in 54 languages |

The plugin connects Claude to the hosted Conversion Tools server at `mcp.conversiontools.io`. You sign in with your own Conversion Tools account. A free account includes 100 conversions a month.

## What the plugin runs, sends and saves

- **Runs:** on a machine that already has `ctio`, the Conversion Tools command-line tool, Claude checks its version, asks you once, and then uses it for conversions. Without `ctio`, or if you say no, Claude uses the hosted server. The plugin doesn't add software to your machine and doesn't sign in to `ctio` for you. More about it: [ctio](https://conversiontools.io/docs/ctio).
- **Sends:** the files, links and instructions you give it for a conversion go to Conversion Tools over HTTPS, under your account. AI-powered converters, document extraction and transcription read the content of the file with AI.
- **Saves:** results are saved where you ask for them. Custom converters and saved field lists stay in your Conversion Tools account so you can use them again.

It doesn't create audio, images or video with AI.

## If something doesn't work

- **No Conversion Tools tools on claude.ai or in Cowork:** open Customize > Plugins > Conversion Tools > Connectors and select Connect.
- **A message about a limit:** it is the limit of your plan. The [pricing page](https://conversiontools.io/pricing) lists every plan.
- **The download link expired:** ask Claude for a new link, the conversion doesn't have to run again.
- **Anything else:** [contact support](https://conversiontools.io/contact).

## Privacy

What is stored and for how long is in the [Privacy Policy](https://conversiontools.io/privacy-policy).

## License

MIT
