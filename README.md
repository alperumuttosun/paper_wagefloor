
# Replication code

This repository contains the R code, the derived data and the figures needed to reproduce the results.

## Data

| Source | Content | Access |
|---|---|---|
| Eurofound, database on minimum wages for low-paid workers in collective agreements (2025 update) | Monthly lowest and highest negotiated rates, 26 countries | Downloaded by the code; also at https://www.eurofound.europa.eu/en/surveys-and-data/minimum-wage-database |
| Eurostat, HICP (`prc_hicp_manr`, `prc_hicp_midx`) | Monthly annual inflation and price index | Downloaded by the code |

## How to run

1. Install R (4.2 or later). Missing packages are installed automatically: `data.table`, `readxl`, `openxlsx`, `eurostat`, `curl`, `lme4`, `sandwich`, `ggplot2`, `MASS`.
2. Set `base_dir` at the top of `analysis.R` to your local folder.
3. Run `analysis.R` from top to bottom. Each step is skipped if its output file already exists.

The full run takes about 2–4 hours. Step 08 takes 30–45 minutes on its own. All bootstrap and simulation steps use 9,999 replications.

## Code flow

| Step | Task | Main output (`output/`) |
|---|---|---|
| 00 | Download data, build spells of unchanged rates and spell–month table | `step00_summary.xlsx`, `step00_spells.csv`, `step00_spell_months.csv` |
| 01 | Discrete-time hazard models (complementary log–log) | `step01_models.xlsx` |
| 02 | Calendar and year effects, cumulative inflation, size of changes | `step02_robustness.xlsx` |
| 03 | Exact cumulative inflation, country slopes, leave-one-country-out | `step03_results.xlsx` |
| 04 | Indexation regimes, wild cluster score bootstrap | `step04_regimes.xlsx` |
| 05 | Randomization inference for few treated clusters | `step05_randomization.xlsx` |
| 06 | Time-varying regime before 2018 | `step06_cyprus.xlsx` |
| 07 | Sample flow, statutory minimum wage controls, size models, lags | `step07_revision.xlsx` |
| 08 | Main models (window to December 2024), bootstrap intervals, equal weights | `step08_main.xlsx` |
| 09 | Leave-one-country-out by regime, descriptives, trimming, VIF, country slopes | `step09_review2.xlsx` |
| 10 | Large changes behind the size results | `step10_size_tails.xlsx` |
| 11 | Netherlands variants, unit changes, quarterly probabilities, prediction intervals | `step11_review3.xlsx` |
| 12 | France as a separate regime, control function, logit, January share | `step12_review4.xlsx` |
| 13 | Probabilities by year and quarter, descriptives by regime, size variants | `step13_review5.xlsx` |
| Figures | Figures 1–3 (PNG, TIFF, PDF; 1200 dpi) | `figures/` |

## Folders

`data/` raw downloads · `output/` results · `figures/` figures · `tables/` tables
