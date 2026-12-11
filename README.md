# Does the Past Predict the Future? Trend-Based Stock Selection in the S&P 500, 2001–2024

DATASCI 507 final project, Jingya Peng. Tests momentum, short-term reversal, low volatility and three
machine-learning classifiers on point-in-time S&P 500 members, net of costs, with a crash-by-crash analysis.

## Files

| File | Content |
|---|---|
| `DATASCI507_momentum_crashes_final_version.ipynb` | Full pipeline: cleaning → point-in-time universe → signals → backtests → tests → crashes → robustness → ML → export |
| `DATASCI507_Final_Report_IEEE.pdf` | 5-page IEEE-format report |
| `requirements.txt` | Python packages |
| `results/` | Created by the notebook: every table as CSV, `key_numbers.json`, `summary.md` |
| `figures/` | Created by the notebook: all figures as PDF and PNG |

## How to run (three steps)

1. Install packages: `pip install -r requirements.txt` (Python 3.10 or later).
2. Download `all_sp500_prices_2000_2024_delisted_include.csv` from the Hugging Face dataset
   [finsaber-team/FINSABER-reproduce](https://huggingface.co/datasets/finsaber-team/FINSABER-reproduce)
   and put it in a folder `data/` next to the notebook. To keep it somewhere else, set the environment
   variable `SP500_CSV` to its path instead.
3. Open the notebook and choose **Restart & Run All**. A full run takes about 2.5 minutes on a laptop.

Internet access is needed on the first run to download the S&P 500 membership list (GitHub, `hanshof/sp500_constituents`),
the Fama–French factors (Kenneth French Data Library) and the 3-month T-bill rate (FRED, `TB3MS`). They are
cached in `data_cache/`, so later runs work offline.

## Where each number in the report comes from

| Report item | Notebook section / output |
|---|---|
| Data counts, cleaning (Section III, Fig. 1) | Sections 1–2 printouts; `results/key_numbers.json` (`data_quality`, `data_error_diagnostics`) |
| Table I | Section 5, full-sample table (`results/performance_full_sample.csv`) |
| Table II, power / minimum detectable edge | Section 5, pre-set tests and power cell (`tests_*.csv`, `recent_vs_early.csv`, `power_mde.csv`) |
| Table III, Fig. 3, crash statistics, regression (3), Fig. 4 | Section 6 (`crash_table.csv`, `returns_by_market_state_pct.csv`, `daniel_moskowitz_regression.csv`) |
| Robustness (Section V-E) | Section 7 (`robustness.csv`) |
| Table IV, AUC, permutation importance | Section 8 (`ml_*.csv`) |

## Notes

* All rules and thresholds are set in the configuration cell; the random seed is 507.
* Neural-network results can differ slightly across scikit-learn versions.
