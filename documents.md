# Document Pipeline

Turn a document — PDF, EPUB, DOCX, FB2, HTML, plain text — into an addressable
corpus of text chunks, then optionally run one prompt over every chunk.

Two stages, two independent decisions:

| Stage | Endpoint | What you get |
|---|---|---|
| **Extract** | `POST /v1/documents` | The document parsed, chunked, and readable at `/chunks` |
| **Process** | `POST /v1/documents/{doc_id}/process` | Your prompt run over every chunk, answers at `/results` |

Extract is useful on its own — most clients use it to feed their own pipeline.
Process exists so you don't have to move the corpus out to run an LLM over it.

Both are **asynchronous**: you get a `job_id` and poll. Nothing streams.

---

## Authentication

Every endpoint on this page requires an API key and a tier that permits the
document pipeline.

```
X-API-Key: iney_live_your_key
```

A tier without access gets `403 DOCUMENTS_REQUIRES_UPGRADE`. This check runs
**before** we look at whether the pipeline is even deployed here — an
unauthorised caller learns nothing about our deployment.

---

## 1. Getting a document in

A document arrives one of three ways. Set **exactly one** of `url`, `blob`,
`upload_id` — zero or two is `400 INVALID_REQUEST`.

| Your situation | Use | Why |
|---|---|---|
| The document is at a public URL | `url` | We fetch it. Nothing to upload |
| You hold the bytes, under 10 MB | `blob` | One request, base64 inside the JSON |
| You hold the bytes, over 10 MB | `upload_id` | Two-phase; see below |

### 1a. By URL

```bash
curl -X POST https://api.iney.io/v1/documents \
  -H "X-API-Key: iney_live_your_key" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://archive.example.org/book.epub",
    "options": {"chunk_profile": "processing"}
  }'
```

```json
{
  "job_id": "djob_7d1e4c8a9b2f3e6d",
  "status": "pending",
  "estimated_chunks": 64,
  "credits_reserved": 11.4
}
```

**There is no `doc_id` yet** — on the URL branch we haven't fetched the bytes,
so the document doesn't exist to be named. Poll the job; `doc_id` appears there.

A `url` on a domain blocked for your tier is refused at once with
`403 HARD_TARGET_BLOCKED` — the same check and answer as `/v1/scrape` — before
a job is created or anything is reserved.

### 1b. Inline blob

```bash
curl -X POST https://api.iney.io/v1/documents \
  -H "X-API-Key: iney_live_your_key" \
  -H "Content-Type: application/json" \
  -d '{
    "blob": {
      "content_base64": "JVBERi0xLjQK...",
      "mime": "application/pdf",
      "filename": "report.pdf"
    },
    "options": {"chunk_profile": "processing"}
  }'
```

```json
{
  "doc_id": "doc_9f2c4a1b8e3d5f7a2c6b0d94",
  "job_id": "djob_7d1e4c8a9b2f3e6d",
  "status": "pending",
  "estimated_chunks": 214,
  "credits_reserved": 26.4
}
```

The bytes are in hand, so `doc_id` is known synchronously.

**You do not supply a content hash.** The address of a blob is shared by every
tenant who uploads the same content, so the digest is computed by us from the
bytes we actually received.

**Send `filename` whenever you have it.** Markdown, plain text, HTML and FB2
have no magic bytes — they're routed by MIME or extension. A browser file input
defaults to `application/octet-stream`, and without a name those formats resolve
to `UNSUPPORTED_FORMAT`.

### 1c. Two-phase upload (large documents)

Over the 10 MB inline cap, send the raw bytes first. **Raw** — not multipart,
not base64, not JSON. A 200 MB book on the way to storage must not meet a parser.

```bash
curl -X POST https://api.iney.io/v1/uploads \
  -H "X-API-Key: iney_live_your_key" \
  -H "Content-Type: application/epub+zip" \
  -H "X-Document-Filename: book.epub" \
  --data-binary @book.epub
```

```json
{
  "upload_id": "9c3f7a12-4b8e-4d2f-9a61-0e5d7c3b8f04",
  "content_sha": "9a1c4e7b2d5f8036...",
  "byte_size": 68157440,
  "expires_at": "2026-08-21T10:00:00Z"
}
```

`201`, not `202`: the receipt exists and nothing is queued. **Nothing here is
charged and nothing here is a document yet** — the bill starts at
`POST /v1/documents`.

