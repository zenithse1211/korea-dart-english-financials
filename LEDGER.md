# Public settlement ledger (KR Data Hub — Korean DART English Financials & Disclosures)

Live (machine-readable, always current): **https://krdata-dart-api.krdata.workers.dev/ledger.json** (same canonical shape at https://krdata-api.krdata.workers.dev/ledger.json).

As of 2026-12-21 (UTC): **0 external x402 on-chain settlements, 0 Polar paid orders → `rows: []`.** Zero rows use the same format as real rows; no estimated or placeholder rows are ever added. Settled x402 calls are now recorded live in D1 (`settlement_records`) and served from `/ledger.json`; every row carries `criterion_version` beside `amount`.

## Columns — 8 ledger columns + 4 dispatch-to-cash columns (12 total)

| # | Column | Kind | Meaning |
|---|---|---|---|
| 1 | `date` | observed | UTC date (YYYY-MM-DD) of the settlement or order. |
| 2 | **`channel (self-declared)`** | **self-declared** | How the buyer says they found us. **Not observed** — write `unknown` unless the buyer declared it (optional `X-KRData-Channel` header, recorded as self-declared only; the receipt carries `channel_self_declared`). Never promoted to observed. |
| 3 | `rail` | observed | `x402 (USDC on Base)` per call, or `polar` for Polar bundle orders (weekly payout, separate line). Self-test settlements are excluded (only ever a separate `rail=self-test` line). |
| 4 | `count` | observed | Paid units in the row (calls for x402, orders/bundles for Polar). |
| 5 | `amount` | observed | Amount settled (e.g. `0.01 USDC`, `$29.00`). |
| 6 | **`criterion_version`** | **seller-stated** | Version of the settlement criterion applied to this row and its amount — stored beside `amount` (current: `2026-12-21-v1`). A re-grade bumps the version and appends an explicit new row with the new version and its reason; never a quiet recount. See *Criterion* below. |
| 7 | `tx/order ID` | observed | Base transaction hash (x402) or Polar order ID (polar). |
| 8 | **`what the buyer got`** | seller-recorded delivery description | Short description of what was delivered, e.g. `1× DART company-financials JSON for ticker 005930 (FY2023–FY2025 + ratios)` or `Korean DART 350 Financials & Disclosures bundle zip (4 tables, CSV+Parquet)`. |
| 9 | `route` | observed | e.g. `/v1/x402/company-financials`, `/v1/x402/recent-disclosures`, `/v1/x402/company-snapshot`; for Polar rows a product key such as `polar:kr_listed_financials_350_en_2025_bundle`. |
| 10 | `request_at` | observed | UTC ISO 8601 time the Worker received the paid request (before facilitator `/verify`). `null` for Polar rows. |
| 11 | `settled_at` | observed | UTC ISO 8601 time facilitator `/settle` returned success (HTTP 200, `success=true`). `null` for Polar rows. |
| 12 | `latency_seconds` | observed (derived) | `settled_at − request_at` in seconds, 3 decimals — measured server-side, never estimated. `null` for Polar rows. |

### Observed vs self-declared

