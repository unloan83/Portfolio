# Orchestrated Multi-Agent Portfolio Audit - 2026-12-31

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-12-30
* **Portfolio XIRR**: **-6.13%** (Current Traded Positions Value: ₹484,267)
* **Benchmark XIRR**: **7.22%** (Simulated Benchmark Value: ₹675,073)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| FEDBAN     |         48 |           48 | ₹16,094         | 28.88%  | Full                 |
| KOTAKBKETF |         30 |           30 | ₹1,953          | 25.47%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹15,810         | 19.41%  | Full                 |
| NIPNIT     |         76 |           76 | ₹2,670          | 15.94%  | Full                 |
| GUJPPL     |         20 |           20 | ₹3,202          | 15.03%  | Full                 |
| ENGIND     |         21 |           21 | ₹4,866          | 14.65%  | Full                 |
| BHAELE     |         80 |           48 | ₹19,200         | 14.00%  | Partial (48/80 sh)   |
| SEQSCI     |         10 |           10 | ₹2,186          | 13.49%  | Full                 |
| GAIL       |         61 |           61 | ₹10,919         | 12.06%  | Full                 |
| ICINIF     |         86 |           86 | ₹24,584         | 10.42%  | Full                 |
| NHPC       |         55 |           55 | ₹4,210          | 9.50%   | Full                 |
| DRREDD     |          6 |            6 | ₹8,148          | 7.88%   | Full                 |
| TATGLO     |         30 |           30 | ₹32,874         | 6.56%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,804          | 4.79%   | Full                 |
| NTPC       |         12 |           12 | ₹3,804          | 4.76%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,529          | 3.91%   | Full                 |
| HINPET     |         14 |           14 | ₹5,522          | 3.46%   | Full                 |
| HDF250     |         24 |           24 | ₹4,295          | 3.17%   | Full                 |
| JSWENE     |         54 |           54 | ₹26,042         | -1.47%  | Full                 |
| MIR150     |        194 |          194 | ₹4,396          | -4.41%  | Full                 |
| GUJGA      |          7 |            7 | ₹2,808          | -7.15%  | Full                 |
| ONGC       |         39 |           39 | ₹8,424          | -7.98%  | Full                 |
| HDFBAN     |        130 |           75 | ₹63,806         | -9.27%  | Partial (75/130 sh)  |
| RELIND     |         76 |           74 | ₹90,354         | -9.97%  | Partial (74/76 sh)   |
| SJVLIM     |         67 |           67 | ₹3,960          | -11.80% | Full                 |
| ASHLEY     |        106 |           53 | ₹7,115          | -12.03% | Partial (53/106 sh)  |
| JIOFIN     |         53 |           28 | ₹5,645          | -19.25% | Partial (28/53 sh)   |
| WIPRO      |        220 |          170 | ₹31,141         | -19.46% | Partial (170/220 sh) |
| ICIGOL     |        250 |          250 | ₹26,208         | -28.66% | Full                 |
| ICIPSE     |        193 |          193 | ₹28,539         | -47.22% | Full                 |
| LIC        |         80 |           45 | ₹18,162         | -47.79% | Partial (45/80 sh)   |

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
| HDFBAN     | Banking              | 17.6%    | +15.59%        | N/A             | TRIM        | Trim 71 sh (~₹60,403) → 8.0% weight | Position cap breach: Weight 17.6% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 14.7%    | +5.38%         | N/A             | TRIM        | Trim 35 sh (~₹42,735) → 8.0% weight | Position cap breach: Weight 14.7% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| WIPRO      | IT                   | 6.4%     | -22.52%        | N/A             | SELL        | Exit all 220 sh (~₹40,300)          | Thesis invalidated: Price ₹183.18 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| TATGLO     | Consumption          | 5.2%     | +36.87%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +36.87%, position weight 5.2%; conviction (3/5) thesis INTACT above invalidation (₹736.57).                                                                                                               | INTACT          |            3 |
| LIC        | Insurance            | 5.1%     | -55.06%        | N/A             | SELL        | Exit all 80 sh (~₹32,288)           | Thesis invalidated: Price ₹403.60 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| BHAELE     | Defense              | 5.1%     | +153.44%       | ₹330.97         | HOLD        | Hold                                | Pullback hold: Price ₹400.00 < 200 DMA (₹410.66) with return +153.44%; thesis remains INTACT above invalidation (₹145.20).                                                                                                                                     | INTACT          |            3 |
| ICIPSE     | Commodities          | 4.5%     | -41.15%        | N/A             | SELL        | Exit all 193 sh (~₹28,539)          | Thesis invalidated: Price ₹147.87 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ICIGOL     | Commodities          | 4.2%     | -24.44%        | N/A             | SELL        | Exit all 250 sh (~₹26,208)          | Thesis invalidated: Price ₹104.83 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| JSWENE     | Power                | 4.1%     | -5.20%         | N/A             | SELL        | Exit all 54 sh (~₹26,042)           | Trend exit: month-end close ₹478.20 < 10-month average ₹523.98. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICINIF     | Broad Market         | 3.9%     | +5.45%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +5.45%, position weight 3.9%; conviction (4/5) thesis INTACT above invalidation (₹238.55).                                                                                                                | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.3%     | +42.25%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1621.70 moving sideways between 50 DMA (₹1719.74) and 200 DMA (₹1616.53); conviction (4/5) thesis INTACT above invalidation (₹1003.20).                                                                                             | INTACT          |            4 |
| FEDBAN     | Banking              | 2.6%     | +123.70%       | ₹264.63         | HOLD        | Hold                                | Consolidation hold: Price ₹335.30 moving sideways between 50 DMA (₹349.75) and 200 DMA (₹323.79); conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                 | INTACT          |            4 |
| IDECEL     | Telecom              | 2.5%     | +42.63%        | N/A             | SELL        | Exit all 1500 sh (~₹15,810)         | Trend exit: month-end close ₹11.64 < 10-month average ₹12.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| TATCAP     | Financial Services   | 2.5%     | +5.21%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹343.00 moving sideways between 50 DMA (₹335.87) and 200 DMA (₹337.20); conviction (4/5) thesis INTACT above invalidation (₹286.88).                                                                                                 | INTACT          |            4 |
| ASHLEY     | Auto                 | 2.3%     | +35.63%        | N/A             | SELL        | Exit all 106 sh (~₹14,230)          | Trend exit: month-end close ₹152.22 < 10-month average ₹161.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| GAIL       | Oil & Gas            | 1.7%     | +15.08%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹179.00 moving sideways between 50 DMA (₹179.49) and 200 DMA (₹165.94); conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                 | INTACT          |            4 |
| NTPGRE     | Power                | 1.7%     | -27.58%        | N/A             | SELL        | Exit all 138 sh (~₹10,793)          | Thesis invalidated: Price ₹78.21 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| JIOFIN     | Financial Services   | 1.7%     | -13.17%        | N/A             | SELL        | Exit all 53 sh (~₹10,685)           | Thesis invalidated: Price ₹201.61 <= invalidation price ₹213.61.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.3%     | -11.30%        | N/A             | SELL        | Exit all 39 sh (~₹8,424)            | Trend exit: month-end close ₹223.40 < 10-month average ₹242.76. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.3%     | +14.35%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +14.35%, position weight 1.3%; conviction (5/5) thesis INTACT above invalidation (₹1009.47).                                                                                                              | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.9%     | +6.02%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +6.02%, position weight 0.9%; conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                                | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.8%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting     | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.8%     | +8.73%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +8.73%, position weight 0.8%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | -2.29%         | N/A             | HOLD        | Hold                                | Pullback hold: Price ₹22.66 < 200 DMA (₹22.79) with return -2.29%; thesis remains INTACT above invalidation (₹20.41).                                                                                                                                          | INTACT          |            4 |
| HDF250     | Broad Market         | 0.7%     | +1.62%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| NHPC       | Power                | 0.7%     | +31.02%        | N/A             | HOLD        | Hold                                | Pullback hold: Price ₹76.54 < 200 DMA (₹77.02) with return +31.02%; thesis remains INTACT above invalidation (₹53.75).                                                                                                                                         | INTACT          |            3 |
| SJVLIM     | Power                | 0.6%     | -32.53%        | N/A             | SELL        | Exit all 67 sh (~₹3,960)            | Thesis invalidated: Price ₹59.10 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| NTPC       | Power                | 0.6%     | +14.35%        | N/A             | SELL        | Exit all 12 sh (~₹3,804)            | Trend exit: month-end close ₹335.35 < 10-month average ₹348.66. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| GUJPPL     | Infrastructure       | 0.5%     | +87.50%        | ₹133.52         | HOLD        | Hold                                | Consolidation hold: Price ₹160.09 moving sideways between 50 DMA (₹165.79) and 200 DMA (₹154.08); conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                  | INTACT          |            3 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting     | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| NIPNIT     | IT                   | 0.4%     | +8.56%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹35.13 moving sideways between 50 DMA (₹36.11) and 200 DMA (₹33.43); conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                     | INTACT          |            4 |
| TATPOW     | Power                | 0.4%     | +11.50%        | N/A             | SELL        | Exit all 8 sh (~₹2,529)             | Trend exit: month-end close ₹323.05 < 10-month average ₹375.19. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.3%     | +77.04%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,186)            | Trend exit: month-end close ₹229.15 < 10-month average ₹233.73. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +9.27%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +9.27%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                 | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹287.34 vs 200-day average ₹273.18 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Banking**: 20.4%
* **Oil & Gas**: 19.9%
* **Commodities**: 8.7%
* **Power**: 8.2%
* **IT**: 6.8%
* **Broad Market**: 5.3%
* **Consumption**: 5.2%
* **Insurance**: 5.1%
* **Defense**: 5.1%
* **Financial Services**: 4.2%
* **Consumer Electronics**: 3.3%
* **Telecom**: 2.5%
* **Auto**: 2.3%
* **Pharma**: 1.6%
* **Infrastructure**: 1.3%
* **Financials (combined)**: 29.8%
### Risk Factor Groups Concentration

