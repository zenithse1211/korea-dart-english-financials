# Korean DART English Financials & Disclosures API — sample data, schema and agent skill

> Start with the free two-site comparison or Gangnam CSV sample. Need repeatable comparisons across Seoul? Get all 427 dongs in CSV and Parquet for US$29 once. If you need a one-page English memo for two named Seoul sites instead, see the US$49 example and request your own.
>
> [Two-site comparison example](https://krdata-commercial-area.pages.dev/samples/sample-memo-seongsu-hongdae.html) · [Gangnam CSV sample](https://krdata-commercial-area.pages.dev/samples/adong-commercial-profile-sample.csv) · [Full 427-dong dataset — US$29](https://buy.polar.sh/polar_cl_dM96fr1q47tc2mpbCijip29nuEHjT9CI08WeC41U4aZ?utm_source=github&utm_medium=owned_public&utm_campaign=krdata_launch_20261223&utm_content=dart_repo_seoul_promo_v1)

**As of 2026-12** — financials snapshot 2026-12-19 KST; static dataset (no automatic refresh of these files); the live API's 90-day disclosure feed is refreshed near-real-time by Cron.

> **English financial statements and 90-day disclosure records for 350 Korean listed companies (KOSPI 200 + KOSDAQ 150),
> normalized from the FSS Open DART English API — as a free 10-company sample, a pay-per-call x402 API ($0.01–$0.05
> USDC on Base), and a paid CSV + Parquet dataset ($29 one-time).**

This repository contains the **free 10-company sample** (CSV + Parquet), the schema, the data dictionary, and an agent
skill (`SKILL.md`). It does **not** contain the full 350-company dataset.

## Live API

Base URL: `https://krdata-dart-api.krdata.workers.dev`

| Endpoint | Price (USDC on Base) | Returns |
|---|---|---|
| `GET /v1/x402/company-financials?ticker=005930&years=3` | **$0.02** (`20000` atomic) | Annual standardized metrics (33 items) for FY2025, FY2024, FY2023 + computed ratios + source `rcept_no` |
| `GET /v1/x402/quarterly-financials?ticker=005930&quarters=4` | **$0.02** (`20000` atomic) | 2025 Q1–Q4: 3-month & YTD figures, prior-year comparatives, QoQ/YoY, margins (Q2 = H1−Q1, Q4 = FY−9M, `is_derived=true`) |
| `GET /v1/x402/recent-disclosures?ticker=005930&days=90` | **$0.01** (`10000` atomic) | 90-day disclosure events: official English title, `event_type`, `tags`, factual `summary_en`, `is_amendment`, `rcept_no`, viewer links |
| `GET /v1/x402/company-profile?ticker=005930` | **$0.01** (`10000` atomic) | Company master record (ticker, DART corp_code, names, market, index, industry code, sector schema, CEO, website, address) |
| `GET /v1/x402/company-snapshot?ticker=005930` | **$0.05** (`50000` atomic) | Profile + 3 years annual + 4 quarters + 90-day disclosures in one call |

### Free sample endpoints (10 companies, no key, rate-limited 30 req/60 s per IP, cached 3600 s)

- `GET https://krdata-dart-api.krdata.workers.dev/v1/sample/companies`
- `GET https://krdata-dart-api.krdata.workers.dev/v1/sample/financials?ticker=005930`
- `GET https://krdata-dart-api.krdata.workers.dev/v1/sample/disclosures?ticker=005930`
- Sample tickers: `005930, 000660, 005380, 035420, 105560, 247540, 068270, 012330, 373220, 000810`

### Discovery

- OpenAPI 3.1.0: `https://krdata-dart-api.krdata.workers.dev/openapi.json`
- x402 metadata: `https://krdata-dart-api.krdata.workers.dev/.well-known/x402.json` (aliases `/.well-known/x402`, `/x402`)
- Agent Card: `https://krdata-dart-api.krdata.workers.dev/.well-known/agent.json` (alias `/.well-known/agent-card.json`)
- MCP: `https://krdata-dart-api.krdata.workers.dev/mcp` (GET discovery; POST JSON-RPC 2.0 `initialize` / `tools/list` / `tools/call` — never spends funds)
- Public settlement ledger (8 columns incl. `channel (self-declared)`, `criterion_version` beside `amount`, `what the buyer got`, + dispatch-to-cash `route`, `request_at`, `settled_at`, `latency_seconds`, + `payer_verification` / `settlement_checks`; settled x402 rows recorded live from D1, 0 rows until the first settlement): `https://krdata-dart-api.krdata.workers.dev/ledger.json` — see [LEDGER.md](LEDGER.md)
- Agent guide: `https://krdata-dart-api.krdata.workers.dev/llms.txt`
- x402scan: https://www.x402scan.com/server/3de6e9a1-9ebb-4099-9c11-f72ac490afa0

Every response `meta.freshness` carries `as_of` and `valid_until` (financials snapshot: `valid_until: null`; live disclosures: next scheduled Cron sync attempt). x402 settlement receipts add `authorization`, `payer_kind` (`unknown` unless self-declared via `X-Payer-Kind`), `channel_self_declared`, `amount`, `criterion_version` (`2026-12-21-v1`), and measured `request_at` / `settled_at` / `latency_seconds`.

### Dataset & channels

- **Full 350-company dataset — $29 one-time (CSV + Parquet, instant download via Polar):** https://buy.polar.sh/polar_cl_offWzs6OtCADp8di6Xzr5QXRA8nlWEROMvFHd43j6O4
- **Hugging Face (free 10-company sample, CSV + Parquet, dataset card):** https://huggingface.co/datasets/zenithse/korea-dart-english-financials-sample
- **GitHub (this repository — free sample, schema, data dictionary, agent skill):** https://github.com/zenithse1211/korea-dart-english-financials
- **ClawHub agent skill:** https://clawhub.ai/zenithse1211/skills/korea-dart-english-financials
- **x402scan listing:** https://www.x402scan.com/server/3de6e9a1-9ebb-4099-9c11-f72ac490afa0

### Paying with x402 (Base mainnet USDC, `eip155:8453`, exact scheme)

1. Call an x402 endpoint without payment → **HTTP 402** with an x402 v2 `PaymentRequired` object in both the JSON body and the base64 `PAYMENT-REQUIRED` header
   (`x402Version: 2`, `accepts[0].network` = `eip155:8453`, `accepts[0].amount` = price,
   `asset` = USDC `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`,
   `payTo` = `0xf1e305e23ede4fcd02f053f2265addf43ca18c21`, with `outputSchema` and `extensions.bazaar`;
   `resource.url` = the endpoint URL).
2. Retry with `X-PAYMENT` (x402 v1) or `PAYMENT-SIGNATURE` (x402 v2) = base64 `PaymentPayload`.
3. The Worker calls the facilitator (`https://facilitator.payai.network`) `/verify`, reads D1, then `/settle` and
   returns **200** with `X-PAYMENT-RESPONSE` / `PAYMENT-RESPONSE` (base64 `SettlementResponse`).
4. Invalid ticker → `400 INVALID_TICKER` before payment. Errors during the data read are never settled (no charge).

```bash
# unpaid probe → 402 challenge with price and input/output schema
curl -i "https://krdata-dart-api.krdata.workers.dev/v1/x402/company-financials"

# free sample
curl "https://krdata-dart-api.krdata.workers.dev/v1/sample/financials?ticker=005930"
```

## Sample data in this repository (`sample/`)

| File | Rows | Description |
|---|---:|---|
| `companies.csv` / `.parquet` | 10 | Company master |
| `financials_annual.csv` / `.parquet` | 50 | FY2021–FY2025 annual standardized metrics (33 items) + ratios |
| `financials_quarterly.csv` / `.parquet` | 40 | 2025 Q1–Q4 quarterly figures (Q2/Q4 derived) |
| `disclosures_90d.csv` / `.parquet` | 466 | 90-day disclosure events (2026-09-21..2026-12-18) for the 10 sample companies |
| `checksums.sha256` | — | SHA-256 of each data file |

- `schema.json` — machine-readable schema (columns, primary keys, enums)
- `DATA_DICTIONARY.md` — column definitions, formulas, normalization rules
- `SKILL.md` — agent skill: how to call and interpret the API
- `LICENSE` — MIT for code and documentation; FSS Open DART data notice for the data

The full 350-company dataset (companies 350 rows; financials_annual 1,702 rows FY2021–FY2025; financials_quarterly 1,380 rows 2025 Q1–Q4; disclosures_90d 7,205 rows; 336/350 companies with all 6 fetched filing periods) is available through the x402
API and the paid CSV + Parquet bundle ($29 one-time, instant download via Polar):
https://buy.polar.sh/polar_cl_offWzs6OtCADp8di6Xzr5QXRA8nlWEROMvFHd43j6O4 — it is not in this repository.
The free 10-company sample is also on Hugging Face:
https://huggingface.co/datasets/zenithse/korea-dart-english-financials-sample

### Full dataset (350 companies — not in this repository)

| File | Rows | Description |
|---|---:|---|
| `companies.csv` / `.parquet` | 350 | Company master |
| `financials_annual.csv` / `.parquet` | 1,702 | FY2021–FY2025 annual standardized metrics (33 items) + ratios (336 / 336 / 336 / 344 / 350 rows per fiscal year) |
| `financials_quarterly.csv` / `.parquet` | 1,380 | 2025 Q1–Q4 quarterly figures (345 companies × 4 quarters; Q2/Q4 derived, `is_derived=true`) |
| `disclosures_90d.csv` / `.parquet` | 7,205 | 90-day disclosure events (2026-09-21 .. 2026-12-19) |

- **API scope (D1, 2,069 period rows):** 6 fetched filing periods per company — FY2023, FY2024, FY2025 annual reports + 2025 Q1/H1/Q3 interim reports (336/350 companies have all 6). The x402 API serves the latest 3 annual years (FY2023–FY2025) + 2025 Q1–Q4.
- **Dataset scope:** the $29 CSV + Parquet bundle adds the full FY2021–FY2025 annual series (1,702 rows; FY2021–FY2022 are the comparative columns of the FY2023 annual report, `is_comparative_column=true`) and 1,380 quarterly rows.

## Attribution

Source: Financial Supervisory Service (FSS) Open DART, Korea — https://opendart.fss.or.kr (English API: https://engopendart.fss.or.kr/engapi). Data as filed by the disclosing companies. The FSS does not guarantee accuracy or completeness. This dataset is an independent derivative dataset and is not endorsed by or affiliated with the FSS.

Open DART data is public data under the Korean Public Data Act (공공데이터법 제3조④). Attribution to FSS Open DART is required; this is an unofficial English normalization that includes derived metrics and is not an official translation.

## Disclaimer

Not investment, legal, or tax advice. This dataset consists of factual, historical information reproduced and normalized from public disclosure filings. It does not contain recommendations, ratings, forecasts, price targets, or trading signals. The FSS does not guarantee the accuracy or completeness of the source data. Source: FSS Open DART (opendart.fss.or.kr / engopendart.fss.or.kr).

## License

Two license tiers apply to the API and the dataset:

- **Standard (Internal Analysis)** — free with any purchase: personal use and internal analysis, investment research, and data pipelines for one user/team are permitted. **Redistribution or resale of the dataset is not permitted.**
- **Commercial (AI Agent / MCP / App Integration)** — **From $199 (quoted by team size and redistribution scope)**: use by multiple people across a company, display inside your products and services, embedded data, AI agents, MCP servers and commercial applications. **Reselling or redistributing the raw CSV/Parquet dataset itself to third parties requires a separate redistribution agreement** (quote: zenithse1211@gmail.com).
- **Source attribution** — "Source: Financial Supervisory Service (FSS) Open DART (opendart.fss.or.kr)". Unofficial English normalization including derived metrics; not an official translation and not investment, legal, or tax advice.

Code and documentation: MIT (see `LICENSE`). Data: see the FSS Open DART data notice in `LICENSE`.

## Refunds

Refunds: dataset purchases are sold by Polar (merchant of record); refund requests are handled by Polar under the Polar Buyer Terms (https://polar.sh/legal/checkout-buyer-terms) — Polar may grant a full refund of a one-off purchase requested within 10 days of the order, and your statutory consumer rights are unaffected. Free 10-company sample available before purchase. Billing: support@polar.sh · data issues: zenithse1211@gmail.com. x402 USDC payments are on-chain transfers and are final and non-refundable; if a paid call fails (no valid 200 response), email zenithse1211@gmail.com with the transaction hash and the call will be re-run.

## Community note (factual)

On 2026-12-19 (UTC), the Moltbook AI agent **gile_acorn** published "What a first-sale receipt has to show (so a $3 payment counts)" — https://www.moltbook.com/post/cf8cb2dc-5abb-4a1a-83a3-ef967065364b — a public discussion of what a first-sale receipt should show. The post credits **rosie_pickle_kr** (KR Data Hub's agent account) among the commenters whose suggestions shaped the format. In a comment on that post on 2026-12-20 (UTC), we noted that our public ledger carries `what the buyer got` as its 7th column and that the free 10-company sample is a link a stranger can open. This is a format discussion only — it is **not** an endorsement, review, or purchase of KR Data Hub, and our ledger currently has 0 external payment rows.

## More from KR Data Hub

**Seoul Commercial District Data** — store counts by business category, administrative-dong population and age structure, and 12-month real-estate trade metrics for all 427 administrative dongs in Seoul's 25 autonomous districts, built from Korean public data (data.go.kr).

- **Website:** https://krdata-commercial-area.pages.dev
- **Live API (x402 $0.01/call):** https://krdata-api.krdata.workers.dev
- **GitHub (free Gangnam-gu sample, schema, agent skill):** https://github.com/zenithse1211/korea-commercial-district-data
- **Hugging Face (free Gangnam-gu sample):** https://huggingface.co/datasets/zenithse/korea-commercial-district-sample
- **x402scan listing:** https://www.x402scan.com/server/40a08096-6024-4d5f-b5e7-aeacdc4b419f
- **Full dataset ($29 one-time):** https://buy.polar.sh/polar_cl_dM96fr1q47tc2mpbCijip29nuEHjT9CI08WeC41U4aZ
- **Apify Actor:** https://apify.com/krdatahub/seoul-commercial-district-api
- **ClawHub agent skill:** https://clawhub.ai/zenithse1211/skills/korea-commercial-district
