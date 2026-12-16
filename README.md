# CS:GO / CS2 Virtual Economy Skin Price History Dataset (2013–2026)

> Longitudinal Steam marketplace price history for CS:GO and CS2 skins across 13 years — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-10,675,502-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`10,675,502` total rows, `182.8 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/cs2-skin-market-price-history-2013-2026/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `daily_prices.parquet` | 10,675,502 | 182.78 MB | [Download Parquet](https://github.com/open-data-benchmarks/cs2-skin-market-price-history-2 |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `daily_prices.parquet` | 10,675,502 | 182.78 MB | source, market_hash_name, canonical_family_key, date, price_median |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/cs2-skin-market-price-history-2013-2026/releases/download/v2026.12/daily_prices.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("daily_prices.parquet")
```

## Schema Preview (`daily_prices.parquet`)

| Column | Parquet Type |
| --- | --- |
| `source` | `VARCHAR` |
| `market_hash_name` | `VARCHAR` |
| `canonical_family_key` | `VARCHAR` |
| `date` | `DATE` |
| `price_median` | `DOUBLE` |
| `price_mean` | `DOUBLE` |
| `price_min` | `DOUBLE` |
| `price_max` | `DOUBLE` |
| `volume` | `INTEGER` |
| `currency` | `VARCHAR` |
| `source_point_count` | `INTEGER` |
| `variant_role` | `VARCHAR` |
| `exterior` | `VARCHAR` |
| `stattrak` | `BOOLEAN` |
| `souvenir` | `BOOLEAN` |
| `weapon` | `VARCHAR` |
| `weapon_category` | `VARCHAR` |
| `skin_family` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-cs2skin-d&utm_source=github&utm_medium=dataset&utm_campaign=cs2-skin-market-price-history-2013-2026) for structured `steam` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset devynpruden/cs2-skin-price-history-2013-2026 and original public platform records) and enriched with reproducible refresh tooling._