Portfolio exposure across macro risk buckets (Risk Cap: **25.0%**):

| Risk Group        | Exposure   | Cap   | Status    | Top Constituents                                                                        |
|:------------------|:-----------|:------|:----------|:----------------------------------------------------------------------------------------|
| Financials        | 29.8%      | 25.0% | ⚠️ BREACH | FEDBAN (2.6%), HDFBAN (17.6%), KOTAKBKETF (0.3%), JIOFIN (1.7%), TATCAP (2.5%), +1 more |
| Energy & Power    | 28.1%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.7%), SJVLIM (0.6%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.8%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.7%), HINPET (0.9%), PETLNG (0.8%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.7%       | 25.0% | OK        | ICIGOL (4.2%), ICIPSE (4.5%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.6%           | 18.11%             | +0.45% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 14.7%           | 15.08%             | +0.33% via ICINIF                        |
| WIPRO    | 6.4%            | 6.40%              | Direct only                              |
| TATGLO   | 5.2%            | 5.22%              | Direct only                              |
| LIC      | 5.1%            | 5.13%              | Direct only                              |
| BHAELE   | 5.1%            | 5.08%              | Direct only                              |
| ICIPSE   | 4.5%            | 4.53%              | Direct only                              |
| ICIGOL   | 4.2%            | 4.16%              | Direct only                              |
| JSWENE   | 4.1%            | 4.14%              | Direct only                              |
| ICINIF   | 3.9%            | 3.91%              | Direct only                              |
| LGELEC   | 3.3%            | 3.35%              | Direct only                              |
| FEDBAN   | 2.6%            | 2.56%              | +0.01% via KOTAKBKETF                    |
| IDECEL   | 2.5%            | 2.51%              | Direct only                              |
| TATCAP   | 2.5%            | 2.51%              | Direct only                              |
| ASHLEY   | 2.3%            | 2.26%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.3%** (Target: 50.0%, Gap: +44.7%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.7%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.9%     | ₹24,584 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,396  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,295  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 17.6%    | ₹110,598 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 14.7%    | ₹92,796  | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.3%     | ₹8,148   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,804   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.4%     | ₹40,300  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 5.1%     | ₹32,288  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.3%     | ₹21,082  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.6%     | ₹16,094  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.5%     | ₹15,778  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.3%     | ₹14,230  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.7%     | ₹10,919  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,424   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.8%     | ₹4,804   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,670   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,529   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹1,953   | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.2%     | ₹32,874  | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.1%     | ₹32,000  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.5%     | ₹28,539  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.1%     | ₹26,042  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹10,793  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.7%     | ₹10,685  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.9%     | ₹5,522   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.8%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.7%     | ₹4,210   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.6%     | ₹3,960   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,202   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.2%     | ₹26,208  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.5%     | ₹15,810  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.3%     | ₹2,186   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹1,953)  |
| SEQSCI     | Pharma         | 0.3%     |            2 | Exit all 10 sh (~₹2,186)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,529)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,670)  |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,202)  |
| SJVLIM     | Power          | 0.6%     |            3 | Exit all 67 sh (~₹3,960)  |
| NHPC       | Power          | 0.7%     |            3 | Exit all 55 sh (~₹4,210)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,295)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,396) |
| PETLNG     | Oil & Gas      | 0.8%     |            4 | Exit all 14 sh (~₹4,804)  |
| ENGIND     | Infrastructure | 0.8%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.9%     |            3 | Exit all 14 sh (~₹5,522)  |

