# Tiers

## Anonymous

No registration. Works by IP address.

| Parameter | Value |
|-----------|-------|
| Daily quota | 50 units |
| Concurrency | 1 |
| Max timeout (server-side) | 30s |
| Browser (JS) | Yes |
| Browser actions | No |
| Extraction rules | Max 5 rules, 100 items per array |
| Screenshot | 640×800, quality 30% |
| AI Discover | Yes |
| History retention | 24 hours |
| Authentication | None |

Quota resets daily at 00:00 UTC.

Optional: pass the `X-Anon-Session-ID` header (echoed by `/v1/anonymous/usage` and `/v1/scrape` responses) to track your requests and view history via `GET /v1/anonymous/requests`.

## Free

Requires registration and API key (`X-API-Key` header).

| Parameter | Value |
|-----------|-------|
| Daily quota | 200 units |
| Concurrency | 3 |
| Max timeout (server-side) | 60s |
| Browser (JS) | Yes |
| Browser actions | Up to 3 actions, pipeline ≤ 10s |
| Extraction rules | Max 10 rules, 500 items per array |
| Screenshot | Full page, max 800px wide, quality 50% |
| AI Discover | Yes |
| History retention | 30 days |

All Anonymous features plus:
- Account usage and history (`/v1/account/usage`, `/v1/account/requests`)
- HTML download (`/v1/requests/{id}/html`)
- Content re-extraction (`/v1/requests/{id}/extract`)
- Extracted data retrieval (`/v1/extracted/{request_id}`, `/v1/extracted/batch`)
- Budget statistics (`/v1/budget/stats`, `/v1/budget/targets`)

## Document processing & vector search

The [document pipeline](documents.md) (`/v1/uploads`, `/v1/documents*`, `/v1/jobs/*`) and vector endpoints (`/v1/index`, `/v1/retrieve`, `DELETE /v1/namespace/{ns}`, `GET /v1/namespaces`) are gated per tier and not included in Anonymous or Free. Calling them returns `403 DOCUMENTS_REQUIRES_UPGRADE` / `403 VES_REQUIRES_UPGRADE`. Contact us for access during beta.

## Unit costs

| Operation | Cost |
|-----------|------|
| HTTP request (base) | 1 |
| + Browser pipeline | +9 |
| + Screenshot | +2 |
| + Full resources (`"skip_resources": false`) | +5 |
| + Extraction | +1 |
| + DC proxy egress (IPv4) | +2 |
| + Retry attempt | +1 |

The browser pipeline is used whenever any of `javascript`, `extract`, `screenshot`, `actions`, `viewport`, `wait_selector` is present in the request — the +9 applies even without `"javascript": true`.

Examples:
- Simple HTTP scrape: **1 unit**
- Browser render: **10 units**
- Browser + extraction: **11 units**
- Browser + screenshot: **12 units**

The live price list (including egress classes currently in effect) is returned in the `costs` object of `GET /v1/anonymous/usage` — treat that as the source of truth.

## Blocked domains (beta)

During beta, the following domains are blocked for public tiers (matched by base domain, subdomains included): google.com, linkedin.com, facebook.com, instagram.com, twitter.com, x.com, amazon.com, cloudflare.com.

The check runs on `POST /v1/scrape`, `POST /v1/discover` and the `url` branch of `POST /v1/documents`, before any work is done, and answers `403 HARD_TARGET_BLOCKED`; nothing is charged.
