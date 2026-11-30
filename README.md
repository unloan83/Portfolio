# Orchestrated Multi-Agent Portfolio Audit - 2026-11-30

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-11-30
* **Portfolio XIRR**: **-4.22%** (Current Traded Positions Value: ₹509,160)
* **Benchmark XIRR**: **8.83%** (Simulated Benchmark Value: ₹698,463)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| KOTAKBKETF |         30 |           30 | ₹1,997          | 43.40%  | Full                 |
| FEDBAN     |         48 |           48 | ₹18,125         | 34.50%  | Full                 |
| NIPNIT     |         76 |           76 | ₹2,821          | 33.59%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹17,460         | 27.93%  | Full                 |
| GAIL       |         61 |           61 | ₹11,628         | 18.83%  | Full                 |
| GUJPPL     |         20 |           20 | ₹3,415          | 17.00%  | Full                 |
| ICINIF     |         86 |           86 | ₹24,984         | 16.47%  | Full                 |
| ENGIND     |         21 |           21 | ₹4,866          | 15.33%  | Full                 |
| BHAELE     |         80 |           48 | ₹19,711         | 15.30%  | Partial (48/80 sh)   |
| SEQSCI     |         10 |           10 | ₹2,291          | 14.96%  | Full                 |
| NHPC       |         55 |           55 | ₹4,371          | 11.16%  | Full                 |
| DRREDD     |          6 |            6 | ₹8,201          | 8.66%   | Full                 |
| TATGLO     |         30 |           30 | ₹33,366         | 6.99%   | Full                 |
| NTPC       |         12 |           12 | ₹4,024          | 6.89%   | Full                 |
| HDF250     |         24 |           24 | ₹4,346          | 6.69%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,584          | 4.77%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,690          | 3.67%   | Full                 |
| MIR150     |        194 |          194 | ₹4,549          | 2.57%   | Full                 |
| HINPET     |         14 |           14 | ₹5,404          | 2.44%   | Full                 |
| JSWENE     |         54 |           54 | ₹25,823         | -1.79%  | Full                 |
| RELIND     |         76 |           74 | ₹102,372        | -5.75%  | Partial (74/76 sh)   |
| ONGC       |         39 |           39 | ₹8,713          | -6.05%  | Full                 |
| GUJGA      |          7 |            7 | ₹2,808          | -7.45%  | Full                 |
| ASHLEY     |        106 |           53 | ₹8,068          | -8.40%  | Partial (53/106 sh)  |
| HDFBAN     |        130 |           75 | ₹65,572         | -8.82%  | Partial (75/130 sh)  |
| SJVLIM     |         67 |           67 | ₹3,643          | -14.52% | Full                 |
| JIOFIN     |         53 |           28 | ₹6,287          | -16.18% | Partial (28/53 sh)   |
| WIPRO      |        220 |          170 | ₹32,905         | -17.89% | Partial (170/220 sh) |
| ICIGOL     |        250 |          250 | ₹26,560         | -30.04% | Full                 |
| ICIPSE     |        193 |          193 | ₹29,124         | -49.47% | Full                 |
| LIC        |         80 |           45 | ₹18,450         | -49.48% | Partial (45/80 sh)   |

#### Trade History Coverage Gaps

* **Missing Holdings (No trades recorded in `trades.csv`)**: `LGELEC`, `NTPGRE`, `TATCAP`
* **Partial Trade History (`trades.csv` shares < `portfolio.csv` shares)**:
  - `ASHLEY`: Portfolio has 106 sh, trades record 53 sh (unrecorded: 53 sh)
  - `HDFBAN`: Portfolio has 130 sh, trades record 75 sh (unrecorded: 55 sh)
  - `BHAELE`: Portfolio has 80 sh, trades record 48 sh (unrecorded: 32 sh)
  - `JIOFIN`: Portfolio has 53 sh, trades record 28 sh (unrecorded: 25 sh)
  - `WIPRO`: Portfolio has 220 sh, trades record 170 sh (unrecorded: 50 sh)
  - `LIC`: Portfolio has 80 sh, trades record 45 sh (unrecorded: 35 sh)
  - `RELIND`: Portfolio has 76 sh, trades record 74 sh (unrecorded: 2 sh)


