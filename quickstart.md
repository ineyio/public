# Quick Start

Iney API works without registration. Send a POST request and get the result.

This documentation is written for AI agents as well as humans: every endpoint is a single JSON-in/JSON-out call, all limits and costs are stated explicitly, and error codes are machine-readable.

## First request

```bash
curl -X POST https://api.iney.io/v1/scrape \
  -H "Content-Type: application/json" \
  -d '{"url": "https://quotes.toscrape.com"}'
```

Response:

```json
{
  "status_code": 200,
  "path": "http",
  "body": "<html>...</html>",
  "target_id": "toscrape.com",
  "meta": {
    "request_id": "req_abc123",
    "processing_ms": 450,
    "cost_units": 1,
    "edge": "zrh1",
    "trace_url": "https://api.iney.io/v1/requests/req_abc123/trace"
  }
}
```

`path` tells you which pipeline served the request: `"http"` (plain fetch) or `"browser"` (headless Chrome). Request body is limited to 10 KB.

## Browser rendering

Add `"javascript": true` for pages that require JS.

```bash
curl -X POST https://api.iney.io/v1/scrape \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://quotes.toscrape.com/js",
    "javascript": true
  }'
```

Cost: 10 units (1 base + 9 browser).

Note: `extract`, `screenshot`, `actions`, `viewport` and `wait_selector` also switch the request to the browser pipeline automatically — you pay browser cost even without `"javascript": true`.

## Data extraction

Extract structured data with CSS selectors.

```bash
curl -X POST https://api.iney.io/v1/scrape \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://quotes.toscrape.com",
    "extract": {
      "quotes": {
        "_selector": ".quote[]",
        "_fields": {
          "text": ".text",
          "author": ".author"
        }
      }
    }
  }'
```

Response includes `extracted` field with structured data:

```json
{
  "status_code": 200,
  "extracted": {
    "quotes": [
      {"text": "The world as we have...", "author": "Albert Einstein"},
      {"text": "It is our choices...", "author": "J.K. Rowling"}
    ]
  }
}
```

Selector syntax: `".title"` (text), `"a@href"` (attribute), `".item[]"` (array), nested `{"_selector": ..., "_fields": {...}}` objects.

Cost: 11 units (1 base + 9 browser + 1 extraction) — extraction always runs in the browser pipeline.

## Screenshot

```bash
curl -X POST https://api.iney.io/v1/scrape \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com",
    "screenshot": true
  }'
```

The response contains `screenshot_url` — a link to the JPEG image. The upload is asynchronous (`screenshot_ready: false` in the response); if the URL returns 404, retry after a moment.

Cost: 12 units (1 base + 9 browser + 2 screenshot).

## Check your quota

```bash
curl https://api.iney.io/v1/anonymous/usage
```

```json
{
  "session_id": "anon_abc123",
  "tier": "anonymous",
  "used": 11,
  "quota": 50,
  "remaining": 39,
  "period": "daily",
  "reset_at": "2026-08-23T00:00:00Z",
  "costs": {
    "base_http": 1,
    "browser": 9,
    "full_resources": 5,
    "screenshot": 2,
    "extraction": 1,
    "retry_attempt": 1,
    "egress": {"own_ipv6": 0, "dc_proxy_free": 2}
  },
  "meta": { "request_id": "req_xyz", "edge": "zrh1" }
}
```

The `costs` object is the live price list — treat it as the source of truth over any documentation.

Anonymous tier: 50 units/day, resets at 00:00 UTC. No registration required.

The response echoes an `X-Anon-Session-ID` header. Pass it back on subsequent requests to track usage across calls and to view history via `GET /v1/anonymous/requests` (that endpoint requires the header).

Need more? [Register for Free tier](tiers.md) — 200 units/day and 3 concurrent requests.

## AI Discover

Don't know which CSS selectors to use? Let AI figure it out. Works anonymously too — the API key is optional:

```bash
curl -X POST https://api.iney.io/v1/discover \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://github.com/trending",
    "intent": "trending repos with name and description"
  }'
```

Returns extracted data, a reusable recipe for `/v1/scrape`, and a page summary. See [full documentation](discover.md).

## Documents

Turn PDFs, EPUB, DOCX, FB2, HTML, Markdown and plain text into clean, ordered text chunks — by URL, inline blob, or raw upload. Async job model with content-hash dedup. See [documents.md](documents.md). Requires a tier with document processing enabled.
