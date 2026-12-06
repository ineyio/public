# AI Discover

Send a URL and describe what you want — Iney figures out the selectors, extracts the data, and returns a reusable recipe.

No CSS selectors. No DevTools. Just natural language. Works with or without an API key (anonymous requests count against the IP quota).

## Quick example

```bash
curl -X POST https://api.iney.io/v1/discover \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://github.com/trending",
    "intent": "trending repos with name and description"
  }'
```

Response:

```json
{
  "status": "success",
  "summary": "GitHub Trending page showing popular repositories sorted by stars gained today. Each entry includes repo name, description, language, and star count.",
  "data": {
    "items": [
      {"name": "obra / superpowers", "description": "An agentic skills framework..."},
      {"name": "codecrafters-io / build-your-own-x", "description": "Master programming..."}
    ]
  },
  "data_meta": {
    "items_found": 30,
    "fields_extracted": ["name", "description"],
    "confidence": 0.95,
    "completeness_score": 1.0,
    "verifier_version": 2,
    "page_model": {
      "page_type": "listing",
      "intent_block_match": true,
      "dominant_block_count": 30,
      "model_confidence": 0.91
    }
  },
  "recipe": {
    "id": "recipe_abc123",
    "scrape_request": {
      "extract": {
        "items": {
          "_selector": "article.Box-row[]",
          "_fields": {
            "name": "h2.h3.lh-condensed a.Link",
            "description": "p.col-9.color-fg-muted.my-1"
          }
        }
      }
    },
    "validated": true,
    "cache_hit": false
  },
  "discover_meta": {
    "phases": {"probe_ms": 576, "llm_ms": 1591, "execute_ms": 34},
    "total_ms": 2205,
    "auto_upgraded": false,
    "llm_model": "gpt-oss-120b",
    "cache_hit": false
  },
  "meta": {"request_id": "req_abc123", "cost_units": 11, "edge": "zrh1"}
}
```

## How it works

```
Your request: URL + "what I want"
         │
         ▼
   1. PROBE — fetch the page (HTTP or browser, auto-detected)
   2. ANALYZE — compress HTML to skeleton, send to LLM
   3. EXECUTE — run generated CSS selectors, extract data
         │
         ▼
Response: data + recipe + page summary
```

On repeat requests with the same URL pattern and equivalent intent, the recipe is served from cache — probe and LLM are skipped, only execute runs.

## Request

```
POST /v1/discover
Content-Type: application/json
X-API-Key: YOUR_API_KEY   # optional; anonymous requests use the IP quota
```

```json
{
  "url": "https://example.com/products",
  "intent": "all products with name and price",

  "hints": {
    "needs_js": true,
    "language": "ru"
  },

  "options": {
    "summary": true,
    "return_recipe": true,
    "save_recipe": true
  }
}
```

### Fields

| Field | Required | Description |
|-------|----------|-------------|
| `url` | Yes | Page URL to analyze |
| `intent` | Yes | Natural language description of what data you want |
| `hints.needs_js` | No | Force browser rendering (skip HTTP probe) |
| `hints.language` | No | Content language hint for LLM (e.g. `"ru"`) |
| `options.summary` | No | Include page summary (default: `true`) |
| `options.return_recipe` | No | Include recipe in response (default: `true`) |
| `options.save_recipe` | No | Cache recipe for future requests (default: `true`) |

Request body limit: 10 KB.

## Response

### Success

