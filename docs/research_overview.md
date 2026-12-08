# Research overview

## Project

**CSI 300 Index Enhancement Based on Dynamic Factor Selection and Industry–Size Stratified Sampling**

This project was completed as an undergraduate course research project. I built a monthly stock-selection and portfolio-construction process for the CSI 300 constituents. The aim was to test whether a changing set of factor signals could add return while keeping the portfolio's industry and market-capitalization structure reasonably close to the benchmark.

The implementation uses stratified stock selection rather than a full covariance-based portfolio optimizer.

## Data and investment universe

The benchmark is the CSI 300 Index (000300.XSHG). At each monthly rebalance date, the research code retrieves the index constituents for that date rather than applying a single, fixed constituent list to the entire sample. It then filters stocks by ST status, listing history, suspension, and recent trading activity.

The research data were accessed through JoinQuant's hosted research environment. The data include historical index constituents and weights, daily prices and trading activity, valuation and accounting fields, market capitalization, and industry classifications. The repository does not redistribute the underlying licensed datasets.

The V3 notebook covers January 29, 2010 to June 15, 2026. The saved target-weight table contains 198 rebalance dates.

## Factor construction and preprocessing

The factor set covers several types of stock characteristics:

- **Valuation:** book-to-price, earnings-to-price, and sales-to-price.
- **Profitability:** ROE, ROA, and changes in ROE and ROA.
- **Growth:** net-profit, operating-revenue, and total-profit growth.
- **Price-based signals:** 20-day and 60-day price changes.
- **Volatility:** 20-day and 60-day volatility, plus one- and three-month ATR measures.
- **Liquidity:** an Amihud-style illiquidity measure.
- **Size:** log market capitalization.
- **Earnings and revenue surprises:** SUE and SUR measures.

The notebook processes each cross-section before combining the factors. It fills missing observations, applies MAD-based outlier treatment, standardizes factor values, neutralizes selected industry and market-capitalization effects, and uses Löwdin symmetric orthogonalization to reduce linear dependence among factors. The size factor itself is not neutralized against market capitalization.

## Dynamic factor selection

For each rebalance date, the code calculates the cross-sectional Spearman rank correlation between each factor and the subsequent period's stock return. This is the factor's Rank IC.

The V3 configuration uses:

| Setting | Value |
|:--|--:|
| Rolling IC window | 18 months |
| Minimum observations | 12 |
| Minimum ICIR | 0.03 |
| Minimum mean Rank IC | 0.001 |
| Minimum positive-IC ratio | 55% |
| Maximum selected factors | 8 |

A factor must pass the ICIR, mean-IC, and positive-IC-ratio filters to be considered. The remaining positive signals are ranked and normalized into factor weights. The weight series is shifted by one rebalance period before being applied. If no factor passes the filters, the code carries forward the previous weights; at the start of the sample it uses an equal-weighted core-factor fallback.

The one-period lag is intended to prevent the current rebalance from using the next-period return information embedded in the current Rank IC. It does not, by itself, resolve the separate issue of point-in-time availability for every fundamental data field.

## Portfolio construction and risk controls

For each rebalance date, the code joins the factor scores to the CSI 300 constituent weights and industry classifications. It divides stocks within each industry into three market-capitalization groups, then selects up to two stocks per industry–size group.

The turnover rule gives priority to stocks already held in the same group when they remain among that group's top five by score. The remaining slots are filled with the highest-scoring eligible stocks.

Within each group, the selected stocks' benchmark weights are adjusted using their factor scores. The default score adjustment uses z-scores; rank-based adjustment is also available. The resulting weights are subject to a stock-level cap and a maximum active weight relative to each stock's benchmark weight. The code also changes the score-adjustment strength and active-weight limit according to whether the CSI 300 is above or below its 200-day moving average.

The V3 default settings include a 3.5% stock cap, a 1.2% default maximum active weight, and dynamic maximum active weights of 1.5% and 0.8% in the stronger- and weaker-market states, respectively. If the requested constraints are infeasible, the code has fallback normalization paths; those paths need separate testing because they may relax the intended cap.

## Backtest results

The saved V3 notebook reports the following monthly backtest results for January 29, 2010 to June 15, 2026:

| Metric | V3 result |
|:--|--:|
| Strategy annualized return | 6.58% |
| CSI 300 annualized return | 2.62% |
| Annualized excess return | 3.95 percentage points |
| Annualized tracking error | 3.82% |
| Information ratio | 0.99 |
| Strategy maximum drawdown | −38.95% |
| Maximum relative drawdown | −4.05% |
| Monthly positive-active-return rate | 64.29% |
| Average monthly turnover | 22.64% |