`content_sha` is output only, so you can verify end-to-end what we received.
You cannot supply it: a client who could name an address could write into a blob
another tenant's corpus points at.

Then claim the receipt:

```json
{
  "upload_id": "9c3f7a12-4b8e-4d2f-9a61-0e5d7c3b8f04",
  "options": {"chunk_profile": "processing"}
}
```

The answer is the blob branch's — `doc_id` synchronously, because the bytes are
already ours.

A receipt is claimable for **24 hours** by default. After that,
`410 UPLOAD_EXPIRED` — the bytes were here and are not any more. That's a
different status from `404 UPLOAD_NOT_FOUND` on purpose: re-uploading and
fixing a typo are different actions, and the status tells you which you need.

### Options

| Field | Values | Default | Meaning |
|---|---|---|---|
| `options.chunk_profile` | `processing`, `retrieval` | `processing` | Chunk size target. `processing` ≈ 2000 tokens, for LLM passes; `retrieval` ≈ 512, for embedding and search |
| `options.ocr` | — | off | Reserved. Scanned-document OCR arrives with Phase 3 |
| `metadata` | object, five known fields | — | What **you** say about the document. See below |

The profile is **part of the document's identity** — the same bytes chunked two
ways are two corpora, not one.

### `metadata` — your word beats ours

```json
{
  "metadata": {
    "title": "Мемуары",
    "author": "Иванов И.",
    "pub_date": "1950-01-01",
    "source_type": "book",
    "source_url": "https://archive.example.org/book.epub"
  }
}
```

Five fields, all optional, all strings. It is not a free-form bag — unknown keys
are ignored, not stored.

**Anything you set here outranks what we extract or guess.** For a blob upload
there is no URL and no heuristic worth trusting over the owner of the corpus.
This is the supported way to give a PDF a title, since we don't extract one.

These values are denormalised onto **every chunk** (`author`, `pub_date`,
`source_type`, `source_url`), so they travel with the text into your vector
store.

### Supported formats

| Format | MIME | Notes |
|---|---|---|
| PDF | `application/pdf` | Text layer only in Phase 1. A scanned PDF yields `EMPTY_CONTENT` |
| EPUB | `application/epub+zip` | |
| DOCX | `application/vnd.openxmlformats-officedocument.wordprocessingml.document` | |
| FB2 | `application/x-fictionbook+xml`, `application/fb2+xml` | |
| HTML | `text/html`, `application/xhtml+xml` | |
| Text / Markdown | `text/plain`, `text/markdown` | |

We sniff content first, then MIME, then extension — a wrong `mime` from a client
does not decide the outcome by itself.

`title` is extracted for EPUB, FB2, HTML and text. **Not for PDF** — there is no
reliable heuristic, so PDFs arrive untitled. Put your own in `metadata`.

---

## 2. Polling the job

```bash
curl https://api.iney.io/v1/jobs/djob_7d1e4c8a9b2f3e6d \
  -H "X-API-Key: iney_live_your_key"
```

```json
{
  "job_id": "djob_7d1e4c8a9b2f3e6d",
  "kind": "document_extract",
  "status": "running",
  "doc_id": "doc_9f2c4a1b8e3d5f7a2c6b0d94",
  "chunk_profile": "processing",
  "estimated_chunks": 214,
  "chunks_done": 96,
  "created_at": "2026-08-20T10:00:00Z",
  "updated_at": "2026-08-20T10:04:12Z"
}
```

`GET /v1/jobs/{job_id}` serves both stages. **Read `kind` and `status`, never
the id prefix** — the prefix is a convenience for humans reading logs, not a
contract.

### Status vocabulary

| `status` | Terminal | Meaning |
|---|---|---|
| `pending` | no | Accepted, not started |
| `running` | no | In progress |
| `done` | **yes** | Every chunk succeeded |
| `partial` | **yes** | Some chunks are dead and the rest are finished. This is an outcome, not a stage |
| `failed` | **yes** | The job produced nothing usable; `error_code` says why |

`partial` is terminal. Nothing further will happen to that job — do not keep
polling it waiting for `done`.

### Absent is not zero

This is the single most important rule for a typed client:

> A field that is **absent** means *zero or unknown — we have not measured it*.
> A field **present and zero** means *we measured it, and it is zero*.

