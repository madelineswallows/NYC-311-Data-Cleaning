# NYC 311 Service Requests — Data Cleaning

This repo cleans a 58k-row slice of NYC Open Data’s **311 Service Requests (2010–Present)** into an analysis-ready dataset, plus a couple of aggregates for fast charts.

> **Source:** NYC Open Data — “311 Service Requests (2010–Present)” (dataset id `erm2-nwe9`).

## What’s here
- **`Jupyter notebook/NYC_311_Jupyter_Notebook.ipynb`** — the end-to-end cleaning notebook (run top → bottom).
- **`data/raw/311_Service_Requests_from_2010_to_Present_20250828.csv`** — original export you cleaned.
- **`data/cleaned/311_clean.csv`** — full, cleaned dataset (CSV). If Parquet isn’t available locally, your notebook writes a fallback `311_clean.csv.gz` (kept alongside the full CSV).
- **`data/cleaned/311_clean_min.csv`** — trimmed subset for analysis/dashboards (most useful columns + derived fields).
- **`data/cleaned/311_clean_geocoded.csv`** — only rows with valid lat/long (map-ready).
- **`data/cleaned/agg_by_borough.csv`**, **`data/cleaned/agg_by_type_borough.csv`** — quick aggregates for bar charts.
- **`README.md`**, **`LICENSE`** — project docs.

## Cleaning highlights
- Standardized column names and string cleanup
- Robust datetime parsing localized to **America/New_York**
- ZIP normalization; NYC bounding-box filter for coordinates
- De-duplication by unique id (when present)
- Derived fields:
  - `is_open` (True when `closed_date` is missing)
  - `response_hours`, `response_days` (closed tickets only)
  - `age_days` (open tickets only, relative to run time)
  - `sla_miss` (closed after `due_date` when both exist)
- Optional sparse-column pruning and type optimization
- Portable save step (CSV + compressed CSV fallback; Parquet when available)

## Reproduce
1. Open **`Jupyter notebook/NYC_311_Jupyter_Notebook.ipynb`** in Jupyter.
2. **Kernel → Restart & Run All**.
3. Outputs will appear under **`data/cleaned/`**:
   - `311_clean.csv` (and `311_clean.csv.gz` if no Parquet engine is installed)
   - `311_clean_min.csv`, `311_clean_geocoded.csv`
   - `agg_by_borough.csv`, `agg_by_type_borough.csv`

### Optional: enable Parquet
If you want a Parquet file, install a writer and re-run the save cell:
```bash
# pick one engine
pip install pyarrow
# or
pip install fastparquet
```

## Quick checks (what “good” looks like)
- No negative response durations
- No “closed before created” rows
- ~98% rows with valid lat/lon after NYC bounding box
- `is_open` exactly equals `closed_date.isna()`
- No duplicate `unique_key` (when present)

## Suggested visuals
- **Map**: complaints by type (color), with `borough` and `status` filters (`data/cleaned/311_clean_geocoded.csv`)
- **Bar**: top complaint types by borough (`data/cleaned/agg_by_type_borough.csv`)
- **Bar**: median response days by borough (`data/cleaned/agg_by_borough.csv`)
- **KPIs**: % open, median response days overall and by borough

## Repo structure
```
NYC_311_Data_Cleaning/
├─ README.md
├─ LICENSE
├─ Jupyter notebook/
│  └─ NYC_311_Jupyter_Notebook.ipynb
└─ data/
   ├─ raw/
   │  └─ 311_Service_Requests_from_2010_to_Present_20250828.csv
   └─ cleaned/
      ├─ 311_clean.csv
      ├─ 311_clean_min.csv
      ├─ 311_clean_geocoded.csv
      ├─ agg_by_borough.csv
      └─ agg_by_type_borough.csv
```
