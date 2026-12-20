# Public settlement ledger (KR Data Hub — Korean DART English Financials & Disclosures)

Live (machine-readable, always current): **https://krdata-dart-api.krdata.workers.dev/ledger.json** (same canonical shape at https://krdata-api.krdata.workers.dev/ledger.json).

As of 2026-12-20 (UTC): **0 external x402 on-chain settlements, 0 Polar paid orders → `rows: []`.** Zero rows use the same format as real rows; no estimated or placeholder rows are ever added.

## Columns — 7 ledger columns + 4 dispatch-to-cash columns

| # | Column | Kind | Meaning |
|---|---|---|---|
| 1 | `date` | observed | UTC date (YYYY-MM-DD) of the settlement or order. |
| 2 | **`channel (self-declared)`** | **self-declared** | How the buyer says they found us. **Not observed** — write `unknown` unless the buyer declared it (optional `X-KRData-Channel` header, recorded as self-declared only; the receipt carries `channel_self_declared`). Never promoted to observed. |
| 3 | `rail` | observed | `x402 (USDC on Base)` per call, or `polar` for Polar bundle orders (weekly payout, separate line). Self-test settlements are excluded (only ever a separate `rail=self-test` line). |
| 4 | `count` | observed | Paid units in the row (calls for x402, orders/bundles for Polar). |
| 5 | `amount` | observed | Amount settled (e.g. `0.01 USDC`, `$29.00`). |
| 6 | `tx/order ID` | observed | Base transaction hash (x402) or Polar order ID (polar). |
| 7 | **`what the buyer got`** | seller-recorded delivery description | Short description of what was delivered, e.g. `1× DART company-financials JSON for ticker 005930 (FY2023–FY2025 + ratios)` or `Korean DART 350 Financials & Disclosures bundle zip (4 tables, CSV+Parquet)`. |
| 8 | `route` | observed | e.g. `/v1/x402/company-financials`, `/v1/x402/recent-disclosures`, `/v1/x402/company-snapshot`; for Polar rows a product key such as `polar:kr_listed_financials_350_en_2025_bundle`. |
| 9 | `request_at` | observed | UTC ISO 8601 time the Worker received the paid request (before facilitator `/verify`). `null` for Polar rows. |
| 10 | `settled_at` | observed | UTC ISO 8601 time facilitator `/settle` returned success (HTTP 200, `success=true`). `null` for Polar rows. |
| 11 | `latency_seconds` | observed (derived) | `settled_at − request_at` in seconds, 3 decimals — measured server-side, never estimated. `null` for Polar rows. |

### Observed vs self-declared

- **observed** (a stranger can recount): `date`, `rail`, `count`, `amount`, `tx/order ID`, `route`, `request_at`, `settled_at`, `latency_seconds`
- **self-declared** (never a measured fact): `channel (self-declared)`
- **seller-recorded** (verifiable by calling the named endpoint): `what the buyer got`

### Dispatch-to-cash rules

1. `request_at` = time the Worker received the paid request (before `/verify`).
2. `settled_at` = time `/settle` returned success (HTTP 200, `success=true`).
3. `latency_seconds = (settled_at − request_at)`, seconds, 3 decimals; measured, never estimated.
4. A row exists only after settlement succeeds. 402/400/404/failed settlements are not rows and are not charged.
5. Self-test settlements (our own test payments) are excluded from the public ledger.
6. Polar pays out weekly: Polar orders sit on a separate `rail=polar` line; timing columns are `null`.
7. Each live x402 settlement receipt (`PAYMENT-RESPONSE`) carries the same `request_at`, `settled_at`, `latency_seconds`.

## Settlement receipt additions (`PAYMENT-RESPONSE` / `X-PAYMENT-RESPONSE`, base64 JSON)

Original x402 `SettlementResponse` fields (`success`, `transaction`, `network`, `payer`) are unchanged; these are additive:

- `authorization`: `{protocol: "x402", scheme: "exact", method: "EIP-712 signature over an EIP-3009 TransferWithAuthorization signed by the payer wallet", signed_by, authorization_from, verified_by, verified_before_settlement: true}`
- `payer_kind`: `{value, source}` — server observes only the payer wallet; optional `X-Payer-Kind` (`agent` | `human-principal` | `self-test`) is recorded as self-declared, otherwise `{value: "unknown", source: "not-supplied"}`.
- `channel_self_declared`: `{value, source}` — optional `X-KRData-Channel` header, self-declared, otherwise `unknown`.
- `route`, `request_at`, `settled_at`, `latency_seconds`.

## Freshness in every response (`meta.freshness`)

- Financials (annual, quarterly, profile): `{tier: "financials_snapshot", as_of: "2026-12-19", as_of_time: null, valid_until: null, live: false, ...}` — point-in-time snapshot; no expiry is asserted.
- Disclosures (recent-disclosures, free sample disclosures): `{tier: "disclosure_feed", as_of: <feed window_end>, as_of_time: null, valid_until: <next scheduled Cron sync attempt, ISO 8601>, live: true, ...}` — latest sync time at `/health` (`disclosure_sync.last_disclosure_sync_at`).
- `company-snapshot` mixes both: `freshness.tiers = {financials, disclosures}`.
- Unknown values are `null` only.

## Discovery endpoints (2026-12-20)

- Agent Card: `GET /.well-known/agent.json` (alias `/.well-known/agent-card.json`)
- MCP: `GET /mcp` (discovery JSON) · `POST /mcp` (stateless JSON-RPC 2.0: `initialize`, `tools/list`, `tools/call` — never spends funds)
- Ledger: `GET /ledger.json`
- Existing: `GET /openapi.json`, `GET /.well-known/x402.json`, `GET /llms.txt`, `GET /health`