`chunks_done`, `chunks_dead` and `credits_used` are omitted while a job is
pending. On a failed extract they are present and zero — that's a measured
statement that no chunks were produced and nothing was charged.

Decode them into nullable types (`*float64`, `Optional<number>`), not plain
zero-valued ones. A plain `float64` spells "not counted yet" and "counted, zero"
the same way.

### Failure

```json
{
  "job_id": "djob_7d1e4c8a9b2f3e6d",
  "kind": "document_extract",
  "status": "failed",
  "actual_chunks": 0,
  "credits_used": 0,
  "error_code": "UNSUPPORTED_FORMAT",
  "error": "extract failed: unsupported format"
}
```

**`error_code` is the contract. `error` is prose for a human.** Branch on the
code; never parse the prose. We reword prose without notice — the code is a
closed vocabulary and adding a value to it is a contract change we announce.

#### Extract failure codes

| `error_code` | What happened | Whose move |
|---|---|---|
| `UNSUPPORTED_FORMAT` | Nothing in the pipeline can read these bytes | Yours |
| `MALFORMED_DOCUMENT` | Format recognised, content broken | Yours |
| `EMPTY_CONTENT` | The parser ran and produced no text (e.g. a scanned PDF) | Yours |
| `DOCUMENT_TOO_LARGE` | Over a size, expansion, entry-count, chunk-count or time ceiling | Yours |
| `FETCH_REJECTED` | The source refused for good; retrying the same URL cannot help | Yours |
| `FETCH_UNAVAILABLE` | The source never came back after our retries | Retry later |
| `MAX_ATTEMPTS_EXCEEDED` | Attempts burnt with no cause recorded — "we gave up and don't know why" | Ours |
| `INTERNAL_ERROR` | Our defect | Ours |

A failed extract is **refunded in full**: `credits_used: 0`.

#### `error_details` — the machine-readable half of a size refusal

`DOCUMENT_TOO_LARGE` no longer means one thing. Since parse-time limits it
covers five different ceilings, so the number alone was ambiguous:

```json
{
  "error_code": "DOCUMENT_TOO_LARGE",
  "error": "documents: document exceeds entries limit of 8320 entries",
  "error_details": {
    "limit_dimension": "entries",
    "limit_value": 8320
  }
}
```

`limit_dimension` is a **value** from a closed vocabulary — `bytes`, `entries`,
`chunks`, `seconds` — not a key name. A new ceiling adds a value, never a key
your parser has to learn.

`limit_value` is the ceiling that applied **to this document**, which is not
always the number in our config: the archive-entries allowance is a function of
document size.

The field is **absent** — not empty — for every other code, for successful jobs,
and for jobs that failed before it existed. An empty object or a zero
`limit_value` would be a false statement.

**A `DOCUMENT_TOO_LARGE` without `error_details` is a real answer, not a bug.**
Not every size refusal names a dimension: a document that hit the read limit
while we were fetching it is refused by a path that carries no measurement to
report. Handle the absent case — `error_details` is optional on this code too,
and a client that assumes it is always there will break on the fetch path.

---

## 3. Reading the corpus

```bash
curl "https://api.iney.io/v1/documents/doc_9f2c4a1b8e3d5f7a2c6b0d94/chunks?limit=100" \
  -H "X-API-Key: iney_live_your_key"
```

```json
{
  "chunks": [
    {
      "chunk": "Текст фрагмента документа…",
      "chunk_sha": "214ed390450322b6c1b248eda92ea154cba5edda8940629dbf21d80af784de8d",
      "source_url": "https://archive.example.org/book.epub",
      "source_domain": "archive.example.org",
      "source_type": "book",
      "pub_date": "1950-01-01",
      "author": "Иванов И.",
      "doc_id": "doc_9f2c4a1b8e3d5f7a2c6b0d94",
      "chunk_idx": 106,
      "chunk_total": 214,
      "page": 12,
      "section": "Глава 3",
      "ocr_escalated": false,
      "status": "done",
      "corpus_version": "epub/4+chunk/2",
      "char_from": 2968,
      "char_to": 2994
    }
  ],
  "chunk_total": 214,
  "next_cursor": 107
}
```

Every chunk carries the document's provenance, so a consumer holding a single
chunk still knows what it's reading — that matters when chunks are fanned out
into a vector store and come back one at a time.

