# Office Blues — Misery Data

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20534485.svg)](https://doi.org/10.5281/zenodo.20534485) · [License: CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Open data on the cost of work. Three datasets, all derived from public sources, maintained by **[Office Blues](https://officeblues.net)** — a media-and-tools project for the unhappily employed.

> Free to use under **CC BY 4.0**. Quote a figure, build on it, cite us.

## Datasets

### `data/occupation_wages.csv` — U.S. occupation annual wages (n = 823)
Annual wage percentiles (25th, median, 75th, 90th) for 823 detailed U.S. occupations.

| field | meaning |
|---|---|
| `soc` | Standard Occupational Classification (SOC 2018) code |
| `title` | Occupation title |
| `p25_usd` / `median_usd` / `p75_usd` / `p90_usd` | Annual wage percentiles, USD |
| `source_url` | The Office Blues page for this occupation |

**Source:** U.S. Bureau of Labor Statistics, [Occupational Employment and Wage Statistics (OEWS)](https://www.bls.gov/oes/), May 2025 release. Wages are national.

### `data/city_burnout_index.csv` — City burnout index (n = 50)
A composite "burnout" score (0–100, higher = worse) for 50 U.S. metro areas, ranked worst-first. Refreshed weekly.

| field | meaning |
|---|---|
| `cbsa_code` | Census CBSA code |
| `city` / `state` | Metro area / state |
| `population` | Metro population |
| `burnout_score` | Composite score, 0–100 |
| `rank` / `of_cities` | Rank (1 = worst) of 50 |
| `source_url` | The Office Blues page for this metro |
| `as_of` | Date the score was computed |

**Methodology:** the burnout score is a composite of public metro-level indicators; the full method is documented at **[officeblues.net/methodology](https://officeblues.net/methodology)**. Treat it as an editorial index (v1), not an official statistic.

### `data/occupation_burnout_index.csv` — Occupation burnout index (n = 755)
A burnout-pressure score (0–100, higher = more pressure) for 755 U.S. occupations.

| field | meaning |
|---|---|
| `soc` / `title` | SOC 2018 code / occupation title |
| `burnout_score` | Composite score, 0–100 |
| `rank` / `of_occupations` | Rank (1 = most pressure) of 755 |
| `median_wage_usd` | Median annual wage, BLS OEWS May 2025 |
| `source_url` | The Office Blues page for this occupation |
| `as_of` | Date the O*NET file was pulled |

**Source:** O*NET 31.0 Database, U.S. Department of Labor, Employment and Training Administration (USDOL/ETA), licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), plus BLS OEWS wages. Scores are our modifications: an equal-weight z-score composite. [Method](https://officeblues.net/methodology#occupation-burnout-index).

## Files
- `data/*.csv` and `data/*.json` — the same data in both formats.
- `datapackage.json` — a [Frictionless Data](https://frictionlessdata.io/) descriptor (schemas + licensing).

## Cite this dataset
**DOI:** [10.5281/zenodo.20534485](https://doi.org/10.5281/zenodo.20534485) — the concept DOI, always resolving to the latest version.
```
Office Blues, "Misery Data" (occupation wages, city and occupation burnout indexes),
officeblues.net (2026). CC BY 4.0. https://doi.org/10.5281/zenodo.20534485
```

## About
Maintained by Office Blues — **<https://officeblues.net>**. Methodology and the underlying tools (e.g. the Meeting Tax Calculator) live there. Aggregates only; no personal or per-visitor data is included.
