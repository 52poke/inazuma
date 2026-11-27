# Inazuma

Inazuma is a front-end cache server for 52Poké Wiki. It sits between Nginx and MediaWiki, serves cached HTML from S3-compatible object storage, and refreshes cache entries on demand or via PURGE events.

## Features

- Variant-aware page cache (`zh`, `zh-hans`, `zh-hant`) based on `Accept-Language` or URL prefix
- Cache stampede protection via Redis locks
- S3-compatible object storage backend (Hetzner, MinIO, etc.)
- PURGE endpoint to refresh cache and purge Nginx cache

## Build

```
CGO_ENABLED=0 go build ./cmd/inazuma
```

## Run

```
INAZUMA_LISTEN_ADDR=:8080 \
INAZUMA_MEDIAWIKI_BASE_URL=https://wiki.example.com \
INAZUMA_REDIS_ADDR=redis:6379 \
INAZUMA_S3_ENDPOINT=https://s3.example.com \
INAZUMA_S3_REGION=eu-central-1 \
INAZUMA_S3_BUCKET=52poke-cache \
INAZUMA_S3_ACCESS_KEY=... \
INAZUMA_S3_SECRET_KEY=... \
INAZUMA_NGINX_PURGE_URL=http://nginx-52w \
INAZUMA_MAX_CONCURRENT_RENDERS=2 \
./inazuma
```

## Cache rules (summary)

- Only `GET` requests are cacheable.
- `/wiki/Title` uses `Accept-Language` to select variant.
- `/zh/Title`, `/zh-hans/Title`, `/zh-hant/Title` force variants.
- `/index.php?title=Title` is cacheable. `variant=zh|zh-hans|zh-hant` selects the cached variant and `action=view` is the same as no action. Tracking params (`utm_*`, `wprov`) and the Special-page pagination and filter params (`limit`, `dir`, `offset`, `days`, `target`, `fromFormatted`, `hidebots`, `hideminor`, `hidemyself`, `userExpLevel`, `peek`, `enhanced`, `urlversion`) are ignored, since they cannot change an article view. Any other query param (`uselang`, `mobileaction`, `oldid`, `diff`, ...) makes the request uncacheable.
- `Special:` pages are not cacheable.
- Non-200 responses are not cached.
- Expired cache entries are served immediately and revalidated in the background using one origin-render capacity slot; if none is available, a later request retries the refresh.
- Cold misses require both a per-page lock and one of the origin-render capacity slots. If capacity does not become available within `INAZUMA_MAX_LOCK_WAIT_SECONDS`, Inazuma returns `503 Service Unavailable` with `Retry-After`.
- PURGE refreshes use the same origin-render capacity slots, so the limit applies across all cache-filling MediaWiki requests.
- S3 and Redis errors fail closed for anonymous cacheable requests: an already-read stale object is served when possible; otherwise Inazuma returns a retryable 503 so Nginx can serve its stale copy.
- If MediaWiki renders successfully but the S3 write fails, that rendered response is still returned to the current request.

## PURGE

Inazuma accepts HTTP `PURGE` using the path to determine title and variant(s).

Required header:

```
X-Purge-Timestamp: 2026-01-27T12:34:56Z
```

Path rules:
- `/wiki/Title` purges all variants
- `/zh/Title` purges `zh`
- `/zh-hans/Title` purges `zh-hans`
- `/zh-hant/Title` purges `zh-hant`

If the cache entry has `updated_at` later than the timestamp, the refresh is skipped.
Non-200 (non-5xx) refresh results delete the cached object to avoid stale entries.

## Docker

The latest image is published to GitHub Container Registry:

```bash
docker pull ghcr.io/52poke/inazuma:latest
```

Run it with the same environment variables described above:

```bash
docker run --rm -p 8080:8080 \
  --env-file .env \
  ghcr.io/52poke/inazuma:latest
```

To build the image locally instead:

```bash
docker build -t ghcr.io/52poke/inazuma:local .
```

## Environment variables

- `INAZUMA_LISTEN_ADDR` (default `:8080`)
- `INAZUMA_MEDIAWIKI_BASE_URL` (required)
- `INAZUMA_REDIS_ADDR` (required)
- `INAZUMA_REDIS_DB` (default `0`)
- `INAZUMA_REDIS_PASSWORD`
- `INAZUMA_S3_ENDPOINT` (required)
- `INAZUMA_S3_REGION` (required)
- `INAZUMA_S3_BUCKET` (required)
- `INAZUMA_S3_ACCESS_KEY` (required)
- `INAZUMA_S3_SECRET_KEY` (required)
- `INAZUMA_NGINX_PURGE_URL` (optional; empty disables nginx purge)
- `INAZUMA_LOGGED_IN_COOKIE` (default `52poke_wikiUserID`)
- `INAZUMA_CACHE_TTL_SECONDS` (default `2592000` / 30 days)
- `INAZUMA_PURGE_MEDIAWIKI_TIMEOUT_SECONDS` (default `40`)
- `INAZUMA_SERVER_WRITE_TIMEOUT_SECONDS` (default `130`)
- `INAZUMA_LOCK_TTL_SECONDS` (default `60`)
- `INAZUMA_MAX_LOCK_WAIT_SECONDS` (default `3`)
- `INAZUMA_MAX_CONCURRENT_RENDERS` (default `2`; use the same value on every Inazuma replica)
