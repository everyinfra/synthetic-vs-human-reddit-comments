# Synthetic AI vs. Human Subreddit Comments Detection Dataset

> Labeled corpus of AI-generated Reddit comments across 8 LLMs (`synthetic=1`, rule-compliance `label` 0/1) for synthetic content detection and moderation benchmarks — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-21,077-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)


> **Data Integrity Fix (2027-01-03 UTC)**: Rebuilt Parquet release, `data/sample_1k.csv`, and `data/schema.json` directly from upstream `kishanvavdara/synthetic-subreddit-comments` using strict RFC-4180 multiline CSV parsing (`21,077` rows × `7` columns, 0 column drift, 0 overflow `columnXX` fields). Note: all `21,077` rows have `synthetic=1` (generated across 8 LLMs for subreddit rule-compliance classification where `label` is `0`/`1`).

## Highlights

- **Ready-to-use ZSTD Parquet** (`21,077` total rows, `1.4 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/synthetic-vs-human-reddit-comments/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `synth_generated_subreddit_comments_21k.parquet` | 21,077 | 1.38 MB | [Download Parquet](https://github.com/everyinfra/synthetic-vs-human-reddit-comments/releases/download/v2026.12/synth_generated_subreddit_comments_21k.parquet) |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `synth_generated_subreddit_comments_21k.parquet` | 21,077 | 1.38 MB | subreddit, sub_description, rule_prompt, body, label |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/synthetic-vs-human-reddit-comments/releases/download/v2026.12/synth_generated_subreddit_comments_21k.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("synth_generated_subreddit_comments_21k.parquet")
```

## Schema Preview (`synth_generated_subreddit_comments_21k.parquet`)

| Column | Parquet Type |
| --- | --- |
| `subreddit` | `VARCHAR` |
| `sub_description` | `VARCHAR` |
| `rule_prompt` | `VARCHAR` |
| `body` | `VARCHAR` |
| `label` | `VARCHAR` |
| `synthetic` | `VARCHAR` |
| `gen_model` | `VARCHAR` |

## Query Live Updates Directly from AI Agents & API

Use these Parquet files for historical baselines, and query today's live incremental records straight via [EveryInfra Unified Data API & MCP](https://everyinfra.com/?ref=g3-gh-synred-b&utm_source=github&utm_medium=dataset&utm_campaign=synthetic-vs-human-reddit-comments) — Stream fresh live Reddit posts & comments for AI detection benchmarks via EveryInfra.

```bash
export EVERYINFRA_API_KEY="your_key"
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset kishanvavdara/synthetic-subreddit-comments and original public platform records) and enriched with reproducible refresh tooling._