### Asset Health Assessment
| Symbol     | Sector               | Weight   | Total Return   | Trailing Stop   | Decision    | Action                                                           | Reasoning                                                                                                                                                                                                                                                      | Thesis Status   |   Conviction |
|:-----------|:---------------------|:---------|:---------------|:----------------|:------------|:-----------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------|-------------:|
| HDFBAN     | Banking              | 17.2%    | +18.79%        | N/A             | SELL        | Exit all 130 sh (~₹113,659)                                      | Trend exit: month-end close ₹692.80 < 10-month average ₹765.53. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| RELIND     | Oil & Gas            | 15.9%    | +19.39%        | N/A             | SELL        | Exit all 76 sh (~₹105,138)                                       | Trend exit: month-end close ₹1164.90 < 10-month average ₹1308.41. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                  | INTACT          |            5 |
| WIPRO      | IT                   | 6.4%     | -18.13%        | N/A             | SELL        | Exit all 220 sh (~₹42,583)                                       | Thesis invalidated: Price ₹193.56 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| TATGLO     | Consumption          | 5.1%     | +38.92%        | N/A             | SELL        | Exit all 30 sh (~₹33,366)                                        | Trend exit: month-end close ₹1025.90 < 10-month average ₹1074.71. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                  | INTACT          |            3 |
| BHAELE     | Defense              | 5.0%     | +160.19%       | ₹330.97         | SELL        | Exit all 80 sh (~₹32,852)                                        | Trend exit: month-end close ₹369.90 < 10-month average ₹410.09. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| LIC        | Insurance            | 5.0%     | -54.34%        | N/A             | SELL        | Exit all 80 sh (~₹32,800)                                        | Thesis invalidated: Price ₹410.00 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| ICIPSE     | Commodities          | 4.4%     | -39.94%        | N/A             | SELL        | Exit all 193 sh (~₹29,124)                                       | Thesis invalidated: Price ₹150.90 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ICIGOL     | Commodities          | 4.0%     | -23.43%        | N/A             | SELL        | Exit all 250 sh (~₹26,560)                                       | Thesis invalidated: Price ₹106.24 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| JSWENE     | Power                | 3.9%     | -6.00%         | N/A             | SELL        | Exit all 54 sh (~₹25,823)                                        | Trend exit: month-end close ₹500.35 < 10-month average ₹521.99. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICINIF     | Broad Market         | 3.8%     | +7.17%         | N/A             | HOLD        | Hold                                                             | Consolidation hold: Price ₹290.51 moving sideways between 50 DMA (₹268.40) and 200 DMA (₹270.58); conviction (4/5) thesis INTACT above invalidation (₹238.55).                                                                                                 | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.5%     | +54.43%        | ₹1285.20        | ACCUMULATE  | Accumulate: buy 17 sh (~₹29,928), stop ₹1655.17, target ₹1971.17 | Structural accumulation: Price ₹1760.50 > 50 DMA (₹1716.77) > 200 DMA (₹1598.38); weight 3.5% < 8.0% max cap with conviction (4/5).                                                                                                                            | INTACT          |            4 |
| FEDBAN     | Banking              | 2.7%     | +151.92%       | ₹264.32         | HOLD        | Hold                                                             | Position hold: Technical trend BULLISH, total return +151.92%, position weight 2.7%; conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                              | INTACT          |            4 |
| IDECEL     | Telecom              | 2.6%     | +57.51%        | ₹11.05          | SELL        | Exit all 1500 sh (~₹17,460)                                      | Trend exit: month-end close ₹11.83 < 10-month average ₹12.11. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| ASHLEY     | Auto                 | 2.4%     | +53.79%        | ₹147.37         | SELL        | Exit all 106 sh (~₹16,135)                                       | Trend exit: month-end close ₹143.95 < 10-month average ₹165.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| TATCAP     | Financial Services   | 2.4%     | +3.94%         | N/A             | SELL        | Exit all 46 sh (~₹15,587)                                        | Trend exit: month-end close ₹319.90 < 10-month average ₹336.35. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| JIOFIN     | Financial Services   | 1.8%     | -3.29%         | N/A             | SELL        | Exit all 53 sh (~₹11,901)                                        | Trend exit: month-end close ₹204.50 < 10-month average ₹237.09. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| GAIL       | Oil & Gas            | 1.8%     | +22.55%        | N/A             | HOLD        | Hold                                                             | Position hold: Technical trend BULLISH, total return +22.55%, position weight 1.8%; conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                               | INTACT          |            4 |
| NTPGRE     | Power                | 1.7%     | -24.00%        | N/A             | SELL        | Exit all 138 sh (~₹11,327)                                       | Thesis invalidated: Price ₹82.08 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.3%     | -8.27%         | N/A             | SELL        | Exit all 39 sh (~₹8,713)                                         | Trend exit: month-end close ₹217.71 < 10-month average ₹245.69. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.2%     | +15.10%        | N/A             | ACCUMULATE  | Accumulate: buy 32 sh (~₹43,741), stop ₹1316.47, target ₹1467.75 | Structural accumulation: Price ₹1366.90 > 50 DMA (₹1287.95) > 200 DMA (₹1257.95); weight 1.2% < 8.0% max cap with conviction (5/5).                                                                                                                            | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.8%     | +3.76%         | N/A             | SELL        | Exit all 14 sh (~₹5,404)                                         | Trend exit: month-end close ₹340.55 < 10-month average ₹367.55. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.7%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting                                  | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.7%     | +6.15%         | N/A             | HOLD        | Hold                                                             | Position hold: Technical trend BULLISH, total return +6.15%, position weight 0.7%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | +1.12%         | N/A             | HOLD        | Hold                                                             | Consolidation hold: Price ₹23.45 moving sideways between 50 DMA (₹22.53) and 200 DMA (₹22.69); conviction (4/5) thesis INTACT above invalidation (₹20.41).                                                                                                     | INTACT          |            4 |
| NHPC       | Power                | 0.7%     | +36.03%        | N/A             | HOLD        | Hold                                                             | Consolidation hold: Price ₹79.47 moving sideways between 50 DMA (₹75.12) and 200 DMA (₹76.83); conviction (3/5) thesis INTACT above invalidation (₹53.75).                                                                                                     | INTACT          |            3 |
| HDF250     | Broad Market         | 0.7%     | +2.85%         | N/A             | ACCUMULATE  | Accumulate: buy 267 sh (~₹48,354), stop ₹173.66, target ₹195.98  | Structural accumulation: Price ₹181.10 > 50 DMA (₹177.65) > 200 DMA (₹172.58); weight 0.7% < 8.0% max cap with conviction (4/5).                                                                                                                               | INTACT          |            4 |
| NTPC       | Power                | 0.6%     | +20.96%        | N/A             | SELL        | Exit all 12 sh (~₹4,024)                                         | Trend exit: month-end close ₹313.25 < 10-month average ₹349.75. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| SJVLIM     | Power                | 0.6%     | -37.93%        | N/A             | SELL        | Exit all 67 sh (~₹3,643)                                         | Thesis invalidated: Price ₹54.37 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| GUJPPL     | Infrastructure       | 0.5%     | +99.99%        | ₹133.52         | HOLD        | Hold                                                             | Position hold: Technical trend BULLISH, total return +99.99%, position weight 0.5%; conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                                | INTACT          |            3 |
| NIPNIT     | IT                   | 0.4%     | +14.71%        | N/A             | HOLD        | Hold                                                             | Position hold: Technical trend BULLISH, total return +14.71%, position weight 0.4%; conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                                | INTACT          |            4 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting                                  | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| TATPOW     | Power                | 0.4%     | +13.93%        | N/A             | SELL        | Exit all 8 sh (~₹2,584)                                          | Trend exit: month-end close ₹345.05 < 10-month average ₹379.29. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.3%     | +85.62%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,291)                                         | Trend exit: month-end close ₹218.39 < 10-month average ₹231.17. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +11.77%        | N/A             | HOLD        | Hold                                                             | Position hold: Technical trend BULLISH, total return +11.77%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹296.04 vs 200-day average ₹272.81 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Oil & Gas**: 20.9%
* **Banking**: 20.2%
* **Commodities**: 8.4%
* **Power**: 7.8%
* **IT**: 6.9%
* **Broad Market**: 5.1%
* **Consumption**: 5.1%
* **Defense**: 5.0%
* **Insurance**: 5.0%
* **Financial Services**: 4.2%
* **Consumer Electronics**: 3.5%
* **Telecom**: 2.6%
* **Auto**: 2.4%
* **Pharma**: 1.6%
* **Infrastructure**: 1.3%
* **Financials (combined)**: 29.4%
### Risk Factor Groups Concentration

