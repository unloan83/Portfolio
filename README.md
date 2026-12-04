# Orchestrated Multi-Agent Portfolio Audit - 2026-12-04

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-12-04
* **Portfolio XIRR**: **-4.61%** (Current Traded Positions Value: ₹504,221)
* **Benchmark XIRR**: **8.12%** (Simulated Benchmark Value: ₹686,844)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| KOTAKBKETF |         30 |           30 | ₹1,989          | 39.79%  | Full                 |
| FEDBAN     |         48 |           48 | ₹16,834         | 31.38%  | Full                 |
| NIPNIT     |         76 |           76 | ₹2,791          | 29.87%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹17,715         | 28.84%  | Full                 |
| GAIL       |         61 |           61 | ₹11,611         | 18.52%  | Full                 |
| GUJPPL     |         20 |           20 | ₹3,379          | 16.68%  | Full                 |
| ICINIF     |         86 |           86 | ₹25,039         | 16.61%  | Full                 |
| BHAELE     |         80 |           48 | ₹20,287         | 16.26%  | Partial (48/80 sh)   |
| ENGIND     |         21 |           21 | ₹4,866          | 15.24%  | Full                 |
| SEQSCI     |         10 |           10 | ₹2,264          | 14.62%  | Full                 |
| NHPC       |         55 |           55 | ₹4,328          | 10.76%  | Full                 |
| DRREDD     |          6 |            6 | ₹8,324          | 9.50%   | Full                 |
| HDF250     |         24 |           24 | ₹4,360          | 7.26%   | Full                 |
| TATGLO     |         30 |           30 | ₹33,699         | 7.18%   | Full                 |
| NTPC       |         12 |           12 | ₹3,902          | 5.77%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,593          | 4.87%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,712          | 3.90%   | Full                 |
| HINPET     |         14 |           14 | ₹5,291          | 1.28%   | Full                 |
| MIR150     |        194 |          194 | ₹4,501          | 0.06%   | Full                 |
| JSWENE     |         54 |           54 | ₹26,603         | -0.78%  | Full                 |
| ONGC       |         39 |           39 | ₹8,647          | -6.54%  | Full                 |
| RELIND     |         76 |           74 | ₹98,139         | -7.25%  | Partial (74/76 sh)   |
| GUJGA      |          7 |            7 | ₹2,808          | -7.41%  | Full                 |
| ASHLEY     |        106 |           53 | ₹7,905          | -9.02%  | Partial (53/106 sh)  |
| HDFBAN     |        130 |           75 | ₹64,789         | -9.07%  | Partial (75/130 sh)  |
| SJVLIM     |         67 |           67 | ₹3,621          | -14.65% | Full                 |
| JIOFIN     |         53 |           28 | ₹6,104          | -17.13% | Partial (28/53 sh)   |
| WIPRO      |        220 |          170 | ₹32,883         | -17.83% | Partial (170/220 sh) |
| ICIGOL     |        250 |          250 | ₹26,747         | -29.01% | Full                 |
| ICIPSE     |        193 |          193 | ₹29,259         | -48.65% | Full                 |
| LIC        |         80 |           45 | ₹18,232         | -49.67% | Partial (45/80 sh)   |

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
| HDFBAN     | Banking              | 17.2%    | +17.37%        | N/A             | TRIM        | Trim 70 sh (~₹60,469) → 7.9% weight | Position cap breach: Weight 17.2% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 15.4%    | +14.46%        | N/A             | TRIM        | Trim 37 sh (~₹49,069) → 7.9% weight | Position cap breach: Weight 15.4% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| WIPRO      | IT                   | 6.5%     | -18.18%        | N/A             | SELL        | Exit all 220 sh (~₹42,555)          | Thesis invalidated: Price ₹193.43 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| BHAELE     | Defense              | 5.2%     | +167.79%       | ₹330.97         | HOLD        | Hold                                | Consolidation hold: Price ₹422.65 moving sideways between 50 DMA (₹389.42) and 200 DMA (₹412.44); conviction (3/5) thesis INTACT above invalidation (₹145.20).                                                                                                 | INTACT          |            3 |
| TATGLO     | Consumption          | 5.1%     | +40.30%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1123.30 moving sideways between 50 DMA (₹1037.78) and 200 DMA (₹1085.29); conviction (3/5) thesis INTACT above invalidation (₹736.57).                                                                                              | INTACT          |            3 |
| LIC        | Insurance            | 5.0%     | -54.88%        | N/A             | SELL        | Exit all 80 sh (~₹32,412)           | Thesis invalidated: Price ₹405.15 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| ICIPSE     | Commodities          | 4.5%     | -39.66%        | N/A             | SELL        | Exit all 193 sh (~₹29,259)          | Thesis invalidated: Price ₹151.60 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ICIGOL     | Commodities          | 4.1%     | -22.88%        | N/A             | SELL        | Exit all 250 sh (~₹26,747)          | Thesis invalidated: Price ₹106.99 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| JSWENE     | Power                | 4.1%     | -3.16%         | N/A             | SELL        | Exit all 54 sh (~₹26,603)           | Trend exit: month-end close ₹478.20 < 10-month average ₹523.98. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICINIF     | Broad Market         | 3.8%     | +7.40%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹291.15 moving sideways between 50 DMA (₹270.08) and 200 DMA (₹270.63); conviction (4/5) thesis INTACT above invalidation (₹238.55).                                                                                                 | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.5%     | +53.85%        | ₹1285.20        | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| IDECEL     | Telecom              | 2.7%     | +59.81%        | ₹11.05          | SELL        | Exit all 1500 sh (~₹17,715)         | Trend exit: month-end close ₹11.64 < 10-month average ₹12.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| FEDBAN     | Banking              | 2.6%     | +133.97%       | ₹264.63         | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +133.97%, position weight 2.6%; conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                              | INTACT          |            4 |
| ASHLEY     | Auto                 | 2.4%     | +50.70%        | ₹147.37         | SELL        | Exit all 106 sh (~₹15,811)          | Trend exit: month-end close ₹152.22 < 10-month average ₹161.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| TATCAP     | Financial Services   | 2.4%     | +4.23%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹339.80 moving sideways between 50 DMA (₹332.41) and 200 DMA (₹337.53); conviction (4/5) thesis INTACT above invalidation (₹286.88).                                                                                                 | INTACT          |            4 |
| GAIL       | Oil & Gas            | 1.8%     | +22.37%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +22.37%, position weight 1.8%; conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                               | INTACT          |            4 |
| JIOFIN     | Financial Services   | 1.8%     | -6.11%         | N/A             | SELL        | Exit all 53 sh (~₹11,554)           | Trend exit: month-end close ₹224.55 < 10-month average ₹234.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| NTPGRE     | Power                | 1.7%     | -24.94%        | N/A             | SELL        | Exit all 138 sh (~₹11,186)          | Thesis invalidated: Price ₹81.06 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.3%     | -8.96%         | N/A             | SELL        | Exit all 39 sh (~₹8,647)            | Trend exit: month-end close ₹223.40 < 10-month average ₹242.76. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.3%     | +16.81%        | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.8%     | +1.58%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹377.90 moving sideways between 50 DMA (₹361.39) and 200 DMA (₹366.20); conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                 | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.7%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting     | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.7%     | +6.64%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +6.64%, position weight 0.7%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | +0.04%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹23.20 moving sideways between 50 DMA (₹22.54) and 200 DMA (₹22.71); conviction (4/5) thesis INTACT above invalidation (₹20.41).                                                                                                     | INTACT          |            4 |
| HDF250     | Broad Market         | 0.7%     | +3.16%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| NHPC       | Power                | 0.7%     | +34.70%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹78.69 moving sideways between 50 DMA (₹75.37) and 200 DMA (₹76.86); conviction (3/5) thesis INTACT above invalidation (₹53.75).                                                                                                     | INTACT          |            3 |
| NTPC       | Power                | 0.6%     | +17.30%        | N/A             | SELL        | Exit all 12 sh (~₹3,902)            | Trend exit: month-end close ₹335.35 < 10-month average ₹348.66. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| SJVLIM     | Power                | 0.6%     | -38.30%        | N/A             | SELL        | Exit all 67 sh (~₹3,621)            | Thesis invalidated: Price ₹54.04 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| GUJPPL     | Infrastructure       | 0.5%     | +97.88%        | ₹133.52         | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +97.88%, position weight 0.5%; conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                                | INTACT          |            3 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting     | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| NIPNIT     | IT                   | 0.4%     | +13.50%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +13.50%, position weight 0.4%; conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                                | INTACT          |            4 |
| TATPOW     | Power                | 0.4%     | +14.32%        | N/A             | SELL        | Exit all 8 sh (~₹2,593)             | Trend exit: month-end close ₹323.05 < 10-month average ₹375.19. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.3%     | +83.41%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,264)            | Trend exit: month-end close ₹229.15 < 10-month average ₹233.73. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +11.30%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +11.30%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹293.50 vs 200-day average ₹272.86 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Oil & Gas**: 20.4%
* **Banking**: 20.0%
* **Commodities**: 8.6%
* **Power**: 8.0%
* **IT**: 6.9%
* **Broad Market**: 5.2%
* **Defense**: 5.2%
* **Consumption**: 5.1%
* **Insurance**: 5.0%
* **Financial Services**: 4.2%
* **Consumer Electronics**: 3.5%
* **Telecom**: 2.7%
* **Auto**: 2.4%
* **Pharma**: 1.6%
* **Infrastructure**: 1.3%
* **Financials (combined)**: 29.1%
### Risk Factor Groups Concentration