| Field | Description |
|-------|-------------|
| `status` | `"success"` or `"error"` |
| `summary` | 2-3 sentence page description (English). Omitted when `options.summary=false` |
| `data` | Extracted data matching your intent |
| `data_meta.items_found` | Number of items extracted |
| `data_meta.fields_extracted` | Field names the recipe captured |
| `data_meta.confidence` | LLM confidence score (0.0-1.0) |
| `data_meta.completeness_score` | Records extracted ÷ records structurally present, `[0,1]`. Always present; `null` when not verifiable. See [Completeness](#completeness--did-the-recipe-get-everything) |
| `data_meta.verifier_version` | Algorithm version behind the score — don't compare scores across versions |
| `data_meta.page_model` | Intent-independent page map (present only when completeness was verified) |
| `recipe.id` | Recipe ID for reference |
| `recipe.scrape_request` | Reusable config for `/v1/scrape` |
| `recipe.validated` | `true` when the recipe extracted at least one item on this run |
| `recipe.cache_hit` | Whether recipe came from cache |
| `discover_meta.phases` | Per-phase timing (`probe_ms`, `llm_ms`, `execute_ms`) |
| `discover_meta.total_ms` | Total processing time |
| `discover_meta.auto_upgraded` | `true` when the HTTP probe was too thin and Iney re-fetched with the browser |
| `discover_meta.llm_model` | The model that actually served the analysis (omitted on cache hit) |
| `discover_meta.llm_tokens` | `{input, output}` token counts (when available) |
| `meta.cost_units` | Units charged for this call |

The `recipe` block is omitted when `options.return_recipe=false`. On errors, `error.partial_recipe` may contain a best-effort scrape config.

### Errors

| Code | HTTP | Description |
|------|------|-------------|
| `HARD_TARGET_BLOCKED` | 403 | `url` is on a domain blocked during beta (see [Tiers](tiers.md#blocked-domains-beta)). Nothing was fetched or charged |
| `DISCOVER_PROBE_BLOCKED` | 422 | Target returned 403/429 or an antibot challenge page to the probe. Try `hints.needs_js=true` |
| `DISCOVER_PROBE_FAILED` | 502 | Could not fetch the page (network error, empty page, failed browser upgrade) |
| `DISCOVER_NO_STRUCTURE` | 422 | Selectors matched zero items. Try a more specific intent |
| `DISCOVER_LOW_CONFIDENCE` | 422 | Low confidence in result. `error.partial_recipe` included when available |
| `DISCOVER_LLM_TIMEOUT` | 503 | LLM timed out. Retry in a few seconds |
| `DISCOVER_LLM_ERROR` | 503 | LLM provider error. Retry in a few seconds |
| `DISCOVER_ERROR` | 500 | Unclassified failure. Retry, or contact support with `meta.request_id` |

Generic codes also apply: `INVALID_REQUEST` (400, malformed JSON or missing `url`/`intent`), `CONCURRENCY_LIMIT` (503, with `Retry-After`), `QUOTA_EXCEEDED` (402, daily quota spent; resets at 00:00 UTC), and the API-key errors (`INVALID_API_KEY`, `API_KEY_DISABLED`, …) when you send a key.

## Completeness — did the recipe get everything?

`confidence` tells you the LLM *believed* its selectors. It does not tell you whether those selectors quietly missed half the page. **Completeness does.**

After extraction, Iney builds an intent-independent map of the page and compares the records your recipe captured against the records that are structurally there — in the same block. The result is a per-page honesty metric, returned in `data_meta`:

```json
{
  "data_meta": {
    "items_found": 30,
    "confidence": 0.95,
    "completeness_score": 1.0,
    "verifier_version": 2,
    "page_model": {
      "page_type": "listing",
      "intent_block_match": true,
      "dominant_block_count": 30,
      "model_confidence": 0.91
    }
  }
}
```

| Field | Meaning |
|-------|---------|
| `completeness_score` | Records extracted ÷ records structurally present in the same block, clamped to `[0,1]`. `1.0` = you got every sibling record. `null` = the extraction isn't a list (scalar/field extraction) or completeness couldn't be verified. |
| `verifier_version` | Algorithm version behind the score. Don't compare scores produced by different versions. |
| `page_model.page_type` | Advisory page classification: `listing`, `detail`, `article`, `search`, `unknown`. |
| `page_model.intent_block_match` | Did your recipe target the page's dominant content block? `true` = yes; `false` = the recipe latched onto a different (usually smaller) block; `null` = the page model wasn't confident enough to say. |
| `page_model.dominant_block_count` | How many records the page model counted in the page's **dominant** content block. |
| `page_model.model_confidence` | The page model's `[0,1]` confidence in its own map. |

### Reading the signals together

A **low** `completeness_score` (e.g. `0.62`) is the obvious case: your recipe matched 43 of 48 records — five slipped through because they used a different CSS class. Widen the selector (or sharpen your `intent`) and re-run.

The subtle case is a **`completeness_score: 1.0` you should not trust**. The score only measures completeness *within the block your recipe targeted*. If the recipe grabbed the wrong block, it can be 100% complete on the wrong thing:

```json
{
  "data_meta": {
    "items_found": 5,
    "completeness_score": 1.0,
    "page_model": {
      "intent_block_match": false,
      "dominant_block_count": 48
    }
  }
}
```

Here the recipe captured all 5 cards in a sidebar promo — a perfect in-block score — but the page's real content was a 48-item grid the recipe never touched. The tell is `intent_block_match: false` sitting next to `dominant_block_count` (48) ≫ `items_found` (5). When you see that pattern, point your `intent` at the main listing and re-run discover.

**Rule of thumb:** trust `completeness_score` when `intent_block_match` is `true` (or `null` on a page with no clear dominant block). A high score with `intent_block_match: false` means *complete — but on the wrong block*.

## Recipe caching

- Cache key = normalized URL pattern + normalized intent. ID-like path segments (numbers, UUIDs, long hashes) are generalized to `*`, so `/product/12345` and `/product/67890` share a recipe. The query string is ignored. Intent is lowercased and word-order-insensitive — `"prices and names"` matches `"names and prices"`.
- Only good recipes are cached: confidence ≥ 0.7 and completeness ≥ 0.9 (when verifiable).
- No fixed TTL. Recipes are auto-invalidated when they start failing (>50% failed executions over ≥5 runs) or go stale (older than 7 days and unused for 3).
- On a cache hit, the page is re-fetched with the cached recipe and completeness is re-checked, so drift is visible in `data_meta` even on hits.

## Reuse the recipe

The `recipe.scrape_request` field is a ready-to-use `/v1/scrape` request body. Use it for subsequent calls without paying for LLM analysis:

```bash
curl -X POST https://api.iney.io/v1/scrape \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://github.com/trending",
    "extract": {
      "items": {
        "_selector": "article.Box-row[]",
        "_fields": {
          "name": "h2.h3.lh-condensed a.Link",
          "description": "p.col-9.color-fg-muted.my-1"
        }
      }
    }
  }'
```

Cost: 11 units per call (extraction runs in the browser pipeline) — the LLM overhead is gone.

## Page summary for context

Every discover response includes a `summary` field — a short English description of the page. Useful when you need page context without structured extraction:

```json
{
  "summary": "A Russian-language job listings page on hh.ru showing software developer positions in Moscow. Each listing includes job title, company name, salary range, and requirements."
}
```

Disable with `"options": {"summary": false}`.

## Unit costs

Cost = probe + LLM analysis + execute. Probe: 1 (HTTP) or 10 (browser). LLM analysis: +10, charged only when the analysis succeeds. Execute: 0 when run in-memory against the probe snapshot, otherwise 1 (HTTP) or 10 (browser re-fetch).

| Scenario | Cost |
|----------|------|
| Cache miss, static site | 11 units |
| Cache miss, JS site (`needs_js`) | 20 units |
| Cache miss, auto-upgrade (HTTP→browser) | 21–31 units |
| Cache hit, static recipe | 1 unit |
| Cache hit, JS recipe | 10 units |
| Reuse recipe via `/v1/scrape` | 11 units |

Failed discover calls are not charged.

## Agent integration

When a user shares a link in a conversation, use `/v1/discover` to get both data and context:

```python
response = requests.post("https://api.iney.io/v1/discover", json={
    "url": user_link,
    "intent": user_message,
    "options": {"summary": True}
}, headers={"X-API-Key": INEY_KEY})

result = response.json()
page_context = result.get("summary", "")
extracted_data = result.get("data", {})

# Feed both to the model for a rich, informed response
```

The summary provides page-level context. The extracted data provides structured facts. For repeat access to the same page shape, switch to the returned `recipe.scrape_request` via `/v1/scrape` — same data, no LLM cost, deterministic latency.