Portfolio exposure across macro risk buckets (Risk Cap: **25.0%**):

| Risk Group        | Exposure   | Cap   | Status    | Top Constituents                                                                        |
|:------------------|:-----------|:------|:----------|:----------------------------------------------------------------------------------------|
| Financials        | 29.4%      | 25.0% | ⚠️ BREACH | FEDBAN (2.7%), HDFBAN (17.2%), KOTAKBKETF (0.3%), JIOFIN (1.8%), TATCAP (2.4%), +1 more |
| Energy & Power    | 28.8%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.7%), SJVLIM (0.6%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.2%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.8%), HINPET (0.8%), PETLNG (0.7%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.4%       | 25.0% | OK        | ICIGOL (4.0%), ICIPSE (4.4%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.2%           | 17.73%             | +0.43% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 15.9%           | 16.24%             | +0.32% via ICINIF                        |
| WIPRO    | 6.4%            | 6.45%              | Direct only                              |
| TATGLO   | 5.1%            | 5.05%              | Direct only                              |
| BHAELE   | 5.0%            | 4.97%              | Direct only                              |
| LIC      | 5.0%            | 4.96%              | Direct only                              |
| ICIPSE   | 4.4%            | 4.41%              | Direct only                              |
| ICIGOL   | 4.0%            | 4.02%              | Direct only                              |
| JSWENE   | 3.9%            | 3.91%              | Direct only                              |
| ICINIF   | 3.8%            | 3.78%              | Direct only                              |
| LGELEC   | 3.5%            | 3.46%              | Direct only                              |
| FEDBAN   | 2.7%            | 2.75%              | +0.01% via KOTAKBKETF                    |
| IDECEL   | 2.6%            | 2.64%              | Direct only                              |
| ASHLEY   | 2.4%            | 2.44%              | Direct only                              |
| TATCAP   | 2.4%            | 2.36%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.1%** (Target: 50.0%, Gap: +44.9%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.9%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.8%     | ₹24,984 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,549  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,346  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 17.2%    | ₹113,659 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 15.9%    | ₹105,138 | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.2%     | ₹8,201   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹4,024   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.4%     | ₹42,583  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 5.0%     | ₹32,800  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.5%     | ₹22,886  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.7%     | ₹18,125  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.4%     | ₹16,135  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.4%     | ₹15,587  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.8%     | ₹11,628  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,713   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.7%     | ₹4,690   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,821   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,584   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹1,997   | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.1%     | ₹33,366  | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.0%     | ₹32,852  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.4%     | ₹29,124  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 3.9%     | ₹25,823  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.8%     | ₹11,901  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹11,327  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.8%     | ₹5,404   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.7%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.7%     | ₹4,371   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.6%     | ₹3,643   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,415   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.0%     | ₹26,560  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.6%     | ₹17,460  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.3%     | ₹2,291   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹1,997)  |
| SEQSCI     | Pharma         | 0.3%     |            2 | Exit all 10 sh (~₹2,291)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,584)   |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,821)  |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,415)  |
| SJVLIM     | Power          | 0.6%     |            3 | Exit all 67 sh (~₹3,643)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,346)  |
| NHPC       | Power          | 0.7%     |            3 | Exit all 55 sh (~₹4,371)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,549) |
| PETLNG     | Oil & Gas      | 0.7%     |            4 | Exit all 14 sh (~₹4,690)  |
| ENGIND     | Infrastructure | 0.7%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.8%     |            3 | Exit all 14 sh (~₹5,404)  |

