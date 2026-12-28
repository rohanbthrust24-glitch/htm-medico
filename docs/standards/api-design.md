# API design
- `/v1/<plural-noun>` (partner API: `/partner/v1/...`; only `/health/live` and `/health/ready` have no prefix; `make contracts-lint` checks it); camelCase JSON; ISO 8601 UTC; ids are UUID text; money as decimal strings.
- Errors: RFC 9457 `application/problem+json` with stable `code`, `title`, `status`, `traceId`; never stack traces or internals.
- Lists: `?limit&cursor&sort&filter[...]`; response `{items,nextCursor}`. Max limit 100.
- `Idempotency-Key` header on retryable POSTs; stored 24 h; replay returns the original response.
- Concurrency: `ETag`/`version`; stale update returns 409.
- Every operation has `x-permission`; rate limits per user/IP/client; request ids and trace ids on every response.
- Versioning: additive changes only inside `/v1`; breaking change = `/v2` plus deprecation notice with date.
