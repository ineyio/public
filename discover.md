# AI Discover

Send a URL and describe what you want — Iney figures out the selectors, extracts the data, and returns a reusable recipe.

No CSS selectors. No DevTools. Just natural language.

## Quick example

```bash
curl -X POST https://api.iney.io/v1/discover \
  -H "X-API-Key: YOUR_API_KEY" \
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
  "recipe": {
    "id": "recipe_abc123",
    "scrape_request": {
      "extract": {
        "items": {
          "_selector": "article.Box-row[]",
          "_fields": {
            "name": "h2.h3.lh-condensed a.Link",
            "description": "p.col-9.color-fg-muted.my-1.tmp-pr-4"
          }
        }
      }
    },
    "cache_hit": false
  },
  "discover_meta": {
    "phases": {"probe_ms": 576, "llm_ms": 1591, "execute_ms": 3434},
    "total_ms": 5605,
    "llm_model": "qwen-3-235b",
    "cache_hit": false
  }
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

On repeat requests, the recipe is served from cache — probe and LLM are skipped, only execute runs.

## Request

```
POST /v1/discover
Content-Type: application/json
X-API-Key: YOUR_API_KEY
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
    "save_recipe": true,
    "stealth": false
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
| `options.stealth` | No | Enable anti-bot stealth mode |

## Response

### Success

| Field | Description |
|-------|-------------|
| `summary` | 2-3 sentence page description (English) |
| `data` | Extracted data matching your intent |
| `data_meta.items_found` | Number of items extracted |
| `data_meta.confidence` | LLM confidence score (0.0-1.0) |
| `data_meta.completeness_score` | Records extracted ÷ records structurally present, `[0,1]`. `null` when not verifiable. See [Completeness](#completeness--did-the-recipe-get-everything) |
| `data_meta.verifier_version` | Algorithm version behind the score — don't compare scores across versions |
| `data_meta.page_model` | Intent-independent page map (present only when completeness was verified) |
| `recipe.id` | Recipe ID for reference |
| `recipe.scrape_request` | Reusable config for `/v1/scrape` |
| `recipe.cache_hit` | Whether recipe came from cache |
| `discover_meta.phases` | Per-phase timing (probe, llm, execute) |
| `discover_meta.total_ms` | Total processing time |

### Errors

| Code | HTTP | Description |
|------|------|-------------|
| `DISCOVER_PROBE_BLOCKED` | 422 | Target blocked the request. Try `hints.needs_js=true` |
| `DISCOVER_NO_STRUCTURE` | 422 | Could not extract data. Try a more specific intent |
| `DISCOVER_LOW_CONFIDENCE` | 422 | Low confidence in result. Partial recipe included |
| `DISCOVER_LLM_TIMEOUT` | 503 | LLM timed out. Retry in a few seconds |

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

## Reuse the recipe

The `recipe.scrape_request` field is a ready-to-use `/v1/scrape` request body. Use it for subsequent calls without paying for LLM analysis:

```bash
curl -X POST https://api.iney.io/v1/scrape \
  -H "X-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://github.com/trending",
    "extract": {
      "items": {
        "_selector": "article.Box-row[]",
        "_fields": {
          "name": "h2.h3.lh-condensed a.Link",
          "description": "p.col-9.color-fg-muted.my-1.tmp-pr-4"
        }
      }
    }
  }'
```

Cost: 1 unit (vs 12 for discover).

## Page summary for context

Every discover response includes a `summary` field — a short English description of the page. Useful when you need page context without structured extraction:

```json
{
  "summary": "A Russian-language job listings page on hh.ru showing software developer positions in Moscow. Each listing includes job title, company name, salary range, and requirements."
}
```

Disable with `"options": {"summary": false}`.

## Unit costs

| Scenario | Cost |
|----------|------|
| Cache miss, static site | 12 units |
| Cache miss, JS site | 30 units |
| Cache miss, auto-upgrade (HTTP→browser) | 31 units |
| Cache hit | 1-10 units |
| Reuse recipe via `/v1/scrape` | 1-10 units |

## Qarap integration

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

# Feed both to the bot for a rich, informed response
```

The summary provides page-level context. The extracted data provides structured facts. Together they give the bot everything it needs to answer intelligently about the linked page.
