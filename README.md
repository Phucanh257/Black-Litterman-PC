# portfolio-construction-bl

Portfolio construction using the **Black–Litterman model** with **Fama–French and custom factor sleeves**, on a multi-asset ETF universe. Submitted as the CQF (Certificate in Quantitative Finance) final project, PC topic.

The full writeup is in [report.pdf](report.pdf). The end-to-end implementation is in [CQF_final_project.ipynb](CQF_final_project.ipynb).

---

## What it does

- Builds an investable universe of **ETFs** (SPY, QQQ, TLT, GLD, IWM, EEM, VNQ) plus **factor sleeves** (Fama–French 5 + custom Momentum and Defensive low-vol baskets).
- **Part I — Factor study:** annualised performance, correlations, and rolling beta/alpha vs the market for each factor.
- **Part II — Black–Litterman:**
  - Implied equilibrium returns (Π) from market weights and risk aversion.
  - Three views with `P`, `Q`, and `Ω` (confidence) matrices.
  - Posterior expected returns `μ_BL`.
- **Optimisation:** long-only Mean–Variance and Max-Sharpe (lambda-scan), with min-variance baselines. Position caps and a group cap on factor-sleeve exposure.
- **Three risk-aversion regimes** (`low / mid / high`, λ = 2.5 / 7.5 / 15) as Trustee / Market / Kelly analogues.
- **Train/test split** (train ≤ 2024-12-31, test from 2025-01-02), with backtest metrics and factor regression on the held-out window.

## Data sources

- **Prices:** Yahoo Finance via [`yfinance`](https://pypi.org/project/yfinance/) (adjusted close).
- **Risk-free + factors:** Ken French Data Library via `pandas_datareader` (`F-F_Research_Data_5_Factors_2x3_daily`).
- **Custom factors (built from the asset universe):**
  - `MOM` — 12-1 momentum, monthly rebalance, top-2 long / bottom-2 short.
  - `DEF` — defensive low-vol, 6-month rolling vol, monthly rebalance.

## Project structure

```
.
├── CQF_final_project.ipynb   # main notebook (end-to-end pipeline)
├── report.pdf                # written report
├── outputs/                  # generated figures and CSVs
│   ├── expected_vs_implied_returns.csv
│   ├── portfolio_results_summary.csv
│   ├── factors_vs_market_cum.png
│   ├── portfolio_mvbl_vs_mkt_test_cum.png
│   ├── factor_<NAME>_vs_mkt_rolling_alpha.png
│   ├── factor_<NAME>_vs_mkt_rolling_beta.png
│   └── portfolio_mv_bl_vs_mkt_rolling_{alpha,beta}.png
├── requirements.txt
├── LICENSE
└── README.md
```

## Setup

Python 3.10+ recommended.

```bash
python -m venv .venv
source .venv/bin/activate   # on Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Run

Open the notebook and run all cells:

```bash
jupyter lab CQF_final_project.ipynb
```

The notebook fetches prices and factors live, so an internet connection is required on the first run. All generated tables and figures are written into [outputs/](outputs/).

## Key parameters (edit at the top of the runner cell)

| Parameter | Default | Meaning |
|---|---|---|
| `ASSETS` | SPY, QQQ, TLT, GLD, IWM, EEM, VNQ | Investable ETFs |
| `BENCH` | SPY | Benchmark for IR / tracking error |
| `START`, `END` | 2021-01-01 → 2025-12-01 | Sample window |
| `TRAIN_END` / `TEST_START` | 2024-12-31 / 2025-01-02 | Train/test cut |
| `W_MAX` | 0.35 | Per-asset weight cap |
| `FACTOR_SLEEVE_MAX` | 0.30 | Aggregate cap on factor sleeves |
| `RISK_AVERSIONS` | 2.5 / 7.5 / 15 | Low / Mid / High λ |

## Headline results (sample run)

Mid risk-aversion **MV-BL** weights snapshot (train-estimated):

| Asset / Sleeve | Weight |
|---|---|
| SPY | 0.341 |
| GLD | 0.146 |
| HML | 0.112 |
| DEF | 0.109 |
| TLT | 0.106 |
| EEM | 0.062 |
| RMW | 0.045 |
| CMA | 0.035 |
| IWM | 0.024 |
| VNQ | 0.022 |

Test-window factor regression: `α ≈ 3.9 bps/day`, `β_Mkt-RF ≈ 0.54`, `R² ≈ 0.91`. Full table in [outputs/portfolio_results_summary.csv](outputs/portfolio_results_summary.csv).

## Notes / caveats

- Excess returns are computed against the daily Fama–French risk-free rate.
- Covariance estimation uses **Ledoit–Wolf shrinkage** for the optimiser; the BL prior uses the sample covariance to keep Π interpretable.
- Custom factor sleeves are treated as **investable returns** (long–short baskets rebalanced monthly), not just signals — so they can be allocated to inside the optimiser.
- Yahoo Finance and Ken French datasets occasionally revise history; small numerical differences across re-runs are expected.

## License

MIT — see [LICENSE](LICENSE).
