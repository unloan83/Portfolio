# Orchestrated Multi-Agent Portfolio Audit - 2026-12-07

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-12-07
* **Portfolio XIRR**: **-4.03%** (Current Traded Positions Value: ₹511,049)
* **Benchmark XIRR**: **8.41%** (Simulated Benchmark Value: ₹692,337)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| NIPNIT     |         76 |           76 | ₹2,912          | 40.79%  | Full                 |
| KOTAKBKETF |         30 |           30 | ₹1,998          | 40.54%  | Full                 |
| FEDBAN     |         48 |           48 | ₹17,208         | 32.17%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹18,045         | 30.10%  | Full                 |
| GAIL       |         61 |           61 | ₹11,981         | 21.35%  | Full                 |
| ICINIF     |         86 |           86 | ₹25,140         | 17.28%  | Full                 |
| GUJPPL     |         20 |           20 | ₹3,307          | 16.09%  | Full                 |
| BHAELE     |         80 |           48 | ₹20,203         | 16.07%  | Partial (48/80 sh)   |
| SEQSCI     |         10 |           10 | ₹2,346          | 15.49%  | Full                 |
| ENGIND     |         21 |           21 | ₹4,866          | 15.17%  | Full                 |
| DRREDD     |          6 |            6 | ₹8,622          | 11.62%  | Full                 |
| NHPC       |         55 |           55 | ₹4,344          | 10.87%  | Full                 |
| HDF250     |         24 |           24 | ₹4,376          | 8.00%   | Full                 |
| TATGLO     |         30 |           30 | ₹34,122         | 7.44%   | Full                 |
| NTPC       |         12 |           12 | ₹3,945          | 6.14%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,632          | 5.38%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,717          | 3.94%   | Full                 |
| HINPET     |         14 |           14 | ₹5,341          | 1.78%   | Full                 |
| MIR150     |        194 |          194 | ₹4,524          | 1.21%   | Full                 |
| JSWENE     |         54 |           54 | ₹26,460         | -0.96%  | Full                 |
| ONGC       |         39 |           39 | ₹8,813          | -5.14%  | Full                 |
| RELIND     |         76 |           74 | ₹99,086         | -6.88%  | Partial (74/76 sh)   |
| GUJGA      |          7 |            7 | ₹2,808          | -7.38%  | Full                 |
| ASHLEY     |        106 |           53 | ₹7,961          | -8.77%  | Partial (53/106 sh)  |
| HDFBAN     |        130 |           75 | ₹65,175         | -8.92%  | Partial (75/130 sh)  |
| SJVLIM     |         67 |           67 | ₹3,645          | -14.42% | Full                 |
| WIPRO      |        220 |          170 | ₹34,153         | -16.20% | Partial (170/220 sh) |
| JIOFIN     |         53 |           28 | ₹6,087          | -17.17% | Partial (28/53 sh)   |
| ICIGOL     |        250 |          250 | ₹27,577         | -25.80% | Full                 |
| ICIPSE     |        193 |          193 | ₹30,255         | -45.95% | Full                 |
| LIC        |         80 |           45 | ₹18,400         | -49.03% | Partial (45/80 sh)   |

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
| HDFBAN     | Banking              | 17.1%    | +18.07%        | N/A             | TRIM        | Trim 70 sh (~₹60,830) → 7.9% weight | Position cap breach: Weight 17.1% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 15.4%    | +15.56%        | N/A             | TRIM        | Trim 37 sh (~₹49,543) → 7.9% weight | Position cap breach: Weight 15.4% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| WIPRO      | IT                   | 6.7%     | -15.02%        | N/A             | SELL        | Exit all 220 sh (~₹44,198)          | Thesis invalidated: Price ₹200.90 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| TATGLO     | Consumption          | 5.2%     | +42.06%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1137.40 moving sideways between 50 DMA (₹1040.74) and 200 DMA (₹1085.23); conviction (3/5) thesis INTACT above invalidation (₹736.57).                                                                                              | INTACT          |            3 |
| BHAELE     | Defense              | 5.1%     | +166.68%       | ₹330.97         | HOLD        | Hold                                | Consolidation hold: Price ₹420.90 moving sideways between 50 DMA (₹389.84) and 200 DMA (₹412.36); conviction (3/5) thesis INTACT above invalidation (₹145.20).                                                                                                 | INTACT          |            3 |
| LIC        | Insurance            | 4.9%     | -54.47%        | N/A             | SELL        | Exit all 80 sh (~₹32,712)           | Thesis invalidated: Price ₹408.90 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| ICIPSE     | Commodities          | 4.6%     | -37.61%        | N/A             | SELL        | Exit all 193 sh (~₹30,255)          | Thesis invalidated: Price ₹156.76 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ICIGOL     | Commodities          | 4.2%     | -20.49%        | N/A             | SELL        | Exit all 250 sh (~₹27,577)          | Thesis invalidated: Price ₹110.31 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| JSWENE     | Power                | 4.0%     | -3.68%         | N/A             | SELL        | Exit all 54 sh (~₹26,460)           | Trend exit: month-end close ₹478.20 < 10-month average ₹523.98. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICINIF     | Broad Market         | 3.8%     | +7.84%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +7.84%, position weight 3.8%; conviction (4/5) thesis INTACT above invalidation (₹238.55).                                                                                                                | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.4%     | +52.04%        | ₹1285.20        | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| IDECEL     | Telecom              | 2.7%     | +62.79%        | ₹11.05          | SELL        | Exit all 1500 sh (~₹18,045)         | Trend exit: month-end close ₹11.64 < 10-month average ₹12.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| FEDBAN     | Banking              | 2.6%     | +139.18%       | ₹264.63         | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +139.18%, position weight 2.6%; conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                              | INTACT          |            4 |
| ASHLEY     | Auto                 | 2.4%     | +51.75%        | ₹147.37         | SELL        | Exit all 106 sh (~₹15,921)          | Trend exit: month-end close ₹152.22 < 10-month average ₹161.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| TATCAP     | Financial Services   | 2.3%     | +2.70%         | N/A             | HOLD        | Hold                                | Pullback hold: Price ₹334.80 < 200 DMA (₹337.35) with return +2.70%; thesis remains INTACT above invalidation (₹286.88).                                                                                                                                       | INTACT          |            4 |
| GAIL       | Oil & Gas            | 1.8%     | +26.27%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +26.27%, position weight 1.8%; conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                               | INTACT          |            4 |
| JIOFIN     | Financial Services   | 1.7%     | -6.37%         | N/A             | SELL        | Exit all 53 sh (~₹11,522)           | Trend exit: month-end close ₹224.55 < 10-month average ₹234.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| NTPGRE     | Power                | 1.7%     | -24.68%        | N/A             | SELL        | Exit all 138 sh (~₹11,226)          | Thesis invalidated: Price ₹81.35 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.3%     | -7.21%         | N/A             | SELL        | Exit all 39 sh (~₹8,813)            | Trend exit: month-end close ₹223.40 < 10-month average ₹242.76. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.3%     | +21.00%        | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.8%     | +2.55%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹381.50 moving sideways between 50 DMA (₹361.84) and 200 DMA (₹365.92); conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                 | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.7%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting     | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.7%     | +6.75%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +6.75%, position weight 0.7%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | +0.56%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹23.32 moving sideways between 50 DMA (₹22.54) and 200 DMA (₹22.71); conviction (4/5) thesis INTACT above invalidation (₹20.41).                                                                                                     | INTACT          |            4 |
| HDF250     | Broad Market         | 0.7%     | +3.54%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| NHPC       | Power                | 0.7%     | +35.21%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹78.99 moving sideways between 50 DMA (₹75.42) and 200 DMA (₹76.87); conviction (3/5) thesis INTACT above invalidation (₹53.75).                                                                                                     | INTACT          |            3 |
| NTPC       | Power                | 0.6%     | +18.58%        | N/A             | SELL        | Exit all 12 sh (~₹3,945)            | Trend exit: month-end close ₹335.35 < 10-month average ₹348.66. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| SJVLIM     | Power                | 0.6%     | -37.89%        | N/A             | SELL        | Exit all 67 sh (~₹3,645)            | Thesis invalidated: Price ₹54.40 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| GUJPPL     | Infrastructure       | 0.5%     | +93.65%        | ₹133.52         | HOLD        | Hold                                | Consolidation hold: Price ₹165.34 moving sideways between 50 DMA (₹165.99) and 200 DMA (₹154.29); conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                  | INTACT          |            3 |
| NIPNIT     | IT                   | 0.4%     | +18.39%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +18.39%, position weight 0.4%; conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                                | INTACT          |            4 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting     | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| TATPOW     | Power                | 0.4%     | +16.03%        | N/A             | SELL        | Exit all 8 sh (~₹2,632)             | Trend exit: month-end close ₹323.05 < 10-month average ₹375.19. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.4%     | +90.06%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,346)            | Trend exit: month-end close ₹229.15 < 10-month average ₹233.73. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +11.80%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +11.80%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹295.10 vs 200-day average ₹272.86 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Oil & Gas**: 20.5%
* **Banking**: 20.0%
* **Commodities**: 8.7%
* **Power**: 7.9%
* **IT**: 7.1%
* **Consumption**: 5.2%
* **Broad Market**: 5.1%
* **Defense**: 5.1%
* **Insurance**: 4.9%
* **Financial Services**: 4.1%
* **Consumer Electronics**: 3.4%
* **Telecom**: 2.7%
* **Auto**: 2.4%
* **Pharma**: 1.7%
* **Infrastructure**: 1.2%
* **Financials (combined)**: 29.0%
### Risk Factor Groups Concentration