### Thesis Governance & Review Status
⚠️ **29 holdings are past their scheduled Review_By date:**

- **ASHLEY** (Review By: 2026-12-26): Long-term wealth building through conviction in the company’s commercial-vehicle franchise and growth potential.
- **TATCAP** (Review By: 2026-12-26): Long-term wealth building through conviction in the company’s financial-services franchise and growth potential.
- **FEDBAN** (Review By: 2026-12-26): Long-term wealth building through conviction in the bank’s improving franchise, earnings potential, and growth.
- **HDFBAN** (Review By: 2026-12-26): Long-term wealth building through conviction in the bank’s scale, quality franchise, and sustained growth potential.
- **LGELEC** (Review By: 2026-12-26): Long-term wealth building through conviction in the company’s consumer-electronics franchise and growth potential.
- **HDF250** (Review By: 2026-12-26): Conservative long-term wealth building through diversified market exposure.
- **ICIGOL** (Review By: 2026-12-26): Tactical precious-metal trend buy; not a core wealth-building holding.
- **ICINIF** (Review By: 2026-12-26): Conservative long-term wealth building through diversified large-cap market exposure.
- **NIPNIT** (Review By: 2026-12-26): Long-term wealth building through diversified sector/index exposure.
- **KOTAKBKETF** (Review By: 2026-12-26): Long-term wealth building through diversified banking sector ETF exposure.
- **JIOFIN** (Review By: 2026-12-26): Long-term wealth building through conviction in the company’s expanding financial-services platform and growth potential.
- **WIPRO** (Review By: 2026-12-26): Long-term wealth building through conviction in the company’s technology-services franchise and recovery/growth potential.
- **ENGIND** (Review By: 2026-12-26): Long-term wealth building through conviction in the company’s engineering capabilities and infrastructure growth opportunity.
- **LIC** (Review By: 2026-12-26): Long-term wealth building through conviction in the insurer’s scale, distribution strength, and long-term growth potential.
- **MIR150** (Review By: 2026-12-26): Conservative long-term wealth building through diversified mid-cap exposure.
- **SEQSCI** (Review By: 2026-12-26): Higher-risk long-term wealth opportunity based on business recovery and growth execution.
- **JSWENE** (Review By: 2026-12-26): Long-term wealth building through conviction in the company’s power platform and energy-demand growth potential.
- **NHPC** (Review By: 2026-12-26): Long-term wealth building through conviction in the company’s hydro/renewable power assets and capacity-growth potential.
- **NTPC** (Review By: 2026-12-26): Long-term wealth building through conviction in the company’s scale, cash-generating power business, and energy-transition growth.
- **NTPGRE** (Review By: 2026-12-26): Long-term wealth building through conviction in renewable-energy expansion and India’s clean-power growth opportunity.
- **SJVLIM** (Review By: 2026-12-26): Long-term wealth building through conviction in the company’s renewable/hydropower expansion and long-term growth potential.
- **TATPOW** (Review By: 2026-12-26): Long-term wealth building through conviction in the company’s integrated power franchise and clean-energy growth potential.
- **GAIL** (Review By: 2026-12-26): Long-term wealth building through conviction in the company’s gas infrastructure franchise and India’s rising gas demand.
- **GUJGA** (Review By: 2026-12-26): Long-term wealth building through conviction in the company’s city-gas franchise and long-term gas-demand growth.
- **HINPET** (Review By: 2026-12-26): Long-term wealth building through conviction in the company’s refining/marketing franchise and earnings potential.
- **ONGC** (Review By: 2026-12-26): Long-term wealth building through conviction in the company’s upstream energy assets, cash generation, and value potential.
- **PETLNG** (Review By: 2026-12-26): Long-term wealth building through conviction in the company’s LNG infrastructure and India’s long-term gas-demand growth.
- **RELIND** (Review By: 2026-12-26): Long-term wealth building through conviction in the company’s diversified energy, consumer, and digital growth platforms.
- **IDECEL** (Review By: 2026-12-26): Turnaround-led wealth opportunity; dependent on business recovery and execution.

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
| Total Unrealised LTCG (> 365 days)    | ₹41,238.49  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹41,238.49  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹5,366.36   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹150,766**, Tax savings potential: **₹21,304**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹850.75  | ₹1455.47   | ₹33,260             | LTCG      | ₹4,157                |
| RELIND   |       67 | ₹1221.00 | ₹1671.95   | ₹30,214             | LTCG/STCG | ₹3,956                |
| LIC      |       45 | ₹403.60  | ₹895.05    | ₹22,115             | LTCG      | ₹2,764                |
| WIPRO    |      170 | ₹183.18  | ₹304.31    | ₹20,592             | LTCG/STCG | ₹2,730                |
| ICIPSE   |      193 | ₹147.87  | ₹250.36    | ₹19,780             | STCG      | ₹3,956                |
| ICIGOL   |      250 | ₹104.83  | ₹138.24    | ₹8,352              | STCG      | ₹1,670                |
| JSWENE   |       28 | ₹482.25  | ₹668.00    | ₹5,201              | LTCG      | ₹650                  |
| JIOFIN   |       28 | ₹201.61  | ₹344.38    | ₹3,998              | LTCG      | ₹500                  |
| ASHLEY   |       45 | ₹134.25  | ₹209.07    | ₹3,367              | LTCG      | ₹421                  |
| SJVLIM   |       67 | ₹59.10   | ₹86.95     | ₹1,866              | LTCG      | ₹233                  |

*Showing top 10 of 17 loss-harvest candidates.*


