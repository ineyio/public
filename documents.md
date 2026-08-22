# Document Pipeline

Turn documents — PDF, DOCX, EPUB, FB2, HTML, Markdown, plain text — into clean, ordered text chunks with provenance metadata. Built for AI agents: async job model, deterministic IDs, content-hash dedup, cursor pagination, machine-readable error codes.

**Availability:** gated per tier. Tiers without document processing get `403 DOCUMENTS_REQUIRES_UPGRADE`. All endpoints require an API key (`X-API-Key`); there is no anonymous access.

## The flow in one screen

```
1. Submit           POST /v1/documents  (url | inline blob | upload_id)
                    → 202 {job_id, doc_id?, status: "extracting", credits_reserved}
                    → 200 {doc_id, credits_used: 0}   ← already extracted (dedup)

2. Poll             GET /v1/jobs/{job_id}
                    until status ∈ done | partial | failed

3. Read             GET /v1/documents/{doc_id}            — document metadata
                    GET /v1/documents/{doc_id}/chunks     — paged chunks
```

No webhooks — polling only. Poll every 1–5 seconds; retries on transient failures happen server-side and are invisible to you (the job just stays `running`).

## Submitting a document

`POST /v1/documents` accepts **exactly one** source:

```json
{
  "url": "https://example.com/paper.pdf",

  "blob": {"content_base64": "...", "mime": "application/pdf", "filename": "paper.pdf"},

  "upload_id": "8f14e45f-...",

  "options": {"chunk_profile": "processing", "ocr": "auto"},
  "metadata": {"title": "...", "author": "...", "pub_date": "2021-06-01",
               "source_type": "paper", "source_url": "https://..."}
}
```

| Source | Limit | When to use |
|--------|-------|-------------|
| `url` | 10 MB fetched content | Document is on the web. Fetched server-side over plain HTTP (no browser rendering). Oversized bodies are refused, never truncated |
| `blob` | 10 MB decoded | You already hold the bytes and they're small. Base64 inflates the JSON body ~1.33× |
| `upload_id` | Tier limit (up to 200 MB) | Large files. Two-step: upload raw bytes first, then reference the receipt |

### Options

| Field | Values | Default | Meaning |
|-------|--------|---------|---------|
| `options.chunk_profile` | `processing` \| `retrieval` | `processing` | `processing` = large chunks (~2000 tokens) for LLM reading; `retrieval` = small chunks (~512 tokens) matching vector-search granularity. Unknown values are rejected, never silently defaulted |
| `options.ocr` | `auto` \| `force` \| `off` | `auto` | Reserved; OCR is not active yet |

### Client metadata

Your `metadata` values always outrank what the extractor finds in the file. `pub_date` accepts `YYYY-MM-DD`, `YYYY-MM`, `YYYY`, or RFC3339. `source_type` must be one of `book`, `article`, `paper`, `encyclopedia`, `aggregate`, `unknown` — invalid values are dropped silently. When you don't set them, Iney infers: EPUB/FB2 ⇒ `book`; large or academic-looking PDFs ⇒ `book`/`paper`; HTML pub_date comes only from explicit markup (JSON-LD `datePublished`, `article:published_time`, `<meta name="date">`) — never guessed from page text.

### Idempotency

Pass an `Idempotency-Key` header to make the submit safe to retry: a replay returns the original job without reserving credits twice.

## Uploading large files

`POST /v1/uploads` takes the **raw document bytes as the request body** — not multipart, not JSON:

```bash
curl -X POST https://api.iney.io/v1/uploads \
  -H "X-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/pdf" \
  -H "X-Document-Filename: report.pdf" \
  --data-binary @report.pdf
```

```json
{
  "upload_id": "8f14e45f-...",
  "content_sha": "b5bb9d80...",
  "byte_size": 48211234,
  "expires_at": "2026-08-23T10:00:00Z"
}
```

- `Content-Type` and `X-Document-Filename` (or `?filename=`) are the format hints. **Set the filename for `.txt`, `.md`, `.html`, `.fb2`** — these have no magic bytes, so without a hint detection may fail. PDF/EPUB/DOCX are also detected by content sniffing, which wins over a wrong MIME.
- The receipt is reusable until `expires_at` and is claimed by `POST /v1/documents {"upload_id": ...}`.

