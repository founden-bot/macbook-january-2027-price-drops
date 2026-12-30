# 2027 Global MacBook Street Prices & Unified Memory Open Dataset (29 Countries)

**Source:** [BuyMacbook.co Open Data](https://buymacbook.co/data)
**License:** CC BY 4.0 (attribution to BuyMacbook.co)
**Snapshot Date:** 2026-12-30 (live daily updates available at [https://buymacbook.co/feeds/catalog.csv](https://buymacbook.co/feeds/catalog.csv) and via keyless MCP / OpenAPI)

## Overview

This open dataset contains **49,884 live, in-stock Apple Silicon Mac listings** aggregated into **10,296 exact configuration price records** across **29 countries** and **5,584 unified-memory (24GB to 128GB RAM) Local-LLM cost-per-GB benchmark records**.

Every record is normalized by exact Apple model family, chip generation (M1 through M6 and A18 Pro MacBook Neo), unified memory (GB), SSD storage (GB), condition (`new`, `refurbished`, `used`), local currency, and USD equivalent.

## Files Included

1. `macbook-global-street-prices-2027.csv` (10,296 rows): Exact configuration street prices (`min_local_price`, `median_local_price`, `min_usd`, `median_usd`, `sellers`, `listings`) grouped by country, model, chip, RAM, storage, and condition.
2. `macbook-country-market-summary-2027.csv` (29 rows): Country-level listing volume, distinct seller counts, condition breakdown, and lowest verified USD street prices for MacBook Air 13-inch M5 (new), MacBook Air 13-inch M4 (refurbished), and MacBook Pro 14-inch M5 Pro (new).
3. `mac-unified-memory-local-llm-prices-2027.csv` (5,584 rows): Unified-memory cost-per-GB (`usd_per_gb_ram`) across 24GB, 32GB, 36GB, 48GB, 64GB, 96GB, and 128GB Macs for developers running local LLMs (Ollama, llama.cpp, MLX).

## Top 12 Markets in This Snapshot

| Country | Currency | Live Listings | Distinct Sellers | New | Refurbished | Air 13 M5 New (Min USD) | Air 13 M4 Refurb (Min USD) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| DE | EUR | 8055 | 23 | 1509 | 2987 | $973.24 | $1030.33 |
| US | USD | 5592 | 41 | 2278 | 2447 | $1000.00 | $899.00 |
| NL | EUR | 3958 | 39 | 577 | 2383 | $1069.50 | $1104.10 |
| ES | EUR | 3573 | 16 | 316 | 2670 | $991.57 | $1030.33 |
| IT | EUR | 3563 | 18 | 220 | 3019 | $1069.50 | $1030.33 |
| FR | EUR | 3277 | 17 | 392 | 2379 | $991.57 | $918.21 |
| AT | EUR | 3238 | 10 | 611 | 2043 | $1152.05 | $1082.18 |
| BE | EUR | 2248 | 16 | 380 | 1597 | $1252.79 | $1160.03 |
| GB | GBP | 2087 | 26 | 319 | 1214 | $1212.99 | $951.16 |
| SE | SEK | 2072 | 9 | 126 | 1715 | $1318.76 | $1160.22 |
| PT | EUR | 1963 | 6 | 155 | 1266 | $991.57 | $1118.10 |
| IE | EUR | 1952 | 8 | 91 | 1486 | $1279.44 | $1105.66 |

## Live API, MCP Server & Reference Links

- **Live Open Data Hub & CSV/JSON Feeds:** https://buymacbook.co/data
- **Country Street-Price Comparisons (US, UK, DE, FR, NL, CA, AU, IE, BE, ES, IT):** https://buymacbook.co/macbook-price-by-country/united-states
- **Local LLM Unified Memory Comparison:** https://buymacbook.co/for/local-llms
- **Q1 2027 Business MacBook Deals & Tax/VAT Guide:** https://buymacbook.co/deals/q1-2027-business-macbook-deals
- **OpenAPI 3.1 Specification (Keyless):** https://buymacbook.co/openapi.json
- **Remote Streamable HTTP MCP Server (v1.6.0, 10 read-only tools, no API key required):** https://buymacbook.co/api/mcp

## Citation

> BuyMacbook.co (2026-12-30). *2027 Global MacBook Street Prices & Unified Memory Open Dataset (29 Countries).* CC BY 4.0. https://buymacbook.co/data
