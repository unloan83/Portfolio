# Orchestrated Multi-Agent Portfolio Audit - 2026-12-15

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-12-15
* **Portfolio XIRR**: **-4.66%** (Current Traded Positions Value: ₹502,879)
* **Benchmark XIRR**: **8.38%** (Simulated Benchmark Value: ₹693,043)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| KOTAKBKETF |         30 |           30 | ₹2,000          | 38.05%  | Full                 |
| NIPNIT     |         76 |           76 | ₹2,900          | 37.71%  | Full                 |
| FEDBAN     |         48 |           48 | ₹16,714         | 30.77%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹17,295         | 26.45%  | Full                 |
| ICINIF     |         86 |           86 | ₹25,319         | 18.15%  | Full                 |
| GAIL       |         61 |           61 | ₹11,594         | 17.91%  | Full                 |
| BHAELE     |         80 |           48 | ₹20,338         | 16.19%  | Partial (48/80 sh)   |
| GUJPPL     |         20 |           20 | ₹3,251          | 15.57%  | Full                 |
| ENGIND     |         21 |           21 | ₹4,866          | 14.98%  | Full                 |
| SEQSCI     |         10 |           10 | ₹2,289          | 14.79%  | Full                 |
| NHPC       |         55 |           55 | ₹4,221          | 9.74%   | Full                 |
| DRREDD     |          6 |            6 | ₹8,227          | 8.64%   | Full                 |
| TATGLO     |         30 |           30 | ₹34,419         | 7.59%   | Full                 |
| HDF250     |         24 |           24 | ₹4,370          | 7.31%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,632          | 5.34%   | Full                 |
| NTPC       |         12 |           12 | ₹3,841          | 5.16%   | Full                 |
| HINPET     |         14 |           14 | ₹5,568          | 3.98%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,724          | 3.97%   | Full                 |
| MIR150     |        194 |          194 | ₹4,536          | 1.70%   | Full                 |
| JSWENE     |         54 |           54 | ₹27,000         | -0.27%  | Full                 |
| ONGC       |         39 |           39 | ₹8,537          | -7.30%  | Full                 |
| GUJGA      |          7 |            7 | ₹2,808          | -7.30%  | Full                 |
| ASHLEY     |        106 |           53 | ₹8,077          | -8.25%  | Partial (53/106 sh)  |
| HDFBAN     |        130 |           75 | ₹66,038         | -8.57%  | Partial (75/130 sh)  |
| RELIND     |         76 |           74 | ₹94,357         | -8.57%  | Partial (74/76 sh)   |
| SJVLIM     |         67 |           67 | ₹3,747          | -13.54% | Full                 |
| WIPRO      |        220 |          170 | ₹33,490         | -16.84% | Partial (170/220 sh) |
| JIOFIN     |         53 |           28 | ₹5,949          | -17.81% | Partial (28/53 sh)   |
| ICIGOL     |        250 |          250 | ₹26,830         | -27.77% | Full                 |
| LIC        |         80 |           45 | ₹18,603         | -47.91% | Partial (45/80 sh)   |
| ICIPSE     |        193 |          193 | ₹28,340         | -49.42% | Full                 |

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
| Symbol     | Sector               | Weight   | Total Return   | Trailing Stop   | Decision    | Action                              | Reasoning                                                                                                                                                                                                                                                      | Thesis Status   |   Conviction |
|:-----------|:---------------------|:---------|:---------------|:----------------|:------------|:------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------|-------------:|
| HDFBAN     | Banking              | 17.5%    | +19.63%        | N/A             | TRIM        | Trim 71 sh (~₹62,516) → 7.9% weight | Position cap breach: Weight 17.5% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 14.8%    | +10.05%        | N/A             | TRIM        | Trim 35 sh (~₹44,628) → 8.0% weight | Position cap breach: Weight 14.8% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| WIPRO      | IT                   | 6.6%     | -16.67%        | N/A             | SELL        | Exit all 220 sh (~₹43,340)          | Thesis invalidated: Price ₹197.00 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| TATGLO     | Consumption          | 5.3%     | +43.30%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1147.30 moving sideways between 50 DMA (₹1061.31) and 200 DMA (₹1085.37); conviction (3/5) thesis INTACT above invalidation (₹736.57).                                                                                              | INTACT          |            3 |
| BHAELE     | Defense              | 5.2%     | +168.45%       | ₹330.97         | HOLD        | Hold                                | Consolidation hold: Price ₹423.70 moving sideways between 50 DMA (₹393.17) and 200 DMA (₹411.74); conviction (3/5) thesis INTACT above invalidation (₹145.20).                                                                                                 | INTACT          |            3 |
| LIC        | Insurance            | 5.1%     | -53.96%        | N/A             | SELL        | Exit all 80 sh (~₹33,072)           | Thesis invalidated: Price ₹413.40 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| ICIPSE     | Commodities          | 4.3%     | -41.56%        | N/A             | SELL        | Exit all 193 sh (~₹28,340)          | Thesis invalidated: Price ₹146.84 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| JSWENE     | Power                | 4.1%     | -1.71%         | N/A             | SELL        | Exit all 54 sh (~₹27,000)           | Trend exit: month-end close ₹478.20 < 10-month average ₹523.98. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICIGOL     | Commodities          | 4.1%     | -22.65%        | N/A             | SELL        | Exit all 250 sh (~₹26,830)          | Thesis invalidated: Price ₹107.32 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| ICINIF     | Broad Market         | 3.9%     | +8.61%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.5%     | +55.39%        | ₹1285.20        | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| IDECEL     | Telecom              | 2.6%     | +56.02%        | ₹11.05          | SELL        | Exit all 1500 sh (~₹17,295)         | Trend exit: month-end close ₹11.64 < 10-month average ₹12.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| FEDBAN     | Banking              | 2.6%     | +132.30%       | ₹264.63         | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +132.30%, position weight 2.6%; conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                              | INTACT          |            4 |
| ASHLEY     | Auto                 | 2.5%     | +53.97%        | ₹147.37         | SELL        | Exit all 106 sh (~₹16,154)          | Trend exit: month-end close ₹152.22 < 10-month average ₹161.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| TATCAP     | Financial Services   | 2.4%     | +3.56%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹337.60 moving sideways between 50 DMA (₹332.57) and 200 DMA (₹336.89); conviction (4/5) thesis INTACT above invalidation (₹286.88).                                                                                                 | INTACT          |            4 |
| GAIL       | Oil & Gas            | 1.8%     | +22.19%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +22.19%, position weight 1.8%; conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                               | INTACT          |            4 |
| JIOFIN     | Financial Services   | 1.7%     | -8.50%         | N/A             | SELL        | Exit all 53 sh (~₹11,260)           | Thesis invalidated: Price ₹212.45 <= invalidation price ₹213.61.                                                                                                                                                                                               | INVALIDATED     |            3 |
| NTPGRE     | Power                | 1.7%     | -25.05%        | N/A             | SELL        | Exit all 138 sh (~₹11,171)          | Thesis invalidated: Price ₹80.95 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.3%     | -10.12%        | N/A             | SELL        | Exit all 39 sh (~₹8,537)            | Trend exit: month-end close ₹223.40 < 10-month average ₹242.76. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.3%     | +15.46%        | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.9%     | +6.91%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +6.91%, position weight 0.9%; conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                                | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.7%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting     | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.7%     | +6.91%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +6.91%, position weight 0.7%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | +0.82%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹23.38 moving sideways between 50 DMA (₹22.61) and 200 DMA (₹22.74); conviction (4/5) thesis INTACT above invalidation (₹20.41).                                                                                                     | INTACT          |            4 |
| HDF250     | Broad Market         | 0.7%     | +3.40%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| NHPC       | Power                | 0.6%     | +31.38%        | N/A             | HOLD        | Hold                                | Pullback hold: Price ₹76.75 < 200 DMA (₹76.92) with return +31.38%; thesis remains INTACT above invalidation (₹53.75).                                                                                                                                         | INTACT          |            3 |
| NTPC       | Power                | 0.6%     | +15.45%        | N/A             | SELL        | Exit all 12 sh (~₹3,841)            | Trend exit: month-end close ₹335.35 < 10-month average ₹348.66. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| SJVLIM     | Power                | 0.6%     | -36.16%        | N/A             | SELL        | Exit all 67 sh (~₹3,747)            | Thesis invalidated: Price ₹55.92 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| GUJPPL     | Infrastructure       | 0.5%     | +90.38%        | ₹133.52         | HOLD        | Hold                                | Consolidation hold: Price ₹162.55 moving sideways between 50 DMA (₹166.95) and 200 DMA (₹154.31); conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                  | INTACT          |            3 |
| NIPNIT     | IT                   | 0.4%     | +17.92%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +17.92%, position weight 0.4%; conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                                | INTACT          |            4 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting     | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| TATPOW     | Power                | 0.4%     | +16.03%        | N/A             | SELL        | Exit all 8 sh (~₹2,632)             | Trend exit: month-end close ₹323.05 < 10-month average ₹375.19. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.3%     | +85.45%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,289)            | Trend exit: month-end close ₹229.15 < 10-month average ₹233.73. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +11.94%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +11.94%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹295.91 vs 200-day average ₹272.97 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Banking**: 20.3%
* **Oil & Gas**: 19.9%
* **Commodities**: 8.4%
* **Power**: 8.0%
* **IT**: 7.1%
* **Consumption**: 5.3%
* **Broad Market**: 5.2%
* **Defense**: 5.2%
* **Insurance**: 5.1%
* **Financial Services**: 4.1%
* **Consumer Electronics**: 3.5%
* **Telecom**: 2.6%
* **Auto**: 2.5%
* **Pharma**: 1.6%
* **Infrastructure**: 1.2%
* **Financials (combined)**: 29.5%
### Risk Factor Groups Concentration

