---
name: korea-dart-english-financials
description: English financial statement data and 90-day disclosure records for 350 Korean listed companies (KOSPI 200 + KOSDAQ 150), from the FSS Open DART English API. Use when a task needs Korean company financials (revenue, operating income, net income, assets, liabilities, equity, cash flow, ratios) or recent corporate disclosures in English — via x402 pay-per-call (USDC on Base) or the free 10-company sample.
license: MIT (skill document); data derived from FSS Open DART public data — license: Standard (internal analysis) + Commercial (AI agent / MCP / app integration), raw dataset resale or redistribution not permitted
---

# Korean DART English Financials & Disclosures API

**As of 2026-12** — financials snapshot 2026-12-19 KST; static dataset (no automatic refresh of these files); the live API's 90-day disclosure feed is refreshed near-real-time by Cron.

Base URL: `https://krdata-dart-api.krdata.workers.dev`

Data source: Financial Supervisory Service (FSS) Open DART English API (`https://engopendart.fss.or.kr/engapi`),
snapshot 2026-12-19 (KST). 350 companies: KOSPI 200 + KOSDAQ 150 (index membership as of 2026-12-11 KRX rebalance).
All figures are factual, historical, as filed. **Not investment, legal, or tax advice.**

Coverage: the x402 API serves the latest 3 annual years (FY2023–FY2025) and 2025 Q1–Q4 from D1 (2,069 period rows =
6 fetched filing periods per company: FY2023, FY2024, FY2025 annual reports + 2025 Q1/H1/Q3 interim reports; 336/350
companies have all 6). The $29 CSV + Parquet dataset covers the full FY2021–FY2025 annual series (1,702 rows) and
2025 Q1–Q4 quarterly (1,380 rows), plus 7,205 disclosure events (2026-09-21..2026-12-19).

## License & refunds