`corpus_version` names the parser and the chunker that produced this corpus. It
is fixed once the document is `ready` or `partial`. `(doc_id, chunk_idx)` is
stable while the document lives, but deleting a document and uploading the same
bytes again gives the same `doc_id` over today's parser and chunker. If you store
citations, store `corpus_version` next to them: a different value means the text
at that address may have changed. `null` means the version is unknown: the
document was parsed before this field existed, or the parser could not name
itself. Treat the value as an opaque string and compare it for equality.

`chunk_sha` is the hex SHA-256 of the UTF-8 bytes of `chunk`, exactly as sent.
Every chunk has it, dead and empty ones included. Store it next to a citation:
`corpus_version` tells you the text at an address *may* have changed, while a
different `chunk_sha` tells you it *did*.

`char_from` and `char_to` are where the chunk lies in the
[document text](#the-document-text): a half-open range `[char_from, char_to)`
counted in **Unicode code points**, not bytes and not UTF-16 units. The range
starts and ends on a non-space character. Its text equals `chunk` up to
whitespace: chunking rewrites the spaces and line breaks between words and
paragraphs, never the words. Ranges of consecutive chunks are in order and do
not overlap. Both are `null` when the address is unknown: the document was
extracted before 2026-11-08. The keys are always present.

### Paging

`next_cursor` is **the last `chunk_idx` on this page**, an integer rather than
an opaque string. Request the first page without one, then pass it back as
`?cursor=`. On the last page `next_cursor` is `null` — the key is always present,
so `null` is a positive statement that you're done, not a missing field.

Default page size 100, maximum 1000.

### Holes are permanent

`chunk_idx` is the index in the **original** corpus and keeps its holes forever.
A dead chunk does not renumber its neighbours. That's what makes
`(doc_id, chunk_idx)` a stable address you can store, and it's why
`chunk_idx` in `/results` addresses the same chunks `/chunks` does.

A chunk with `status: "dead"` carries `dead_reason`. Both are outside the
ratified shape deliberately: a corpus with a hole you can't see is a corpus
you'll silently mis-summarise.

### Listing your documents

```bash
curl "https://api.iney.io/v1/documents?limit=100" \
  -H "X-API-Key: iney_live_your_key"
```

```json
{
  "documents": [
    {
      "doc_id": "doc_9f2c4a1b8e3d5f7a2c6b0d94",
      "status": "ready",
      "chunk_profile": "processing",
      "chunk_total": 214,
      "title": "Название книги",
      "author": "Иванов И.",
      "pub_date": "1950-01-01",
      "source_url": "https://archive.example.org/book.epub",
      "source_type": "book",
      "mime": "application/epub+zip",
      "content_sha": "9f2c4a1b…",
      "created_at": "2026-10-24T12:00:00Z",
      "updated_at": "2026-10-24T12:03:11Z"
    }
  ],
  "total": 7,
  "next_cursor": "MjAyNi0xMC0yNFQxMjowMDowMC4xMjM0NTZafGRvY185ZjJj"
}
```

This is how you learn what we hold of yours without asking us: every document
of your tenant, newest first, plus `total` — the count under the same filter.
The table of contents is left out of the rows; `GET /v1/documents/{doc_id}`
carries it.

Paging follows the `/chunks` rules, with one difference: `next_cursor` here is
an **opaque string**, because the position is a pair (creation time, `doc_id`)
and you should never assemble one by hand. Pass it back as `?cursor=`; `null`
means you have everything. Default page size 100, maximum 1000. A cursor this
endpoint did not issue is `400 INVALID_REQUEST`, never a silent restart from
the first page.

`?status=` narrows both the rows and `total` to one of `extracting`, `ready`,
`partial`, `failed`; anything else is `400 INVALID_REQUEST`.

Deleted documents are not listed — the row is gone, not hidden.

### The document itself

```bash
curl https://api.iney.io/v1/documents/doc_9f2c4a1b8e3d5f7a2c6b0d94 \
  -H "X-API-Key: iney_live_your_key"
```

Returns `status`, `chunk_profile`, `chunk_total`, `title`, `author`, `pub_date`,
`mime`, `source_type`, a table of contents when the format has one,
`content_sha`, `corpus_version` (see [Chunks](#paging) above: `null` when
unknown), and `corpus_text_sha` with `corpus_text_runes` — the SHA-256 and the
length in code points of the [document text](#the-document-text). Both are
`null` when no text is stored.

`404 DOCUMENT_NOT_FOUND` covers both "no such id" and "someone else's id" —
scope, not existence. A 403 there would confirm the document exists.

`DELETE /v1/documents/{doc_id}` removes the document, its corpus and its text,
and releases any credits still reserved against it.

### The document text

```bash
curl https://api.iney.io/v1/documents/doc_9f2c4a1b8e3d5f7a2c6b0d94/text \
  -H "X-API-Key: iney_live_your_key"
```

Returns the text the corpus was cut from, as `text/plain; charset=utf-8`. This is
the string that `char_from` and `char_to` of the chunks address. It is the
document's extracted text, not the bytes you sent: paragraphs are separated by
one blank line, line endings are `\n`, a byte order mark and NUL bytes are
removed. Free.

Cut a chunk out by code points:

```python
text = resp.content.decode("utf-8")      # Python str indexes code points
quote = text[chunk["char_from"]:chunk["char_to"]]
```

```js
const cps = Array.from(await resp.text());  // JS strings index UTF-16 units
const quote = cps.slice(chunk.char_from, chunk.char_to).join("");
```

The `ETag` is `corpus_text_sha` in quotes. Send it back as `If-None-Match` and
an unchanged text answers `304` with no body. The text does not change once the
document is `ready`, `partial` or `failed`.

| Answer | When |
|---|---|
| `200` | The text is stored |
| `409 DOCUMENT_NOT_READY` | The document is still `extracting` and its text is not written yet. Poll the job |
| `404 CORPUS_TEXT_NOT_STORED` | The document was extracted before 2026-11-08, when texts were not kept. Delete it and upload it again to get the text and chunk addresses |
| `404 DOCUMENT_NOT_FOUND` | No such id, or someone else's id |

---

## 4. Running a prompt over the corpus

```bash
curl -X POST https://api.iney.io/v1/documents/doc_9f2c4a1b8e3d5f7a2c6b0d94/process \
  -H "X-API-Key: iney_live_your_key" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: my-run-2026-08-29-01" \
  -d '{
    "prompt_template": "Extract every factual claim from this text:\n\n{{chunk}}",
    "output_schema": {
      "type": "object",
      "properties": {
        "facts": {"type": "array", "items": {"type": "object"}},
        "topic": {"type": "string"}
      },
      "required": ["facts"]
    },
    "policy": {
      "ladder": ["cheap"],
      "max_attempts": 3,
      "provider_structured_output": true
    }
  }'
```

```json
{
  "job_id": "pjob_5c2a9f1e7b3d0a48",
  "doc_id": "doc_9f2c4a1b8e3d5f7a2c6b0d94",
  "status": "pending",
  "total_chunks": 211,
  "credits_reserved": 63.4
}
```

`total_chunks` is the **live** part of the corpus (211 of 214 here). Process
covers extract-done chunks only; dead ones are not resurrected and not charged.

### `prompt_template`

Your prompt, with `{{chunk}}` where the chunk text goes. We do not edit it —
what you write is what the model sees.

### `output_schema` — a filter, not an instruction

This is the one thing worth reading twice.

`output_schema` is a JSON Schema we validate the model's answer **against, after
the fact**. By default it is *not shown to the model*. A schema that says
"return an object with `facts` and `topic`" does not, by itself, make the model
return one — it makes us reject the answers that aren't one.

So: **describe the shape you want in `prompt_template` as well.** A schema that
contradicts the prompt costs you `max_attempts` paid generations and then a dead
chunk.

Setting `policy.provider_structured_output: true` additionally asks the serving
endpoint to constrain its own generation to the schema. That measurably improves
the hit rate — one client measured +20 percentage points at a 2% increase in
cost — but it is **not a guarantee**: not every gateway on a ladder supports the
field, and our validator remains the thing that decides `done`. Which chunks
actually got the constraint is reported per chunk as
`structured_output_applied`.

The flag **requires** `output_schema`. The pair is refused at accept
(`400 INVALID_REQUEST`) rather than quietly downgraded.

A schema that cannot compile is refused at accept too (`400 INVALID_SCHEMA`),
before any credits are reserved — otherwise it would kill every chunk half an
hour later.

### `policy`

| Field | Default | Meaning |
|---|---|---|
| `ladder` | deployment default | Ordered list of **public Iney aliases** (`cheap`, `standard`). We escalate to the next rung when a rung fails |
| `max_attempts` | 3 | Attempts per chunk across the whole ladder. Capped at 5 |
| `provider_structured_output` | `false` | See above. Requires `output_schema` |

**Ladder names are aliases, never providers.** Which model or gateway serves a
chunk is ours to route and changes without touching your contract — you don't
see it and you don't pay differently for it. Which aliases exist is a property
of the deployment; naming one that isn't there gets
`400 UNKNOWN_LADDER`, and the message lists what is available.

### `only_dead_of` — read again only what died

A `partial` run leaves some chunks `dead`. Name that run, and the new one covers
those chunks and nothing else:

```json
{
  "prompt_template": "…{{chunk}}…",
  "only_dead_of": "pjob_5c2a9f1e7b3d0a48",
  "policy": {"ladder": ["standard"]}
}
```

It is a **new run**: its own `job_id`, reservation and bill, with the prompt,
schema and ladder of this request, not of the earlier one. The earlier run does
not change. `chunk_idx` keeps the original numbering and `total_chunks` is the
size of the subset, so you merge the two result sets by `chunk_idx`.

Leave the field out to run over the whole document. Sent as `""` or `null` it is
`400 INVALID_REQUEST`, never a full run.

Chunks still `dead` afterwards are the `only_dead_of` of the next run: name the
newer job. Naming the same job twice with a new `Idempotency-Key` runs, and
bills, the same chunks again.

### Idempotency

Send `Idempotency-Key`. Replaying the same key with the **same** prompt, schema,
ladder, `max_attempts` and `only_dead_of` returns the original run. Replaying it with anything
different is `409 IDEMPOTENCY_CONFLICT` — never a silent replay of the earlier
run and never a second charge.

### Preconditions

| Status | Code | Meaning |
|---|---|---|
| 409 | `DOCUMENT_NOT_READY` | The corpus isn't built yet. Poll the extract job. The request is fine; the state isn't — wait rather than change anything |
| 409 | `EMPTY_CORPUS` | Every chunk died. There is nothing to run over, and accepting it would reserve credits for no work |
| 404 | `JOB_NOT_FOUND` | `only_dead_of` names no process job of yours over this document |
| 409 | `JOB_NOT_FINISHED` | The job in `only_dead_of` is still running. Poll it until `done` or `partial` |
| 409 | `NO_DEAD_CHUNKS` | The job in `only_dead_of` left no dead chunks. Nothing to run, nothing reserved |
| 503 | `PROCESS_NOT_CONFIGURED` | This deployment has no LLM ladder wired, or process isn't priced here. Nothing about your request is wrong |

---

## 5. Reading the results

```bash
curl "https://api.iney.io/v1/jobs/pjob_5c2a9f1e7b3d0a48/results" \
  -H "X-API-Key: iney_live_your_key"
```

```json
{
  "results": [
    {
      "chunk_idx": 6,
      "status": "done",
      "output": {"facts": [{"subject": "Иванов", "predicate": "родился", "object": "1901"}], "topic": "биография"},
      "ladder_step": "cheap",
      "attempts": 1,
      "structured_output_applied": true
    },
    {
      "chunk_idx": 8,
      "status": "dead",
      "error": "output_not_json: output is not valid JSON: unexpected EOF",
      "error_code": "OUTPUT_NOT_JSON",
      "ladder_step": "cheap",
      "attempts": 3,
      "structured_output_applied": false
    }
  ],
  "next_cursor": 7
}
```

`output` is inline, paged 20 at a time, same cursor rule as `/chunks`. Twenty is
also the **maximum** — a larger `limit` is silently reduced, because every row is
an object read out of storage and a big page is a fan-out of reads on one
request.
`chunk_idx` is the original corpus index, so results and chunks address the same
things.

`structured_output_applied` reports what the endpoint that served **this chunk**
was actually asked to do — per chunk, because one ladder alias resolves to a
pool. The key is **absent** while a chunk has had no attempt at all; that's a
third state, not a `false`.

### Per-chunk failure codes

| `error_code` | What happened | Whose move |
|---|---|---|
| `OUTPUT_NOT_JSON` | The answer didn't parse as JSON — your schema was never consulted | Ours: a reasoning preamble, a truncation, an error page |
| `SCHEMA_VALIDATION` | The answer parsed, and **your** `output_schema` rejected it | Yours: fix the schema or the prompt |
| `EMPTY_OUTPUT` | The model answered with nothing | Ours |
| `LLM_UNAVAILABLE` | The rung was unreachable or refused | Ours |
| `INTERNAL_ERROR` | Our defect, or an unclassified cause | Ours |

Both failure branches burn an attempt and drop the chunk to `dead` after the
ladder is exhausted. They differ in name and in who should look at it.

The `output_not_json:` / `schema_validation:` prefixes in `error` are reading
convenience, not API. Branch on `error_code`.

### A chunk waiting for a route

If the router has nobody to send a chunk to, because every gateway behind the
rung is out of rotation, the chunk **waits** instead of failing:

- it stays `running`, and `attempts` doesn't grow;
- `error` starts with `ladder unroutable`, and `error_code` is empty, because a
  wait is not a verdict on the chunk;
- we retry every 30–90 seconds and don't escalate to the next rung;
- waiting costs nothing.

The wait ends when a route comes back, or once the job is **6 hours old, counted
from its creation**. After that, chunks with no route spend attempts as usual and
end `dead` with `LLM_UNAVAILABLE`, so a job never stays `running` for ever.

A gateway that we reach and that fails is an ordinary failed attempt. During a
long outage our retries can reach a gateway that is still failing, so `attempts`
can grow and some chunks can die before the 6 hours are up.

### What `done` means

`done` on a process job means every chunk answered — and, when `output_schema`
was set, that every answer validates against it.

It does **not** mean the model was right. `done` is "passed your schema", not
"the content is correct".

---

## 6. What you are charged

We publish the **shape** of the bill rather than fixed numbers: prices live in
deployment policy and a hardcoded figure in a doc goes stale silently. Your
actual numbers are in `credits_reserved` on accept and `credits_used` on the
finished job.

| Event | Charged |
|---|---|
| `POST /v1/uploads` | Nothing. A receipt is not a document |
| Extract, succeeded | A flat fee (fetch + hash + storage) plus a per-live-chunk fee |
| Extract, parse-cache hit | The flat fee only — the bytes were fetched, nothing was parsed |
| Extract, failed | **Nothing.** Full refund |
| Extract, dead chunks | Not charged — you can't use them |
| Process | Per 1000 tokens actually spent on the ladder, times the alias's multiplier |
| Process, dead chunks | **Not charged**, even though the provider was paid for the attempts |
| `DELETE` a document mid-flight | Reservation released in full |

### `credits_reserved` is an estimate, not a ceiling

On accept we reserve an estimate. It is a **density guess from the format**, not
a measurement — on the URL branch, before we've fetched anything, it's a
constant.

If the real run costs more, we take a **second reservation** for the difference
and bill the true amount. The estimate does not cap the bill.

Two consequences:

1. **Don't budget from `credits_reserved`.** A 65 MB EPUB whose accept-time
   estimate was 214 chunks parsed into 1893.
2. A run that produced results we couldn't fully charge for reports
   `credits_shortfall` on the job. You keep the results.

### The two 402s are different

| Code | Meaning | Fix |
|---|---|---|
| `QUOTA_EXCEEDED` | Your daily request quota is spent. `details.quota_reset_at` says when the door reopens | Wait |
| `INSUFFICIENT_CREDITS` | The ledger refused the reservation | Top up |

Waiting fixes one; it will never fix the other.

---

## 7. Error envelope

Every synchronous refusal on these endpoints has one shape:

```json
{
  "error": {
    "code": "DOCUMENT_TOO_LARGE",
    "message": "document exceeds the inline request size limit",
    "hint": "Send it to POST /v1/uploads instead — that path has no inline cap",
    "details": {"max_inline_bytes": 10485760}
  },
  "meta": {
    "request_id": "req_0123456789abcdef0123456789abcdef",
    "edge": "zrh1"
  }
}
```

`code` is the contract. `message` and `hint` are for humans. `details` is
present only when a refusal carries a number, and its keys depend on the code.

Quote `meta.request_id` when you report a problem.

### Status codes

| Status | Code | Endpoint | Meaning |
|---|---|---|---|
| 400 | `INVALID_REQUEST` | documents, process | Malformed body, unknown `chunk_profile`, both `url` and `blob`, neither |
| 400 | `INVALID_SCHEMA` | process | `output_schema` doesn't compile |
| 400 | `UNKNOWN_LADDER` | process | No such alias on this deployment |
| 401 | `UNAUTHORIZED` | any | No key at all |
| 401 | `INVALID_API_KEY` | any | Malformed, or no such key — the same answer for both, deliberately |
| 402 | `QUOTA_EXCEEDED` | any | Daily quota spent |
| 402 | `INSUFFICIENT_CREDITS` | documents, process | Ledger refused the reservation |
| 403 | `API_KEY_DISABLED` | any | This credential was switched off; another key works |
| 403 | `ACCOUNT_DISABLED` | any | The owner was switched off; no key works |
| 403 | `API_KEY_EXPIRED` | any | Genuine key, past its expiry |
| 403 | `DOCUMENTS_REQUIRES_UPGRADE` | documents | Tier gate |
| 403 | `HARD_TARGET_BLOCKED` | documents | `url` is on a domain blocked for your tier |
| 404 | `DOCUMENT_NOT_FOUND` | documents | No such document **for you** |
| 404 | `CORPUS_TEXT_NOT_STORED` | text | The document was extracted before its text was kept; delete and upload again |
| 404 | `JOB_NOT_FOUND` | jobs | No such job **for you** |
| 404 | `UPLOAD_NOT_FOUND` | documents | No such receipt **for you** |
| 409 | `DOCUMENT_NOT_READY` | process, text | Corpus or text not built yet |
| 409 | `EMPTY_CORPUS` | process | Nothing to run over |
| 409 | `IDEMPOTENCY_CONFLICT` | process | Same key, different request |
| 410 | `UPLOAD_EXPIRED` | documents | The receipt outlived its TTL |
| 413 | `DOCUMENT_TOO_LARGE` | documents, uploads | Over the inline cap or your tier's cap; `details` says which |
| 500 | `INTERNAL_ERROR` | any | Our defect. Nothing about our internals leaks into the message |
| 503 | `DOCUMENTS_NOT_CONFIGURED` | documents | Pipeline not deployed here |
| 503 | `PROCESS_NOT_CONFIGURED` | process | No ladder or no price here |
| 503 | `URL_INPUT_UNAVAILABLE` | documents | No fetcher wired here |

The three "not found for you" codes are the same answer whether the id is a typo
or belongs to another tenant. A 403 would confirm the thing exists.

---

## Reference: what the fields mean

### `POST /v1/documents` request

| Field | Type | Required | Notes |
|---|---|---|---|
| `url` | string | one of three | Public URL we fetch |
| `blob.content_base64` | string | one of three | Under 10 MB decoded |
| `blob.mime` | string | with blob | Verified against content, not trusted |
| `blob.filename` | string | with blob | Decides format for MIME-less types |
| `upload_id` | string | one of three | Receipt from `POST /v1/uploads` |
| `options.chunk_profile` | string | no | `processing` (default) or `retrieval` |
| `metadata` | object | no | `title`, `author`, `pub_date`, `source_type`, `source_url` — outrank what we extract |

### Job fields

| Field | Present when | Notes |
|---|---|---|
| `kind` | always | `document_extract` or `document_process` |
| `status` | always | See vocabulary above |
| `doc_id` | once known | Absent on a URL job until the fetch succeeds |
| `estimated_chunks` | extract | The guess made at accept |
| `actual_chunks` | once counted | Nullable: distinguishes "zero" from "not counted" |
| `chunks_done` / `chunks_dead` | once nonzero-or-measured | Absent means not measured |
| `total_chunks` | process | Live chunks the run covers |
| `ladder` | process | The aliases you asked for |
| `credits_used` | terminal | Nullable |
| `credits_shortfall` | process, when it happened | Results we produced but couldn't fully bill |
| `error_code` / `error` | terminal failure | Code is contract, prose is not |
| `error_details` | some `DOCUMENT_TOO_LARGE`, never another code | `{limit_dimension, limit_value}`. Optional even on that code — see above |

---

## Related

- [Getting Started](quickstart.md) — your first request against the API
- [Tiers](tiers.md) — what each tier permits, including access to this pipeline
- [Discover](discover.md) — structured extraction from web pages
