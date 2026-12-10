# API usage

## Native MCP first

When the current client exposes native MCP, use these tools in order:

1. `ecommerce_api_search` to discover APIs from the user's full intent.
2. `ecommerce_api_describe` to inspect the selected API schema and example.
3. `ecommerce_api_call` to execute a validated request.
4. `ecommerce_account` only when account or available Credits are needed.
5. `ecommerce_usage` when the user asks about past calls: what was called,
   which calls failed, how many credits a call charged, or a `request_id` to
   report. It is free.

If these tools are unavailable, use the equivalent `ecomdata api` CLI commands
below. The tools can come from the local stdio MCP or the public remote `/mcp`
server; never put an API key into either configuration.

## Discover

```bash
ecomdata api list --platform amazon --group products
ecomdata api search "reverse ASIN traffic keywords"
ecomdata api describe amazon.keywords.reverse-lookup
```

The live Catalog is authoritative. Do not rely on an endpoint list copied into
the Skill or model context.

## Call

```bash
ecomdata api call amazon.products.details \
  --json '{"marketplace":"US","asin":"B08CK5Z5Q1"}'
```

For larger JSON input, use:

```bash
ecomdata api call <api-code> --file request.json
```

## Request log

`ecommerce_usage` reads the account's request log, newest first, with the same
columns as the usage page: `occurred_at` (UTC), `endpoint`, `path`, `method`,
`status`, `request_id`, `latency_ms`, `billable_units` and `api_key` (last four
characters only). It never returns request or response bodies.

- Arguments: `page` (default 1), `limit` (1-100, default 20) and `status`
  (`all`, `success` or `error`). Use `status: "error"` to find failed calls.
- `total` counts every matching call; page through only as far as the question
  needs instead of reading the whole history.
- Convert `occurred_at` to the user's time zone before showing it.
- Without MCP, run the CLI equivalent with the same options:
  `ecomdata usage [--page 1] [--limit 20] [--status all|success|error]`.

## Repository integration

When the user asks to integrate Ecommerce Data API into code:

1. Inspect the repository's existing HTTP client and environment conventions.
2. Use the server-side `ECOMMERCE_DATA_API_KEY` environment variable.
3. Send `Authorization: Bearer <key>` or `X-API-Key: <key>`.
4. Implement types from the live Catalog or OpenAPI document.
5. Handle non-2xx responses, `request_id`, error codes, and HTTP 429. Each
   account allows up to 5 concurrent in-flight requests by default; cap batch
   concurrency at 5 and honor `Retry-After` on `429 CONCURRENCY_LIMIT_EXCEEDED`.
   A 200 with `data: null` carries a no-data `code` (`RESULT_NOT_FOUND`,
   `ASIN_NOT_FOUND`) instead of `error`.
6. Add focused tests without placing a real key in fixtures or snapshots.
7. Run a live request only when a key is already configured and network access
   is allowed.
