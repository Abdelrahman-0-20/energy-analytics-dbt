# Energy Analytics dbt Pipeline

[![ELT pipeline](https://github.com/Abdelrahman-0-20/energy-analytics-dbt/actions/workflows/ci.yml/badge.svg)](https://github.com/Abdelrahman-0-20/energy-analytics-dbt/actions/workflows/ci.yml) [![dbt docs](https://img.shields.io/badge/docs-dbt%20lineage-blue)](https://abdelrahman-0-20.github.io/energy-analytics-dbt/) [![Live demo](https://img.shields.io/badge/live%20demo-streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://energy-analytics-dbt-pactrkas7ao69jwbh6ykhg.streamlit.app) [![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square)](https://www.getdbt.com/) [![DuckDB](https://img.shields.io/badge/DuckDB-yellow?style=flat-square)](https://duckdb.org/)

Project #3 of a [data engineering portfolio](https://github.com/Abdelrahman-0-20/api-ingestion-pipeline) (companions: [API ingestion pipeline](https://github.com/Abdelrahman-0-20/api-ingestion-pipeline) · [analytics engineering pipeline](https://github.com/Abdelrahman-0-20/analytics-engineering-pipeline)).

**ELT done the modern way:** public [OWID energy data](https://github.com/owid/energy-data) (314 entities x 130 metrics, 1900-2025) → pinned raw layer in **DuckDB** → **dbt** models across staging → intermediate → marts → **46 data tests** → scheduled by **GitHub Actions** → **dbt docs** with lineage published to **GitHub Pages** → Streamlit dashboard over the gold layer. No API keys, no cloud accounts, no services to run.

**Live demo:** [energy-analytics-dbt-pactrkas7ao69jwbh6ykhg.streamlit.app](https://energy-analytics-dbt-pactrkas7ao69jwbh6ykhg.streamlit.app) · **dbt lineage docs:** [abdelrahman-0-20.github.io/energy-analytics-dbt](https://abdelrahman-0-20.github.io/energy-analytics-dbt/)

## Table of Contents

- [Overview](#overview)
- [Highlights](#highlights)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [dbt Project Tour](#dbt-project-tour)
- [Data Quality](#data-quality-tests-are-evidence-not-decoration)
- [Design Decisions](#design-decisions)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Community and Support](#community-and-support)
- [Author](#author)

## Overview

This project builds a reproducible ELT pipeline for global energy data. Raw OWID files are pinned to upstream commit SHAs, loaded into DuckDB under a 50-column data contract, modeled in dbt (staging → intermediate → marts), tested with 46 data tests and freshness checks, and served through a Streamlit dashboard over the gold layer.

## Highlights

- **At a glance:** 23,377 entity-years · 314 entities (220 countries) · 9 dbt models · 46 data tests + 2 freshness checks green in ~3 seconds · loader rerun is byte-identical (ingest log: `unchanged`) · second `dbt build` changes **zero** rows across all 8 tables (CI enforces this) · 50-column data contract on the raw layer.
- Incremental `fct_energy_year` model with merge on surrogate key; `--full-refresh` when history is revised.
- Wide-to-long unpivot in `int_energy_long`, generated from an explicit Jinja column map.
- Clickable dbt lineage published to GitHub Pages.
- CSV-first dashboard: CI exports gold marts, so Streamlit Cloud needs no database.

## Architecture

```text
data/raw/*.csv                 pinned to upstream commit SHAs, fetched once
        |  src/fetch.py — idempotent download (atomic .part -> rename)
        v
raw_energy 23,377x130   raw_countries 249x11   ingest_log (insert-once)
        |  src/load.py — CREATE OR REPLACE (byte-identical rerun)
        |  +-- data contract: refuses any file missing one of 50 required columns
        v
dbt sources (freshness: warn 7d / error 30d on _ingested_at)
        |
        +-- staging/      stg_energy · stg_countries              (views)
        +-- intermediate/ int_energy_long  — 9 sources unpivoted via macro
        +-- marts/        dim_entities · dim_years                (tables)
                        fct_energy_year   <- incremental, merge on surrogate key
                        mart_energy_mix · mart_renewable_transition
                        mart_energy_snapshot
        |
        +-- 46 data tests + 4 singular tests (reconciliation, referential
        |   integrity, coverage guard, vetted allow-list)
        +-- dbt docs -> GitHub Pages (clickable lineage graph)
        +-- dashboard/app.py — Streamlit, reads marts.* only
        +-- scripts/prove_idempotency.py — CI reruns dbt build, diffs counts
```

## Prerequisites

- Python 3.11+
- dbt with the DuckDB adapter (installed via `requirements.txt`)
- No API keys, cloud accounts, or services to run.

## Quick Start

All commands run from the repo root — the loader and dbt must share one warehouse path, so dbt is pointed at `dbt/` explicitly:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

python -m src.pipeline                  # fetch (pinned, idempotent) -> raw tables
python -m pytest -q                     # 10 loader tests: contract, idempotency, drift

dbt deps --project-dir dbt --profiles-dir dbt
dbt build --project-dir dbt --profiles-dir dbt        # 9 models + 46 tests
python scripts/prove_idempotency.py     # rerun must change nothing (CI enforces)
dbt source freshness --project-dir dbt --profiles-dir dbt

dbt docs generate --project-dir dbt --profiles-dir dbt
dbt docs serve --project-dir dbt --profiles-dir dbt   # lineage at localhost:8080

streamlit run dashboard/app.py          # gold layer only
python -m src.export_marts              # publish gold marts as CSVs (CI does this too)
```

**Deploying the dashboard?** `warehouse/*.duckdb` is gitignored (it is a build artifact), so Streamlit Community Cloud would never see it. CI exports the dashboard's gold marts to `dashboard/data/*.csv` and commits them back with `[skip ci]`; the app reads CSVs when the warehouse is absent and the live warehouse when present. Connect the repo on [share.streamlit.io](https://share.streamlit.io) and it just works.

## dbt Project Tour

| Layer | Model | What it proves |
|---|---|---|
| staging | `stg_energy` | 130 raw columns → typed, renamed, explicit contract in SQL |
| staging | `stg_countries` | hyphenated ISO columns made SQL-safe |
| intermediate | `int_energy_long` | wide → long unpivot generated from a Jinja column map |
| marts | `dim_entities` | 314 entities classified (country / historical state / aggregate) via **vars** |
| marts | `dim_years` | 1900-2025 spine with a decade axis |
| marts | `fct_energy_year` | **incremental** merge on `entity_year_sk`; `--full-refresh` for history revisions |
| marts | `mart_energy_mix` | long form (93,084 rows) for stacked charts |
| marts | `mart_renewable_transition` | renewable share + fossil share by entity-year |
| marts | `mart_energy_snapshot` | latest year per country + per-capita rank |

## Data Quality: Tests Are Evidence, Not Decoration

Every threshold was measured on the pinned release before being asserted:

- `assert_energy_shares_reconcile` — the 9 source consumptions must sum within ±5% of reported primary energy (measured: min 95.6%, max 102.9%, **0 outliers in 6,379** entity-years)
- `assert_full_country_coverage` — ≥200 distinct countries must survive the load (measured: 220) → catches truncated upstream files
- `assert_iso_codes_resolve` — every ISO code must exist in the reference data, except vetted withdrawn codes (`ANT`, Netherlands Antilles, dissolved 2010)
- `assert_vetted_unclassified_countries` — rows with no UN M49 region must match the allow-list (Antarctica, Taiwan)
- `expect_value_between` — a **custom generic test** that skips NULLs: sparse metrics are legitimate, out-of-range values are not

## Design Decisions

| Decision | Why |
|---|---|
| Upstream pinned to commit SHAs | reproducible builds; you bump the pin deliberately, drift cannot break CI silently |
| 50-column contract checked in the loader | schema drift must alert at load time, never corrupt gold |
| Raw = `CREATE OR REPLACE` + insert-once ingest log | rerunning is byte-identical: same tables, same `_ingested_at` |
| Explicit Jinja column map for the unpivot | upstream is inconsistent — the trap lives in exactly one place |
| `fct` incremental + `on_schema_change: sync_all_columns` | new release years merge in; new columns follow; revisions need `--full-refresh` |
| Entity classification as dbt **vars** | curated lists are data, not code — tune without touching SQL |
| `generate_schema_name` macro | plain `staging`/`marts` schemas instead of `main_staging` noise |
| Idempotency proof as a CI step | "rerun-safe" is enforced, not claimed |
| Reconciliation test with measured tolerance | a data-quality gate with a number you can defend in an interview |

## Roadmap

- `snapshots` (SCD 2) for entity metadata across releases
- Alerting when a freshness or data-quality gate fails
- SQLMesh comparison layer on the same raw inputs

## Contributing

Contributions are welcome. To propose a change:

1. Open an issue first to describe the problem and your approach.
2. Fork the repository and create a feature branch.
3. Keep `python -m pytest -q` and `dbt build` green; do not add rows or break the idempotency proof.
4. If you change source columns, update the 50-column contract and the Jinja column map together.
5. Update this README and the lineage docs when the model graph changes.

## Community and Support

- **Questions:** open an issue with what you expected, what happened, and the relevant `dbt` or test output.
- **Bugs:** include the model name, the upstream file version (commit SHA), and the failing test name.
- **Ideas:** open an issue first; keep changes reproducible (pinned inputs, byte-identical reruns).
- Be respectful and keep discussions focused. Energy data is public (OWID) — do not commit warehouse files or private data.

## Author

Abdelrahman Shaban — [GitHub](https://github.com/Abdelrahman-0-20) · [Portfolio](https://portfolio-website-red-one-18.vercel.app)