### Thesis Governance & Review Status
All portfolio theses are within their scheduled 3-month review window.

#### Exit or Re-underwrite (Currently Invalidated Holdings)
The following 9 holdings have breached their entry Invalidation Price. Per portfolio governance rules, Invalidation_Price must not be lowered to accommodate losses; the holdings require fundamental re-underwriting or orderly exit:

| Symbol   | Role     | CMP     | Invalidation Price   | Governance Action     |
|:---------|:---------|:--------|:---------------------|:----------------------|
| LIC      | Core     | ₹411.35 | ₹790.25              | Exit or re-underwrite |
| WIPRO    | Core     | ₹204.25 | ₹208.04              | Exit or re-underwrite |
| GUJGA    | Core     | ₹401.15 | ₹430.75              | Exit or re-underwrite |
| SJVLIM   | Core     | ₹75.16  | ₹80.58               | Exit or re-underwrite |
| ICIPSE   | Tactical | ₹260.35 | ₹231.16              | Exit or re-underwrite |
| ICIGOL   | Tactical | ₹133.12 | ₹131.80              | Exit or re-underwrite |
| JSWENE   | Core     | ₹595.05 | ₹468.00              | Exit or re-underwrite |
| NTPGRE   | Core     | ₹103.52 | ₹99.36               | Exit or re-underwrite |
| HINPET   | Core     | ₹393.85 | ₹342.25              | Exit or re-underwrite |