## Supported formats

| Format | Extensions | MIME |
|--------|-----------|------|
| PDF | `.pdf` | `application/pdf` |
| DOCX | `.docx` | `application/vnd.openxmlformats-officedocument.wordprocessingml.document` |
| EPUB | `.epub` | `application/epub+zip` |
| FB2 | `.fb2` | `application/x-fictionbook+xml`, `application/fb2+xml` |
| HTML | `.html` `.htm` `.xhtml` | `text/html`, `application/xhtml+xml` |
| Markdown | `.md` `.markdown` | `text/markdown`, `text/x-markdown` |
| Plain text | `.txt` `.text` | `text/plain` |

Unsupported input fails the job with `error_code: UNSUPPORTED_FORMAT`.

## Polling the job

`GET /v1/jobs/{job_id}`:

```json
{
  "job_id": "djob_a1b2c3d4e5f60718",
  "kind": "document_extract",
  "status": "done",
  "doc_id": "doc_9f8e7d6c5b4a39281706f5e4",
  "chunk_profile": "processing",
  "estimated_chunks": 120,
  "chunks_done": 96,
  "actual_chunks": 96,
  "dead_chunks": 0,
  "credits_used": 14.6,
  "created_at": "2026-08-22T10:00:00Z",
  "updated_at": "2026-08-22T10:00:41Z"
}
```

- **Dispatch on `kind`, not on the job-id prefix** — the same endpoint serves other job types.
- Statuses: `pending` → `running` → terminal `done` | `partial` | `failed`.
- `doc_id` appears once the content is resolved (immediately for blob/upload; after fetch for the URL branch).
- `credits_used` semantics: **absent = not settled yet; present `0` = fully refunded; present N = final charge.** Never treat a missing field as zero.
- On `failed`: `error_code` (closed vocabulary below) + `error` (human-readable, ≤500 chars).

| `error_code` | Meaning |
|--------------|---------|
| `FETCH_REJECTED` | URL source refused the fetch (4xx/blocked) |
| `FETCH_UNAVAILABLE` | URL source unreachable |
| `DOCUMENT_TOO_LARGE` | Over the size limit |
| `UNSUPPORTED_FORMAT` | Format not in the table above |
| `MALFORMED_DOCUMENT` | File is corrupt / not parseable |
| `EMPTY_CONTENT` | Parsed to zero usable text |
| `MAX_ATTEMPTS_EXCEEDED` | Transient failures exhausted retries |
| `INTERNAL_ERROR` | Server-side failure |

## Reading the document

`GET /v1/documents/{doc_id}`:

```json
{
  "doc_id": "doc_9f8e7d6c5b4a39281706f5e4",
  "status": "ready",
  "chunk_profile": "processing",
  "chunk_total": 96,
  "title": "The Wonderful Wizard of Oz",
  "source_type": "book",
  "mime": "application/epub+zip",
  "author": "L. Frank Baum",
  "pub_date": "1998-06-01",
  "toc": [{"title": "Chapter 1", "page": 1}],
  "content_sha": "b5bb9d80...",
  "created_at": "2026-08-22T10:00:00Z",
  "updated_at": "2026-08-22T10:00:41Z"
}
```

Document status: `extracting` → `ready` | `partial` | `failed`. A `ready`/`partial` document always has `chunk_total > 0`.

## Reading chunks

`GET /v1/documents/{doc_id}/chunks?limit=100&cursor=<last_chunk_idx>` — cursor pagination by `chunk_idx`. `limit` default 100, max 1000. Omit `cursor` for the first page; stop when `next_cursor` is `null`:

```json
{
  "chunks": [
    {
      "chunk": "Dorothy lived in the midst of the great Kansas prairies...",
      "doc_id": "doc_9f8e7d6c5b4a39281706f5e4",
      "chunk_idx": 0,
      "chunk_total": 96,
      "page": 1,
      "section": "Chapter 1",
      "source_url": "https://example.com/oz.epub",
      "source_domain": "example.com",
      "source_type": "book",
      "author": "L. Frank Baum",
      "pub_date": "1998-06-01",
      "ocr_escalated": false,
      "status": "done"
    }
  ],
  "chunk_total": 96,
  "next_cursor": 99
}
```