Portfolio exposure across macro risk buckets (Risk Cap: **25.0%**):

| Risk Group        | Exposure   | Cap   | Status    | Top Constituents                                                                        |
|:------------------|:-----------|:------|:----------|:----------------------------------------------------------------------------------------|
| Financials        | 29.0%      | 25.0% | ⚠️ BREACH | FEDBAN (2.6%), HDFBAN (17.1%), KOTAKBKETF (0.3%), JIOFIN (1.7%), TATCAP (2.3%), +1 more |
| Energy & Power    | 28.4%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.7%), SJVLIM (0.6%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.3%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.8%), HINPET (0.8%), PETLNG (0.7%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.7%       | 25.0% | OK        | ICIGOL (4.2%), ICIPSE (4.6%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.1%           | 17.59%             | +0.44% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 15.4%           | 15.70%             | +0.32% via ICINIF                        |
| WIPRO    | 6.7%            | 6.68%              | Direct only                              |
| TATGLO   | 5.2%            | 5.16%              | Direct only                              |
| BHAELE   | 5.1%            | 5.09%              | Direct only                              |
| LIC      | 4.9%            | 4.94%              | Direct only                              |
| ICIPSE   | 4.6%            | 4.57%              | Direct only                              |
| ICIGOL   | 4.2%            | 4.17%              | Direct only                              |
| JSWENE   | 4.0%            | 4.00%              | Direct only                              |
| ICINIF   | 3.8%            | 3.80%              | Direct only                              |
| LGELEC   | 3.4%            | 3.40%              | Direct only                              |
| IDECEL   | 2.7%            | 2.73%              | Direct only                              |
| FEDBAN   | 2.6%            | 2.61%              | +0.01% via KOTAKBKETF                    |
| ASHLEY   | 2.4%            | 2.41%              | Direct only                              |
| TATCAP   | 2.3%            | 2.33%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.1%** (Target: 50.0%, Gap: +44.9%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.9%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.8%     | ₹25,140 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,524  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,376  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 17.1%    | ₹112,970 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 15.4%    | ₹101,764 | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.3%     | ₹8,622   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,945   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.7%     | ₹44,198  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 4.9%     | ₹32,712  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.4%     | ₹22,532  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.6%     | ₹17,208  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.4%     | ₹15,921  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.3%     | ₹15,401  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.8%     | ₹11,981  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,813   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.7%     | ₹4,717   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,912   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,632   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹1,998   | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.2%     | ₹34,122  | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.1%     | ₹33,672  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.6%     | ₹30,255  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.0%     | ₹26,460  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.7%     | ₹11,522  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹11,226  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.8%     | ₹5,341   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.7%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.7%     | ₹4,344   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.6%     | ₹3,645   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,307   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.2%     | ₹27,577  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.7%     | ₹18,045  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.4%     | ₹2,346   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹1,998)  |
| SEQSCI     | Pharma         | 0.4%     |            2 | Exit all 10 sh (~₹2,346)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,632)   |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,912)  |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,307)  |
| SJVLIM     | Power          | 0.6%     |            3 | Exit all 67 sh (~₹3,645)  |
| NHPC       | Power          | 0.7%     |            3 | Exit all 55 sh (~₹4,344)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,376)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,524) |
| PETLNG     | Oil & Gas      | 0.7%     |            4 | Exit all 14 sh (~₹4,717)  |
| ENGIND     | Infrastructure | 0.7%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.8%     |            3 | Exit all 14 sh (~₹5,341)  |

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
| Total Unrealised LTCG (> 365 days)    | ₹50,339.83  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹50,339.83  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹8,036.84   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹135,756**, Tax savings potential: **₹18,868**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹869.00  | ₹1455.47   | ₹32,256             | LTCG      | ₹4,032                |
| RELIND   |       27 | ₹1339.00 | ₹2228.99   | ₹24,030             | LTCG      | ₹3,004                |
| LIC      |       45 | ₹408.90  | ₹895.05    | ₹21,877             | LTCG      | ₹2,735                |
| ICIPSE   |      193 | ₹156.76  | ₹250.36    | ₹18,064             | STCG      | ₹3,613                |
| WIPRO    |       70 | ₹200.90  | ₹453.66    | ₹17,693             | LTCG/STCG | ₹2,217                |
| ICIGOL   |      250 | ₹110.31  | ₹138.24    | ₹6,983              | STCG      | ₹1,397                |
| JSWENE   |       28 | ₹490.00  | ₹668.00    | ₹4,984              | LTCG      | ₹623                  |
| JIOFIN   |       28 | ₹217.40  | ₹344.38    | ₹3,556              | LTCG      | ₹444                  |
| ASHLEY   |       41 | ₹150.20  | ₹215.55    | ₹2,679              | LTCG      | ₹335                  |
| SJVLIM   |       67 | ₹54.40   | ₹86.95     | ₹2,181              | LTCG      | ₹273                  |

*Showing top 10 of 17 loss-harvest candidates.*