See `reports/thesis_proposals.md` for proposed invalidation floor increases on major winners.
### Tax Plan (FY 2026-27)

> [!NOTE]
> **Advisory Notice**: This tax plan is indicative and for planning purposes only. Tax parameters (STCG Rate: **20.0%**, LTCG Rate: **12.5%**, Section 112A LTCG Exemption: **₹125,000**) are configured in `config.py` (`stcg_rate`, `ltcg_rate`, `ltcg_exemption_limit`). Consult a chartered accountant for statutory tax filing.

#### Capital Gains Inventory (FIFO Matching)

| Metric                                | Amount      | Tax Rate        | Notes                                |
|:--------------------------------------|:------------|:----------------|:-------------------------------------|
| Realised STCG (FY 2026-27 so far)     | ₹0.00       | 20.0%           | Taxable on net short-term gains      |
| Realised LTCG (FY 2026-27 so far)     | ₹0.00       | 12.5%           | Subject to ₹125,000 annual exemption |
| Section 112A LTCG Exemption Remaining | ₹125,000.00 | 0.0%            | Limit: ₹125,000 per financial year   |
| Total Unrealised LTCG (> 365 days)    | ₹49,747.17  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹49,747.17  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹8,655.58   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹137,671**, Tax savings potential: **₹19,336**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹874.30  | ₹1455.47   | ₹31,965             | LTCG      | ₹3,996                |
| RELIND   |       27 | ₹1383.40 | ₹2228.99   | ₹22,831             | LTCG      | ₹2,854                |
| LIC      |       45 | ₹410.00  | ₹895.05    | ₹21,827             | LTCG      | ₹2,728                |
| ICIPSE   |      193 | ₹150.90  | ₹250.36    | ₹19,195             | STCG      | ₹3,839                |
| WIPRO    |      170 | ₹193.56  | ₹304.31    | ₹18,828             | LTCG/STCG | ₹2,416                |
| ICIGOL   |      250 | ₹106.24  | ₹138.24    | ₹8,000              | STCG      | ₹1,600                |
| JSWENE   |       28 | ₹478.20  | ₹668.00    | ₹5,314              | LTCG      | ₹664                  |
| JIOFIN   |       28 | ₹224.55  | ₹344.38    | ₹3,355              | LTCG      | ₹419                  |
| ASHLEY   |       41 | ₹152.22  | ₹215.55    | ₹2,597              | LTCG      | ₹325                  |
| SJVLIM   |       67 | ₹54.37   | ₹86.95     | ₹2,183              | LTCG      | ₹273                  |

*Showing top 10 of 17 loss-harvest candidates.*


