# Data Dictionary — AI Subscription & API Token Price Index (CC BY 4.0)

- **Maintainer**: Admall AI (`admallai.com`)
- **License**: Creative Commons Attribution 4.0 International ([CC BY 4.0](./LICENSE))
- **Files**:
  - `data/ai-subscription-price-index.csv` — flat tabular export (UTF-8, RFC 4180 CSV)
  - `data/ai-subscription-price-index.json` — structured JSON export including FX and payment benchmarks
- **Update Cadence**: Weekly snapshot (every Saturday; ad-hoc updates on major official vendor price releases).

## CSV Column Definitions

| Column | Type | Description |
| :--- | :--- | :--- |
| `snapshot_date` | ISO Date (`YYYY-MM-DD`) | Date the consolidated dataset snapshot was published. |
| `category` | Enum | `subscription_or_api` or `anthropic_api_token_reference_only`. |
| `vendor` | String | Official vendor name (`OpenAI`, `Google`, `Midjourney`, `SpaceX Super Intelligence LLC (Grok)`, `Anthropic`). |
| `service` | String | Official plan or model family name (e.g., `ChatGPT Plus`, `ChatGPT Pro 100 (formerly 5X)`, `GPT-6.3 Astra API`). |
| `tier_or_unit` | String | Billing cycle or token unit (monthly subscription, prepaid balance, or per 1M tokens). |
| `official_usd` | Number / String | Official vendor list price in USD as published on `official_source_url`. Blank if vendor requires live regional verification. |
| `official_billing_note` | String | Official scope, usage cap, or release note verified on `verified_at`. |
| `admall_usd` | Number / Blank | Admall AI USDT (TRC20) fulfillment price where offered; blank for reference-only or quote-only rows. |
| `admall_delivery_note` | String | Fulfillment format and delivery window, or explicit statement when not sold by Admall AI. |
| `cbr_usd_rub` | Number | Official Central Bank of the Russian Federation (CBR) USD/RUB reference exchange rate for the snapshot. |
| `official_source_label` | String | Human-readable label for the primary official vendor documentation. |
| `official_source_url` | URL | Direct official vendor pricing, rate-limit, or central bank documentation URL used to verify the row. |
| `verified_at` | ISO Date (`YYYY-MM-DD`) | Date the `official_source_url` was last checked. |

## Scope & Editorial Boundaries

1. **No Claude consumer subscription pricing**: Anthropic Claude Pro / Max / Ultra consumer subscription prices are intentionally omitted from this open dataset.
2. **Anthropic API token rates are informational only**: Token prices are compiled from `docs.anthropic.com` for developer cost modeling; Admall AI tops up OpenAI API only and does not offer Anthropic/Claude API top-ups.
3. **ChatGPT Pro tiers**: Covers ChatGPT Pro 100 (formerly 5X) and Pro 200 (formerly 20X) benchmarks.
4. **Independence**: Admall AI is an independent service and is not affiliated with OpenAI, Anthropic, Google, Midjourney, or SpaceXSI.