The strategy's annualized return is calculated from compounded monthly returns after the research-side transaction-cost deduction. Annualized excess return is the difference between the annualized strategy and benchmark returns. Tracking error is the annualized standard deviation of monthly active returns.

The research-side cost deduction is a simplified assumption: estimated one-way turnover multiplied by a fixed rate of 0.003. It does not represent a full market-impact or execution-cost model.

These figures are preserved from the notebook output and were not rerun during the documentation update. An earlier course-report version ends on October 31, 2025 and reports different performance figures. The two versions should be treated as separate experiments.

## Subperiod analysis

The notebook also calculates statistics for the full sample and for the calendar periods 2010–2017, 2018–2021, and 2022–2026. These are descriptive subperiod summaries, not independent training, validation, and out-of-sample sets. The parameter choices were developed through iterative experiments on the historical sample, so a separate frozen-model test is still needed.

## Execution script

The execution script replays the historical target weights embedded in the script. It does not reconstruct the factor panel, recalculate factor weights, or select stocks.

There is an unresolved timing mismatch: the research weights use information available at the rebalance-date close, while the execution script schedules orders at 10:00 on that same date. The close-based signal would not yet be fully available at that time. The execution replay is therefore not a valid independent confirmation of the research returns. A consistent test would need to move execution to a later tradable session and recalculate the holding-period returns using the actual execution convention.

## Limitations and next steps

1. **Signal timing:** Rebuild the research return series and execution simulation using a consistent, executable signal and order schedule.
2. **Fundamental-data timing:** Check each accounting field against its actual publication date and use point-in-time data where available.
3. **Out-of-sample validation:** Freeze factor definitions, thresholds, and portfolio rules before testing on a later period that was not used for model selection.
4. **Constraint feasibility:** Test whether stock and active-weight caps are satisfied after every normalization and fallback step.
5. **Trading costs:** Add realistic commissions, taxes, slippage, market impact, volume constraints, and order-rejection handling.
6. **Parameter sensitivity:** Compare alternative IC windows, selection thresholds, group sizes, holding counts, and rebalance frequencies.

## References

The course report cites the following background literature and industry research:

1. Markowitz, H. M. (1952). Portfolio Selection. The Journal of Finance, 7(1), 77–91.
2. Sharpe, W. F. (1964). Capital Asset Prices: A Theory of Market Equilibrium under Conditions of Risk. The Journal of Finance, 19(3), 425–442.
3. Ross, S. A. (1976). The Arbitrage Theory of Capital Asset Pricing. Journal of Economic Theory, 13(3), 341–360.
4. Treynor, J. L., & Black, F. (1973). How to Use Security Analysis to Improve Portfolio Selection. The Journal of Business, 46(1), 66–86.
5. Grinold, R. C. (1989). The Fundamental Law of Active Management. The Journal of Portfolio Management, 15(3), 30–37.
6. Fama, E. F., & French, K. R. (1992). The Cross-Section of Expected Stock Returns. The Journal of Finance, 47(2), 427–465.
7. Fama, E. F., & French, K. R. (1993). Common Risk Factors in the Returns on Stocks and Bonds. Journal of Financial Economics, 33(1), 3–56.
8. Jegadeesh, N., & Titman, S. (1993). Returns to Buying Winners and Selling Losers: Implications for Stock Market Efficiency. The Journal of Finance, 48(1), 65–91.
9. Carhart, M. M. (1997). On Persistence in Mutual Fund Performance. The Journal of Finance, 52(1), 57–82.
10. Amihud, Y. (2002). Illiquidity and Stock Returns: Cross-Section and Time-Series Effects. Journal of Financial Markets, 5(1), 31–56.
11. Fama, E. F., & French, K. R. (2015). A Five-Factor Asset Pricing Model. Journal of Financial Economics, 116(1), 1–22.
12. Harvey, C. R., Liu, Y., & Zhu, H. (2016). …and the Cross-Section of Expected Returns. The Review of Financial Studies, 29(1), 5–68.
13. McLean, R. D., & Pontiff, J. (2016). Does Academic Research Destroy Stock Return Predictability? The Journal of Finance, 71(1), 5–32.
14. Huatai Securities Research Institute (2018). Index Enhancement Methods: Summary and Examples (Chinese-language research report).
15. Tianfeng Securities Research Institute (2018). Index Enhancement Strategy Based on Adaptive Risk Control (Chinese-language research report).

The repository is a record of an undergraduate course project, not a published paper or a live investment strategy.