- Chunks are ordered by `chunk_idx`; document provenance (`author`, `pub_date`, `source_*`) is denormalized onto every chunk so each chunk is self-contained context for an LLM.
- `pub_date` and `author` are `null` (not `""`) when unknown.
- Chunk `status` is `done` or `dead` (`dead_reason` set); dead chunks preserve ordering without content.

Fetch-all loop:

```python
cursor, chunks = None, []
while True:
    params = {"limit": 1000, **({"cursor": cursor} if cursor is not None else {})}
    page = get(f"/v1/documents/{doc_id}/chunks", params=params).json()
    chunks += page["chunks"]
    cursor = page["next_cursor"]
    if cursor is None:
        break
```

## Deduplication

`doc_id` is deterministic: derived from your account + the content's SHA-256 + the chunk profile. Consequences:

- Re-submitting identical bytes (any input route) returns **200** immediately: `{"doc_id": ..., "status": "ready", "credits_used": 0, "reason": "content_hash_match"}`. You are not charged the per-chunk price again.
- The same content under the **other** `chunk_profile` is a different document (different `doc_id`), but parsing is served from cache — you pay only the flat fee, not re-extraction.
- URL submissions dedup after the fetch: the job finishes `done` pointing at the existing `doc_id`, billed the flat fee only.
- Different API keys never share `doc_id`s; documents are strictly tenant-scoped. A 404 is returned for other tenants' documents, indistinguishable from "does not exist".

## Credits

Document processing is billed in **credits** (separate from scrape units):

```
charge = 5.0 flat + 0.1 × chunks_produced
```

- At accept, credits are **reserved** for `estimated_chunks` (`credits_reserved` in the 202 response). Insufficient balance → `402 INSUFFICIENT_CREDITS`.
- At completion, the actual charge is settled; it is **capped at the reservation** — you never pay more than `credits_reserved`, even if the document produced more chunks than estimated.
- `failed` jobs are fully refunded: `credits_used: 0`.
- Dedup hits cost `0` (blob/upload route) or the flat fee only (URL route, parse-cache route).

## Deleting

`DELETE /v1/documents/{doc_id}` → **204**. Removes the document and its chunks for your account. Deleting and re-submitting the same content produces the same `doc_id` but is a fresh, fully-billed extraction — `doc_id` is stable, the parse is not free after delete unless the parse cache still holds it.

## Errors

Envelope (same as all Iney endpoints): `{"error": {"code", "message", "hint"?, "details"?}, "meta": {...}}`.

| Code | HTTP | When |
|------|------|------|
| `INVALID_REQUEST` | 400 | Zero or multiple sources, malformed body, bad `chunk_profile` |
| `UNAUTHORIZED` / `INVALID_API_KEY` | 401 | Missing/invalid `X-API-Key` |
| `INSUFFICIENT_CREDITS` | 402 | Balance below the reservation |
| `DOCUMENTS_REQUIRES_UPGRADE` | 403 | Tier has no document processing |
| `DOCUMENT_NOT_FOUND` / `JOB_NOT_FOUND` / `UPLOAD_NOT_FOUND` | 404 | Unknown or foreign-tenant id |
| `UPLOAD_EXPIRED` | 410 | Upload receipt past `expires_at` |
| `DOCUMENT_TOO_LARGE` | 413 | Over the inline (10 MB) or tier limit; `details.max_inline_bytes` included |
| `DOCUMENTS_NOT_CONFIGURED` / `URL_INPUT_UNAVAILABLE` | 503 | Subsystem not available; retry later |

## Agent checklist

1. Small file in hand → inline `blob`. Large file → `POST /v1/uploads` then `upload_id`. On the web → `url`.
2. Always send `X-Document-Filename` / `blob.filename` for text-like formats.
3. Use `Idempotency-Key` on submit if your runtime may retry.
4. Poll `GET /v1/jobs/{job_id}`; branch on `kind` and `status`; treat `partial` as usable-with-gaps.
5. Read `credits_used` as tri-state: absent = pending, `0` = refunded, N = charged.
6. Page chunks with `cursor`/`next_cursor`; each chunk carries its own provenance — safe to feed to an LLM standalone.
7. Before re-processing content you've seen, just re-submit — dedup makes it a free 200.
