---
name: parse
description: Pull named fields out of documents (invoices, receipts, purchase orders, bills of lading, bank statements, contracts, forms, scans, photos of paper) as structured JSON, CSV or Excel with Parse by Conversion Tools. Use when the user wants specific data from a PDF or a photo, the same fields from many documents, or a saved field list to reuse.
compatibility: Works in Claude Code, Cowork and claude.ai through the parse_* tools bundled in this plugin. With a shell, it can use the ctio command-line tool when that is already on the machine.
metadata:
  author: conversiontools
  version: "2.0"
  website: https://parse.conversiontools.io
---

# Pull data out of documents with Parse

Describe the fields, send a PDF, scan or photo, and get those fields back with their values. The same field list works across suppliers, form versions and scan quality. The document is sent to Conversion Tools under the user's own account.

## The hosted tools

| Tool | What it does |
|------|--------------|
| `parse_extract` | Submit a document. Returns an extraction id and a `status`, not the data. |
| `parse_extraction_status` | Check one extraction. Returns the data once `status` is `completed`. |
| `parse_list_schemas` | List the field lists saved in the account. |
| `parse_create_schema` | Save a field list to reuse. |
| `parse_export` | Turn a finished extraction into CSV or Excel. |
| `parse_usage` | Pages used, pages left, reset date. |

On claude.ai and in Cowork the user connects the plugin once first: **Customize > Plugins > Conversion Tools > Connectors > Connect**.

## Steps

1. Look at `parse_list_schemas` first. A saved field list keeps results the same between documents.
2. Get the document in: `request_upload_url`, upload the file as the **convert** skill describes, and pass the `file_id` to `parse_extract`. A tiny file can go as base64 `file_content`.
3. Say which fields: `schema_id` for a saved list, `fields` for a one-off list, or neither to let Parse choose the fields.
4. Call `parse_extraction_status` every 2 to 3 seconds until `status` is `completed` or `failed`. A long document can take a minute or more. Decide by `status`, never by how long the call took.
5. Offer `parse_export` when the user wants a spreadsheet. Exports are free.

## Good field lists

```json
[
  { "name": "invoice_number", "type": "string", "required": true,
    "description": "Supplier invoice reference, usually top right",
    "aliases": ["Invoice No", "Rechnungsnummer"] },
  { "name": "invoice_date", "type": "date", "required": true },
  { "name": "total_amount", "type": "number", "description": "Total including tax" },
  { "name": "line_items", "type": "array", "items": "object",
    "fields": [
      { "name": "description", "type": "string" },
      { "name": "quantity", "type": "number" },
      { "name": "amount", "type": "number" }
    ] }
]
```

- `name` is snake_case and starts with a letter.
- `type` is `string`, `number`, `date`, `boolean`, `array` or `object`. An `array` needs `items`; an `object`, or an `array` of `object`, needs a nested `fields` list.
- `description` helps accuracy the most. "Total including tax, bottom right, may be labelled Amount Due" beats `total` alone. `aliases` holds the other labels a document may use.
- Limits: 50 fields per level, 200 in total, 4 levels deep.

## Check the result

- `validation` is `passed`, `partial` (usable, read the warnings), `failed` (required fields missing or of the wrong type) or `unvalidated` (no field list was given). Show the user `partial` and `failed` results before they rely on them.
- A failed extraction costs nothing. The same document with the same fields fails the same way, so change the fields or the input before trying again.
- One page is billed per document page. The same document with the same fields comes from storage and costs no pages.
- When the monthly pages are used up, say so and point to <https://parse.conversiontools.io/pricing>.

## With ctio

When the **convert** skill's check finds `ctio` on the machine and the user agreed to use it, one command does the whole job and waits for the result:

```bash
ctio parse invoice.pdf --schema fields.json -o out.json   # only the fields in the list
ctio parse invoice.pdf --schema-id <schema_id>            # a saved field list
ctio parse --id <extraction_id>                           # an earlier extraction
```

Exit code 0 means the data is there. If it stops with `No Parse API key found`, use the hosted tools above and don't ask the user for a key.

To call Parse from their own application, the user finds the API documentation at <https://parse.conversiontools.io/docs>.