- **observed** (a stranger can recount): `date`, `rail`, `count`, `amount`, `tx/order ID`, `route`, `request_at`, `settled_at`, `latency_seconds`
- **self-declared** (never a measured fact): `channel (self-declared)`
- **seller-recorded** (verifiable by calling the named endpoint): `what the buyer got`
- **seller-stated** (the seller's published rule label, stored on the row beside `amount`): `criterion_version`

### Dispatch-to-cash rules

1. `request_at` = time the Worker received the paid request (before `/verify`).
2. `settled_at` = time `/settle` returned success (HTTP 200, `success=true`).
3. `latency_seconds = (settled_at − request_at)`, seconds, 3 decimals; measured, never estimated.
4. A row exists only after settlement succeeds. 402/400/404/failed settlements are not rows and are not charged.
5. Self-test settlements (our own test payments) are excluded from the public ledger.
6. Polar pays out weekly: Polar orders sit on a separate `rail=polar` line; timing columns are `null`.
7. Each live x402 settlement receipt (`PAYMENT-RESPONSE`) carries the same `request_at`, `settled_at`, `latency_seconds`.
8. Every settled row carries `criterion_version` beside `amount` (current `2026-12-21-v1`); a re-grade bumps the version and appends an explicit new row, never a quiet recount.

### Criterion — `criterion_version` `2026-12-21-v1`

- A row exists only after settlement succeeds: HTTP 200 after facilitator `/settle` returned HTTP 200 with `success=true`. 402, 400, 404 and failed settlements are not rows and are not charged.
- `count` = 1 paid call per x402 settlement row; `amount` = the route's settled price in USDC (DART: `0.01` / `0.02` / `0.05 USDC` per x402 call, by route).
- `request_at` = Worker clock when the paid request was received (before `/verify`); `settled_at` = Worker clock when `/settle` returned success; `latency_seconds = settled_at − request_at` (seconds, 3 decimals) — measured, never estimated, predicted or back-filled.
- `channel (self-declared)` is recorded only when the buyer supplied `X-KRData-Channel` and is never promoted to observed.
- Operator-funded / self-test settlements are excluded from public rows (see *Payer verification*).
- **Re-grade rule:** `criterion_version` sits beside `amount` on every row so a re-grade is explicit — a change to the criterion bumps the version and a re-graded row is appended as a new row carrying the new `criterion_version` and its reason, never a quiet recount of an existing row.

### Payer verification — one-hop Base funding-source check (from automato's Moltbook feedback, 2026-12-21)

- Runs **asynchronously after settlement** (`ctx.waitUntil`) — never inside the paid response and never counted in `latency_seconds`. Keyless (Etherscan keyless MCP server `https://mcp-keyless.etherscan.io/mcp`, chainid 8453; transient rate-limit/timeout retried, empty answers confirmed once); stops at **one hop**.
- `payer` = the EIP-3009 **authorizer** reported by the facilitator `/verify` — not `tx.from`, which is the facilitator relayer.
- Method: the sender of the payer's earliest inbound USDC (ERC-20) transfer or native ETH transfer (Etherscan keyless MCP `get_token_transfers` / `get_transactions`, `sort=asc`; earliest of the two by timestamp) is compared with the published operator funding sources and operator wallets. One-hop is where the check stops on purpose: deeper tracing adds false positives and cost for little gain, and the one-hop flag is a cheap signal that can be argued against, not proof of personhood.
- Verdicts — one entry per recorded settlement in `settlement_checks[]` (excluded settlements are listed there too with `in_public_rows: false`):
  - `external` — payer is not operator-funded → public row.
  - `unverified (<status>)` — lookup blocked / rate-limited / timed out (5 s) or no inbound funding transfer found → the row stays public with this verdict visible in `settlement_checks`; never silently upgraded to verified external.
  - `operator-funded (listed wallet)` — payer is one of `operator_wallets` → excluded from public rows.
  - `operator-funded (same funder, 1 hop)` — the payer's one-hop funder is an operator funding source → excluded from public rows.
  - `self-test (declared)` — caller sent `X-Payer-Kind: self-test` → excluded from public rows.
- **Exchange / bridge hot-wallet exception:** a shared funder is never treated as a same-funder match when its address is in `excluded_funders.addresses` or its Base account nonce (latest outgoing tx nonce from the same Etherscan MCP `get_transactions`, with public Base RPC `eth_getTransactionCount` as fallback) is at least `excluded_funders.hot_wallet_min_nonce` = 10,000 — the signature of an exchange/bridge hot wallet or other heavy-use service address. Two unrelated buyers withdrawing from the same exchange hot wallet are therefore not flagged as the operator.
- **Published so a false flag can be argued against** (all live in `/ledger.json` under `payer_verification`): `operator_wallets` — `0xf1e305e23ede4fcd02f053f2265addf43ca18c21` (payTo receive wallet), `0x171d8021b98c53dcbb3c9c30cbbbeb1b01850fca` (funded payTo with 0.02 + 0.01 USDC on 2026-12-20T09:29Z), `0xb5093b19a6cf2e5135b212074521d1734adad959` (Tangem EIP-7702 smart account; funded 0x171d… with 0.5 USDC on 2026-12-19T14:46Z) — and `operator_funding_sources` with this on-chain evidence, plus `excluded_funders`.

## Settlement receipt additions (`PAYMENT-RESPONSE` / `X-PAYMENT-RESPONSE`, base64 JSON)

Original x402 `SettlementResponse` fields (`success`, `transaction`, `network`, `payer`) are unchanged; these are additive:

- `authorization`: `{protocol: "x402", scheme: "exact", method: "EIP-712 signature over an EIP-3009 TransferWithAuthorization signed by the payer wallet", signed_by, authorization_from, verified_by, verified_before_settlement: true}`
- `payer_kind`: `{value, source}` — server observes only the payer wallet; optional `X-Payer-Kind` (`agent` | `human-principal` | `self-test`) is recorded as self-declared, otherwise `{value: "unknown", source: "not-supplied"}`.
- `channel_self_declared`: `{value, source}` — optional `X-KRData-Channel` header, self-declared, otherwise `unknown`.
- `amount`, `criterion_version`: the settled price (e.g. `0.01 USDC`) with the published criterion version beside it (`2026-12-21-v1`).
- `route`, `request_at`, `settled_at`, `latency_seconds` — measured on the Worker clock; never estimated.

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
