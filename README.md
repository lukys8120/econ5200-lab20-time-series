# Time Series Diagnostics and Decomposition

**ECON 5200 · Causal Machine Learning & Applied Analytics · Lab 20**

## Objective

I checked two flawed time series analyses, a seasonal decomposition of U.S. retail sales and a pair of stationarity tests on real GDP, then decomposed a series with two cycles, put a bootstrap band on a trend, and tested GDP growth regime by regime after finding its structural breaks.

## Methodology

- Pulled U.S. retail sales (FRED RSXFSN, monthly, 2000 to June 2026) and real GDP (GDPC1, quarterly, 1960 to 2026) from FRED, fixed to the data as published on 9 October 2026.
- Fixed an STL decomposition of retail sales by running it on the log of the series instead of the dollar values, keeping `period=12` and `robust=True`.
- Fixed ADF and KPSS tests on log GDP by giving both a constant and a trend (`regression="ct"`), and checked the fix on a simulated series built to be stationary around a line.
- Separated a daily (24-hour) and a weekly (168-hour) cycle in 26 weeks of simulated hourly electricity demand with MSTL, and compared the estimates with the known true parts.
- Put a 90% moving block bootstrap band (blocks of 8 quarters, 200 draws) on the STL trend of log GDP.
- Found structural breaks in quarterly GDP growth with PELT at three penalties, and wrote `regime_tests`, a function that runs ADF and KPSS on every regime and returns a table.
- Shipped a `decompose.py` module that decomposes a series on the log scale, runs both tests with the same regression, finds breaks and tests each regime.

## Key Findings

**The seasonal pattern did not double.** In dollars, the analyst's seasonal swing grew from $67.9 billion in 2000 to $148.1 billion in 2025, a ratio of 2.18. But the trend grew about 2.5 times over the same years, and the swing stayed at roughly a quarter of sales. Retail seasonality is multiplicative, so an additive STL on dollars mistakes growth in the level for growth in the pattern. On the log scale the swing went from 0.2728 to 0.2449, a ratio of 0.90, so the pattern has shrunk by about a tenth.

**The original tests could give only one answer.** With only a constant, ADF and KPSS call any upward-trending series non-stationary. They even called my simulated trend-stationary series non-stationary. With a trend in both tests, that series came out stationary, while log GDP still came out non-stationary (ADF p = 0.6995, KPSS p = 0.0100). GDP has a unit root, so it should be differenced, and GDP growth passes both tests.

**MSTL takes some of the noise into the seasonal parts.** The daily and weekly swings came out at 184.5 MW and 117.9 MW against the true 160 and 80, and the residual standard deviation at 12.24 MW against the true 15. Because the seasonal parts may change from cycle to cycle, they absorb part of the noise.

**The trend of log GDP is tightly estimated.** The 90% block bootstrap band had a mean width of 0.0072 log points, from 0.0039 to 0.0246. Resampling single residuals would break up the runs of neighbouring quarters and make the band too narrow.

**GDP growth is stationary, but its regimes differ.** PELT at `pen=2` found breaks after 1983Q4 and 2000Q1. All three regimes are stationary, but mean growth fell from about 0.86% a quarter before 2000 to 0.55% after, and volatility halved in 1984 (1.08 to 0.51) and then rose to 1.24 after 2000. A model fitted on all of 1960–2026 would average over the regimes and forecast 2027 growth too high.

## Repository Contents

| File | Description |
|---|---|
| `lab-ch20-diagnostic.ipynb` | Full lab notebook with rendered output and my answers |
| `src/decompose.py` | `run_stl`, `test_stationarity`, `detect_breaks`, `regime_tests` and `regime_report` |

## Data

- FRED series RSXFSN (retail sales, not seasonally adjusted) and GDPC1 (real GDP), up to June 2026 as published on 9 October 2026. Running the notebook needs a FRED API key.
- The electricity demand series and the trend-stationary test series are simulated with a fixed seed (42).