- **Standard (Internal Analysis)** — free with any purchase: personal use and internal analysis, investment research, and data pipelines for one user/team are permitted. **Redistribution or resale of the dataset is not permitted.**
- **Commercial (AI Agent / MCP / App Integration)** — **From $199 (quoted by team size and redistribution scope)**: use by multiple people across a company, display inside your products and services, embedded data, AI agents, MCP servers and commercial applications. **Reselling or redistributing the raw CSV/Parquet dataset itself to third parties requires a separate redistribution agreement** (quote: zenithse1211@gmail.com).
- **Source attribution** — "Source: Financial Supervisory Service (FSS) Open DART (opendart.fss.or.kr)". Unofficial English normalization including derived metrics; not an official translation and not investment, legal, or tax advice.
- **Refunds** — dataset purchases are sold by Polar (merchant of record); refund requests are handled by Polar under the Polar Buyer Terms (https://polar.sh/legal/checkout-buyer-terms) — Polar may grant a full refund of a one-off purchase requested within 10 days of the order, and your statutory consumer rights are unaffected. Free 10-company sample available before purchase. Billing: support@polar.sh · data issues: zenithse1211@gmail.com. x402 USDC payments are on-chain transfers and are final and non-refundable; if a paid call fails (no valid 200 response), email zenithse1211@gmail.com with the transaction hash and the call will be re-run.

## Endpoints

### Free sample (10 companies; no key; 30 req / 60 s per IP; cached 3600 s)
- `GET /v1/sample/companies` — the 10 sample companies.
- `GET /v1/sample/financials?ticker=005930` — annual (FY2025–FY2023) + quarterly (2025 Q4–Q1) for a sample ticker.
- `GET /v1/sample/disclosures?ticker=005930` — 90-day disclosure events for a sample ticker.
- Sample tickers: `005930, 000660, 005380, 035420, 105560, 247540, 068270, 012330, 373220, 000810`.
- A ticker outside the sample returns `404 NOT_IN_FREE_SAMPLE` with the sample ticker list.

### Paid x402 endpoints (Base mainnet USDC, `eip155:8453`, exact scheme)
| Endpoint | Price | Params | Use it for |
|---|---|---|---|
| `GET /v1/x402/company-financials` | $0.02 (`20000`) | `ticker` (required, 6-digit KRX code), `years` (1–3, default 3) | 3 years of annual standardized metrics + ratios |
| `GET /v1/x402/quarterly-financials` | $0.02 (`20000`) | `ticker`, `quarters` (1–4, default 4) | 2025 quarterly 3-month/YTD, QoQ/YoY, margins |
| `GET /v1/x402/recent-disclosures` | $0.01 (`10000`) | `ticker`, `days` (1–90, default 90) | 90-day tagged disclosure events |
| `GET /v1/x402/company-profile` | $0.01 (`10000`) | `ticker` | Company master record |
| `GET /v1/x402/company-snapshot` | $0.05 (`50000`) | `ticker`, `years`, `quarters`, `days` | Everything in one call (cheapest full view) |

Payment: `asset` USDC `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`, `payTo` `0xf1e305e23ede4fcd02f053f2265addf43ca18c21`,
facilitator `https://facilitator.payai.network`.

### How to pay (x402)
1. Request the endpoint without payment → `402`. The JSON body and the base64 `PAYMENT-REQUIRED` header carry the same
   x402 v2 `PaymentRequired` object (`x402Version: 2`, `accepts[0].network: "eip155:8453"`, `amount`, `asset`, `payTo`,
   `outputSchema`, `extensions.bazaar`; `resource.url` = the endpoint URL).
2. Send the payment proof in `X-PAYMENT` (v1) or `PAYMENT-SIGNATURE` (v2): base64 `PaymentPayload`.
3. Success → `200` JSON + `X-PAYMENT-RESPONSE` / `PAYMENT-RESPONSE` (base64 `SettlementResponse`).
4. Parameter errors (`400 INVALID_TICKER`, `INVALID_PARAMETER`, `MISSING_PARAMETER`) are returned before any payment.
   A missing ticker on a paid route returns the `402` challenge (probe-friendly).

Discovery: `GET /openapi.json` (OpenAPI 3.1.0), `GET /.well-known/x402.json`, `GET /llms.txt`.
x402scan listing: https://www.x402scan.com/server/3de6e9a1-9ebb-4099-9c11-f72ac490afa0

## Dataset & channels

- **Full 350-company dataset — $29 one-time (CSV + Parquet, instant download via Polar):**
  https://buy.polar.sh/polar_cl_offWzs6OtCADp8di6Xzr5QXRA8nlWEROMvFHd43j6O4
- **Hugging Face (free 10-company sample, CSV + Parquet):** https://huggingface.co/datasets/zenithse/korea-dart-english-financials-sample
- **GitHub (free sample, schema, data dictionary, this skill):** https://github.com/zenithse1211/korea-dart-english-financials
- **ClawHub agent skill:** https://clawhub.ai/zenithse1211/skills/korea-dart-english-financials
- **x402scan listing:** https://www.x402scan.com/server/3de6e9a1-9ebb-4099-9c11-f72ac490afa0

### When the user wants the whole dataset

If the user needs all 350 companies (not just the 10 sample tickers), offer two options: the live x402 API per call
($0.01–$0.05 USDC on Base) or the one-time $29 CSV + Parquet bundle on Polar (link above). Ask the user before paying;
never pay automatically.

## Response highlights

- Common meta: `meta.attribution` = "Source: Financial Supervisory Service (FSS) Open DART, Korea …", `meta.disclaimer` =
  "Not investment, legal, or tax advice …", `meta.schema` = `dart-en-v1`.
- `company-financials.annual[]`: `period` (`FY2025`…), `basis` (`CFS`/`OFS`), `sector_schema` (`non_financial` /
  `financial` / `insurance`), headline integers in KRW (`revenue`, `operating_income`, `net_income`, `total_assets`,
  `total_liabilities`, `total_equity`, `operating_cash_flow`), `metrics` (33 items with `value`, `prior`, `prior2`,
  `account_id`, `account_nm`), `ratios` (`operating_margin_pct`, `net_margin_pct`, `gross_margin_pct`, `revenue_yoy_pct`,
  `operating_income_yoy_pct`, `net_income_yoy_pct`, `roe_pct`, `roa_pct`, `debt_to_equity_pct`, `current_ratio_pct`,
  `free_cash_flow`), `in_report_ratios`, `source {rcept_no, filed_at, url_en, url_kr}`.
- `quarterly-financials.quarterly[]`: `period` (2025Q1..Q4, newest first), `is_derived` (true for Q2 = H1 − Q1 and
  Q4 = FY − 9M), `reported_in` (the filing that carried the data), `*_3m`, `*_ytd`, `*_prior_year_3m`, `*_prior_year_ytd`,
  `*_yoy_pct`, `*_qoq_pct`, `*_margin_3m_pct`, balance-sheet items, cash-flow YTD items, `source`.
- `recent-disclosures`: `window {start, end, requested_days, effective_start}`, `count`, `counts_by_type`, `events[]` with
  `date`, `event_type`, `tags`, `is_amendment`, `title_en`, `summary_en`, `rcept_no`, `url_en`, `url_kr`.
- Financial-sector companies (`sector_schema=financial`, 14 of 350) have `revenue: null` (no IFRS Revenue line);
  insurers use IFRS 17 `Insurance revenue` as `revenue`.
- Ratios are arithmetic values computed from filed figures; `null` when a denominator is null or zero.
  They are not forecasts, ratings, target prices, or recommendations.

## Error codes

| HTTP | code | Meaning |
|---:|---|---|
| 400 | `MISSING_PARAMETER` / `INVALID_PARAMETER` / `INVALID_TICKER` | Bad or missing query parameter (no charge) |
| 402 | (x402 challenge) | Payment required / verification or settlement failed |
| 404 | `NOT_FOUND` / `NOT_IN_FREE_SAMPLE` | Ticker not in paid data / not in the 10-company free sample |
| 429 | `RATE_LIMITED` | Free sample limit (30 req / 60 s per IP); upgrade hint in the body |
| 405 | `METHOD_NOT_ALLOWED` | Only GET/HEAD/OPTIONS |

## More from KR Data Hub

**Seoul Commercial District Data** — store counts by business category, administrative-dong population and age structure,
and 12-month real-estate trade metrics for all 427 administrative dongs in Seoul's 25 autonomous districts.

- Website: https://krdata-commercial-area.pages.dev
- API (x402 $0.01/call): https://krdata-api.krdata.workers.dev
- GitHub (free Gangnam-gu sample): https://github.com/zenithse1211/korea-commercial-district-data
- Hugging Face (free Gangnam-gu sample): https://huggingface.co/datasets/zenithse/korea-commercial-district-sample
- x402scan listing: https://www.x402scan.com/server/40a08096-6024-4d5f-b5e7-aeacdc4b419f
- Full dataset ($29 one-time): https://buy.polar.sh/polar_cl_dM96fr1q47tc2mpbCijip29nuEHjT9CI08WeC41U4aZ
- Apify Actor: https://apify.com/krdatahub/seoul-commercial-district-api
- ClawHub agent skill: https://clawhub.ai/zenithse1211/skills/korea-commercial-district

## Practical agent task examples

1. **Check Samsung Electronics (`005930`) latest disclosures (90-day rolling feed, 1-min weekday Cron)**:
   - Free sample check: `GET https://krdata-dart-api.krdata.workers.dev/v1/sample/disclosures?ticker=005930`
   - Paid x402 ($0.01): `GET https://krdata-dart-api.krdata.workers.dev/v1/x402/recent-disclosures?ticker=005930&days=90`
2. **Compare a company's quarterly revenue across periods**:
   - Free sample check: `GET https://krdata-dart-api.krdata.workers.dev/v1/sample/financials?ticker=005930`
   - Paid x402 ($0.02): `GET https://krdata-dart-api.krdata.workers.dev/v1/x402/quarterly-financials?ticker=005930&quarters=4` (inspect `is_derived` before citing derived Q2/Q4 figures)
3. **Collect 90-day disclosures for a specific sector / market**:
   - Pick target tickers from the dataset `companies` table (CSV/Parquet) or start from `/v1/sample/companies` (free 10-company sample), then fetch `GET /v1/x402/recent-disclosures?ticker={code}&days=90` ($0.01) for each target company.
4. **Verify whether a filing is a correction / restatement (`is_amendment`)**:
   - Inspect `is_amendment: true` and `event_type` / `tags` inside `/v1/x402/recent-disclosures?ticker={code}` (a corrected filing's title starts with `[Corrected …]`).
5. **Generate standardized financial ratios JSON for a target company**:
   - Fetch `GET /v1/x402/company-financials?ticker={code}&years=3` ($0.02) or the full bundle `GET /v1/x402/company-snapshot?ticker={code}` ($0.05) to compute operating margin (`operating_income / revenue`), debt-to-equity (`total_liabilities / total_equity`), and YoY growth in clean English JSON.
6. **Error handling (400 vs 402) & freshness boundary**:
   - `400 INVALID_TICKER` / `INVALID_PARAMETER` / `MISSING_PARAMETER`: validation failed **before** payment — fix the ticker/query without spending USDC.
   - `402 PAYMENT-REQUIRED`: sign the Base USDC payment header and retry; verify the `PAYMENT-RESPONSE` receipt.
   - **Freshness**: Disclosures auto-sync via the Open DART Cron (1-min weekdays 07:00–20:00 KST, 15-min nights/weekends); financial statements & the Polar `$29` ZIP are static point-in-time snapshots (FY2021–FY2025 annual; API returns the latest 3 years FY2023–FY2025).

## Attribution required when reporting results

> Source: Financial Supervisory Service (FSS) Open DART, Korea. Data as filed by the disclosing companies; the FSS does
> not guarantee accuracy or completeness. Open DART data is public data under the Korean Public Data Act (공공데이터법 제3조④).
> Not investment, legal, or tax advice.
