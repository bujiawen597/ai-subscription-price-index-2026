# Data Dictionary — 2026 AI Subscription & API Token Price Index

License: **CC BY 4.0** · Files: `data/ai-subscription-price-index.csv`, `data/ai-subscription-price-index.json`

| Column | Type | Description |
| :--- | :--- | :--- |
| `snapshot_date` | string (YYYY-MM-DD) | Date of the dataset release |
| `category` | string | `consumer_subscription`, `api_billing_tier`, `api_token_rate`, or `anthropic_api_token_reference_only` |
| `vendor` | string | Official product vendor |
| `service` | string | Subscription tier or API model name |
| `billing_unit` | string | Billing cadence or token unit |
| `official_usd` | string | Vendor-published USD list price or rate (no reseller prices included) |
| `official_notes` | string | Key scope notes verified from primary documentation |
| `cbr_usd_rub` | number | Central Bank of Russia reference USD/RUB rate on snapshot date |
| `source_label` | string | Short label for the primary documentation source |
| `source_url` | string (URL) | Direct URL to primary vendor pricing or documentation page |
| `verified_at` | string (YYYY-MM-DD) | Date the primary source URL was last verified |
