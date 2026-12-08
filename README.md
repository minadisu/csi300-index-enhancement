# CSI 300 Index Enhancement

This repository contains my undergraduate course project on building an enhanced portfolio for the CSI 300 Index. I used a cross-sectional multi-factor model to rank constituents, selected stocks within industry and market-capitalization groups, and added holding-retention rules to limit turnover.

The research was developed in Python in the JoinQuant research environment. The repository includes the research notebook, its static HTML export, an execution script that replays stored target weights, and notes on the data and methodology.

## Backtest results

The saved V3 research notebook reports the following results for the period from January 29, 2010 to June 15, 2026, with monthly rebalancing.

| Metric | V3 result |
|:--|--:|
| Strategy annualized return | 6.58% |
| CSI 300 annualized return | 2.62% |
| Annualized excess return | **3.95 percentage points** |
| Annualized tracking error | **3.82%** |
| Information ratio | **0.99** |
| Strategy maximum drawdown | −38.95% |
| Maximum relative drawdown | −4.05% |
| Months with positive active return | 64.29% |
| Average monthly one-way turnover | 22.64% |

The annualized excess return is calculated as the strategy's annualized return minus the benchmark's annualized return. It is not the annualized return of a separately compounded active-return series. The research-side transaction-cost assumption is a fixed rate of 0.3% multiplied by estimated one-way turnover.

These figures are copied from the saved V3 notebook output. They were not independently rerun as part of the repository cleanup and should be treated as historical research results, not live or execution-validated performance.

The original course report covers January 29, 2010 to October 31, 2025 and reports different results. Its figures describe an earlier version of the project and should not be combined with the V3 results above.

## How the strategy works

1. **Build the universe.** Retrieve CSI 300 constituents at each rebalance date and remove stocks that fail the strategy's eligibility filters, including ST status, short listing history, suspension, and insufficient recent trading activity.
2. **Construct and process factors.** Use valuation, profitability, growth, price-based, volatility, liquidity, and size characteristics. Apply missing-value treatment, MAD-based outlier handling, cross-sectional standardization, selected industry and size neutralization, and Löwdin symmetric orthogonalization.
3. **Select factors over time.** Calculate monthly cross-sectional Rank ICs against next-period returns. Use an 18-month rolling window, a minimum of 12 observations, ICIR and mean-IC thresholds, and the share of positive IC observations to screen factors. Factor weights are lagged by one rebalance period.
4. **Build the portfolio.** Divide each industry into three market-capitalization groups. Select up to two stocks per industry–size group, retaining an existing holding when it remains among the group's top five stocks. Allocate each selected group using its benchmark weight and the selected stocks' factor scores.
5. **Control active positions.** Apply stock-level and benchmark-relative weight limits, with a dynamic active-weight budget linked to the CSI 300's position relative to its 200-day moving average.
6. **Evaluate the results.** Calculate portfolio and benchmark returns, excess return, tracking error, information ratio, drawdowns, win rate, and turnover.

The method is a benchmark-aware, industry–size stratified stock-selection approach. It is not a full covariance-based portfolio optimizer.

## Repository contents

| Path | Contents |
|:--|:--|
| [notebooks/index_enhancement_research.ipynb](notebooks/index_enhancement_research.ipynb) | Research code, factor processing, portfolio construction, and historical outputs |
| [notebooks/index_enhancement_research.html](notebooks/index_enhancement_research.html) | Static English-language view of the notebook |
| [src/joinquant_execution_backtest.py](src/joinquant_execution_backtest.py) | JoinQuant script that replays embedded target weights; it does not recalculate factors or holdings |
| [docs/research_overview.md](docs/research_overview.md) | Methodology, results, and limitations |
| [data/README.md](data/README.md) | Data sources, generated files, and reproducibility notes |
| [requirements.txt](requirements.txt) | General Python dependencies; not a tested environment lockfile |

## Running the research

The notebook uses JoinQuant's hosted jqdata and jqfactor APIs. A standard local Python installation and the packages in requirements.txt are not sufficient to reproduce the data retrieval or the full research run. Access also depends on the permissions and data coverage of a JoinQuant account.

Before rerunning the notebook, check the factor definitions, financial-data availability dates, historical constituent data, and rebalance timing. The notebook's saved outputs are useful for reviewing the original run, but a fresh run is required to verify the reported results.

The execution script reads historical target weights embedded in the file. It does not rebuild the factor panel or portfolio. Its current schedule submits orders at 10:00 on the target-weight date. Since the research weights use information from that date's close, the execution schedule is not aligned with the signal timestamp. The execution script should not be treated as an independent validation of the research backtest until the signals are lagged or the execution schedule and return series are rebuilt consistently.

## Limitations

- **Signal and execution timing:** The research return calculation uses close-to-close returns from each rebalance date to the next. The execution script currently schedules orders at 10:00 on the same date as the stored weights. This timing mismatch needs to be resolved before making claims about implementable performance.
- **Point-in-time fundamentals:** The availability date of every accounting field has not been independently checked against its actual public disclosure date. This leaves potential look-ahead bias in fundamental factors.
- **Subperiod analysis:** Calendar-period summaries are descriptive. They are not independent out-of-sample tests because the model and its parameters were developed using the full historical research process.
- **Portfolio constraints:** Some fallback paths may relax the intended stock-level cap when the constraints cannot be satisfied. The resulting weights need a separate feasibility check.
- **Trading costs and liquidity:** The research backtest applies a simplified turnover-based cost. It does not fully model market impact, intraday execution, order rejections, or volume participation limits.
- **Reproducibility:** The repository does not include licensed raw market and fundamental data. The original package versions were not recorded, and a clean end-to-end rerun has not been demonstrated.

## Research context

The project draws on standard work on factor investing and active portfolio management, as well as two Chinese-language industry reports from Tianfeng Securities and Huatai Securities (2018). The reports are cited as background sources; their proprietary data and analysis are not reproduced here.

This repository is for academic demonstration. Historical backtest results do not imply future performance.