Portfolio exposure across macro risk buckets (Risk Cap: **25.0%**):

| Risk Group        | Exposure   | Cap   | Status    | Top Constituents                                                                        |
|:------------------|:-----------|:------|:----------|:----------------------------------------------------------------------------------------|
| Financials        | 29.1%      | 25.0% | ⚠️ BREACH | FEDBAN (2.6%), HDFBAN (17.2%), KOTAKBKETF (0.3%), JIOFIN (1.8%), TATCAP (2.4%), +1 more |
| Energy & Power    | 28.4%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.7%), SJVLIM (0.6%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.4%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.8%), HINPET (0.8%), PETLNG (0.7%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.6%       | 25.0% | OK        | ICIGOL (4.1%), ICIPSE (4.5%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.2%           | 17.68%             | +0.44% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 15.4%           | 15.72%             | +0.33% via ICINIF                        |
| WIPRO    | 6.5%            | 6.50%              | Direct only                              |
| BHAELE   | 5.2%            | 5.16%              | Direct only                              |
| TATGLO   | 5.1%            | 5.15%              | Direct only                              |
| LIC      | 5.0%            | 4.95%              | Direct only                              |
| ICIPSE   | 4.5%            | 4.47%              | Direct only                              |
| ICIGOL   | 4.1%            | 4.09%              | Direct only                              |
| JSWENE   | 4.1%            | 4.06%              | Direct only                              |
| ICINIF   | 3.8%            | 3.82%              | Direct only                              |
| LGELEC   | 3.5%            | 3.48%              | Direct only                              |
| IDECEL   | 2.7%            | 2.71%              | Direct only                              |
| FEDBAN   | 2.6%            | 2.58%              | +0.01% via KOTAKBKETF                    |
| ASHLEY   | 2.4%            | 2.41%              | Direct only                              |
| TATCAP   | 2.4%            | 2.39%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.2%** (Target: 50.0%, Gap: +44.8%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.8%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.8%     | ₹25,039 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,501  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,360  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 17.2%    | ₹112,300 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 15.4%    | ₹100,791 | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.3%     | ₹8,324   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,902   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.5%     | ₹42,555  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 5.0%     | ₹32,412  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.5%     | ₹22,801  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.6%     | ₹16,834  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.4%     | ₹15,811  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.4%     | ₹15,631  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.8%     | ₹11,611  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,647   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.7%     | ₹4,712   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,791   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,593   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹1,989   | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.2%     | ₹33,812  | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.1%     | ₹33,699  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.5%     | ₹29,259  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.1%     | ₹26,603  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.8%     | ₹11,554  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹11,186  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.8%     | ₹5,291   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.7%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.7%     | ₹4,328   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.6%     | ₹3,621   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,379   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.1%     | ₹26,747  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.7%     | ₹17,715  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.3%     | ₹2,264   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹1,989)  |
| SEQSCI     | Pharma         | 0.3%     |            2 | Exit all 10 sh (~₹2,264)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,593)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,791)  |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,379)  |
| SJVLIM     | Power          | 0.6%     |            3 | Exit all 67 sh (~₹3,621)  |
| NHPC       | Power          | 0.7%     |            3 | Exit all 55 sh (~₹4,328)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,360)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,501) |
| PETLNG     | Oil & Gas      | 0.7%     |            4 | Exit all 14 sh (~₹4,712)  |
| ENGIND     | Infrastructure | 0.7%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.8%     |            3 | Exit all 14 sh (~₹5,291)  |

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
| Total Unrealised LTCG (> 365 days)    | ₹48,534.65  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹48,534.65  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹7,068.04   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹139,810**, Tax savings potential: **₹19,589**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹863.85  | ₹1455.47   | ₹32,539             | LTCG      | ₹4,067                |
| RELIND   |       32 | ₹1326.20 | ₹2089.85   | ₹24,437             | LTCG/STCG | ₹3,059                |
| LIC      |       45 | ₹405.15  | ₹895.05    | ₹22,046             | LTCG      | ₹2,756                |
| ICIPSE   |      193 | ₹151.60  | ₹250.36    | ₹19,060             | STCG      | ₹3,812                |
| WIPRO    |      170 | ₹193.43  | ₹304.31    | ₹18,850             | LTCG/STCG | ₹2,420                |
| ICIGOL   |      250 | ₹106.99  | ₹138.24    | ₹7,813              | STCG      | ₹1,563                |
| JSWENE   |       28 | ₹492.65  | ₹668.00    | ₹4,910              | LTCG      | ₹614                  |
| JIOFIN   |       28 | ₹218.00  | ₹344.38    | ₹3,539              | LTCG      | ₹442                  |
| ASHLEY   |       41 | ₹149.16  | ₹215.55    | ₹2,722              | LTCG      | ₹340                  |
| SJVLIM   |       67 | ₹54.04   | ₹86.95     | ₹2,205              | LTCG      | ₹276                  |

*Showing top 10 of 17 loss-harvest candidates.*