Portfolio exposure across macro risk buckets (Risk Cap: **25.0%**):

| Risk Group        | Exposure   | Cap   | Status    | Top Constituents                                                                        |
|:------------------|:-----------|:------|:----------|:----------------------------------------------------------------------------------------|
| Financials        | 29.5%      | 25.0% | ⚠️ BREACH | FEDBAN (2.6%), HDFBAN (17.5%), KOTAKBKETF (0.3%), JIOFIN (1.7%), TATCAP (2.4%), +1 more |
| Energy & Power    | 27.9%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.6%), SJVLIM (0.6%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.6%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.8%), HINPET (0.9%), PETLNG (0.7%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.4%       | 25.0% | OK        | ICIGOL (4.1%), ICIPSE (4.3%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.5%           | 18.01%             | +0.44% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 14.8%           | 15.13%             | +0.33% via ICINIF                        |
| WIPRO    | 6.6%            | 6.62%              | Direct only                              |
| TATGLO   | 5.3%            | 5.26%              | Direct only                              |
| BHAELE   | 5.2%            | 5.18%              | Direct only                              |
| LIC      | 5.1%            | 5.05%              | Direct only                              |
| ICIPSE   | 4.3%            | 4.33%              | Direct only                              |
| JSWENE   | 4.1%            | 4.12%              | Direct only                              |
| ICIGOL   | 4.1%            | 4.10%              | Direct only                              |
| ICINIF   | 3.9%            | 3.87%              | Direct only                              |
| LGELEC   | 3.5%            | 3.52%              | Direct only                              |
| IDECEL   | 2.6%            | 2.64%              | Direct only                              |
| FEDBAN   | 2.6%            | 2.56%              | +0.01% via KOTAKBKETF                    |
| ASHLEY   | 2.5%            | 2.47%              | Direct only                              |
| TATCAP   | 2.4%            | 2.37%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.2%** (Target: 50.0%, Gap: +44.8%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.8%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.9%     | ₹25,319 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,536  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,370  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 17.5%    | ₹114,465 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 14.8%    | ₹96,908  | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.3%     | ₹8,227   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,841   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.6%     | ₹43,340  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 5.1%     | ₹33,072  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.5%     | ₹23,028  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.6%     | ₹16,714  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.5%     | ₹16,154  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.4%     | ₹15,530  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.8%     | ₹11,594  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,537   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.7%     | ₹4,724   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,900   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,632   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹2,000   | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.3%     | ₹34,419  | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.2%     | ₹33,896  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.3%     | ₹28,340  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.1%     | ₹27,000  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.7%     | ₹11,260  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹11,171  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.9%     | ₹5,568   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.7%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.6%     | ₹4,221   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.6%     | ₹3,747   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,251   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.1%     | ₹26,830  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.6%     | ₹17,295  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.3%     | ₹2,289   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹2,000)  |
| SEQSCI     | Pharma         | 0.3%     |            2 | Exit all 10 sh (~₹2,289)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,632)   |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,900)  |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,251)  |
| SJVLIM     | Power          | 0.6%     |            3 | Exit all 67 sh (~₹3,747)  |
| NHPC       | Power          | 0.6%     |            3 | Exit all 55 sh (~₹4,221)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,370)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,536) |
| PETLNG     | Oil & Gas      | 0.7%     |            4 | Exit all 14 sh (~₹4,724)  |
| ENGIND     | Infrastructure | 0.7%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.9%     |            3 | Exit all 14 sh (~₹5,568)  |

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
| Total Unrealised LTCG (> 365 days)    | ₹47,812.28  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹47,812.28  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹7,516.81   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹140,879**, Tax savings potential: **₹19,813**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹880.50  | ₹1455.47   | ₹31,624             | LTCG      | ₹3,953                |
| RELIND   |       57 | ₹1275.10 | ₹1746.39   | ₹26,863             | LTCG/STCG | ₹3,436                |
| LIC      |       45 | ₹413.40  | ₹895.05    | ₹21,674             | LTCG      | ₹2,709                |
| ICIPSE   |      193 | ₹146.84  | ₹250.36    | ₹19,978             | STCG      | ₹3,996                |
| WIPRO    |      170 | ₹197.00  | ₹304.31    | ₹18,243             | LTCG/STCG | ₹2,312                |
| ICIGOL   |      250 | ₹107.32  | ₹138.24    | ₹7,730              | STCG      | ₹1,546                |
| JSWENE   |       28 | ₹500.00  | ₹668.00    | ₹4,704              | LTCG      | ₹588                  |
| JIOFIN   |       28 | ₹212.45  | ₹344.38    | ₹3,694              | LTCG      | ₹462                  |
| ASHLEY   |       39 | ₹152.40  | ₹218.80    | ₹2,590              | LTCG      | ₹324                  |
| SJVLIM   |       67 | ₹55.92   | ₹86.95     | ₹2,079              | LTCG      | ₹260                  |

*Showing top 10 of 17 loss-harvest candidates.*


