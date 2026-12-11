# Orchestrated Multi-Agent Portfolio Audit - 2026-12-12

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-12-11
* **Portfolio XIRR**: **-4.72%** (Current Traded Positions Value: ₹502,475)
* **Benchmark XIRR**: **8.06%** (Simulated Benchmark Value: ₹686,948)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| NIPNIT     |         76 |           76 | ₹2,928          | 41.26%  | Full                 |
| KOTAKBKETF |         30 |           30 | ₹1,996          | 38.64%  | Full                 |
| FEDBAN     |         48 |           48 | ₹16,896         | 31.32%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹17,715         | 28.46%  | Full                 |
| GAIL       |         61 |           61 | ₹12,284         | 23.53%  | Full                 |
| ICINIF     |         86 |           86 | ₹25,158         | 17.04%  | Full                 |
| GUJPPL     |         20 |           20 | ₹3,405          | 16.80%  | Full                 |
| BHAELE     |         80 |           48 | ₹20,126         | 15.88%  | Partial (48/80 sh)   |
| SEQSCI     |         10 |           10 | ₹2,312          | 15.08%  | Full                 |
| ENGIND     |         21 |           21 | ₹4,866          | 15.08%  | Full                 |
| DRREDD     |          6 |            6 | ₹8,502          | 10.68%  | Full                 |
| NHPC       |         55 |           55 | ₹4,290          | 10.36%  | Full                 |
| HDF250     |         24 |           24 | ₹4,378          | 7.93%   | Full                 |
| TATGLO     |         30 |           30 | ₹33,960         | 7.32%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,837          | 5.29%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,606          | 5.01%   | Full                 |
| NTPC       |         12 |           12 | ₹3,763          | 4.47%   | Full                 |
| HINPET     |         14 |           14 | ₹5,387          | 2.23%   | Full                 |
| MIR150     |        194 |          194 | ₹4,534          | 1.65%   | Full                 |
| JSWENE     |         54 |           54 | ₹25,828         | -1.77%  | Full                 |
| ONGC       |         39 |           39 | ₹8,635          | -6.55%  | Full                 |
| GUJGA      |          7 |            7 | ₹2,808          | -7.34%  | Full                 |
| RELIND     |         76 |           74 | ₹94,631         | -8.50%  | Partial (74/76 sh)   |
| ASHLEY     |        106 |           53 | ₹7,889          | -9.02%  | Partial (53/106 sh)  |
| HDFBAN     |        130 |           75 | ₹64,050         | -9.30%  | Partial (75/130 sh)  |
| SJVLIM     |         67 |           67 | ₹3,609          | -14.65% | Full                 |
| WIPRO      |        220 |          170 | ₹34,005         | -16.30% | Partial (170/220 sh) |
| JIOFIN     |         53 |           28 | ₹5,954          | -17.85% | Partial (28/53 sh)   |
| ICIGOL     |        250 |          250 | ₹27,065         | -27.29% | Full                 |
| ICIPSE     |        193 |          193 | ₹29,818         | -46.49% | Full                 |
| LIC        |         80 |           45 | ₹18,238         | -49.09% | Partial (45/80 sh)   |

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
| HDFBAN     | Banking              | 17.0%    | +16.03%        | N/A             | TRIM        | Trim 69 sh (~₹58,926) → 8.0% weight | Position cap breach: Weight 17.0% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 14.9%    | +10.37%        | N/A             | TRIM        | Trim 36 sh (~₹46,037) → 7.8% weight | Position cap breach: Weight 14.9% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| WIPRO      | IT                   | 6.7%     | -15.39%        | N/A             | SELL        | Exit all 220 sh (~₹44,007)          | Thesis invalidated: Price ₹200.03 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| TATGLO     | Consumption          | 5.2%     | +41.39%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1132.00 moving sideways between 50 DMA (₹1050.11) and 200 DMA (₹1085.43); conviction (3/5) thesis INTACT above invalidation (₹736.57).                                                                                              | INTACT          |            3 |
| BHAELE     | Defense              | 5.1%     | +165.67%       | ₹330.97         | HOLD        | Hold                                | Consolidation hold: Price ₹419.30 moving sideways between 50 DMA (₹391.01) and 200 DMA (₹412.01); conviction (3/5) thesis INTACT above invalidation (₹145.20).                                                                                                 | INTACT          |            3 |
| LIC        | Insurance            | 5.0%     | -54.87%        | N/A             | SELL        | Exit all 80 sh (~₹32,424)           | Thesis invalidated: Price ₹405.30 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| ICIPSE     | Commodities          | 4.6%     | -38.51%        | N/A             | SELL        | Exit all 193 sh (~₹29,818)          | Thesis invalidated: Price ₹154.50 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ICIGOL     | Commodities          | 4.1%     | -21.97%        | N/A             | SELL        | Exit all 250 sh (~₹27,065)          | Thesis invalidated: Price ₹108.26 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| JSWENE     | Power                | 4.0%     | -5.98%         | N/A             | SELL        | Exit all 54 sh (~₹25,828)           | Trend exit: month-end close ₹478.20 < 10-month average ₹523.98. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICINIF     | Broad Market         | 3.9%     | +7.92%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.5%     | +52.25%        | ₹1285.20        | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| IDECEL     | Telecom              | 2.7%     | +59.81%        | ₹11.05          | SELL        | Exit all 1500 sh (~₹17,715)         | Trend exit: month-end close ₹11.64 < 10-month average ₹12.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| FEDBAN     | Banking              | 2.6%     | +134.84%       | ₹264.63         | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +134.84%, position weight 2.6%; conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                              | INTACT          |            4 |
| ASHLEY     | Auto                 | 2.4%     | +50.38%        | ₹147.37         | SELL        | Exit all 106 sh (~₹15,778)          | Trend exit: month-end close ₹152.22 < 10-month average ₹161.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| TATCAP     | Financial Services   | 2.4%     | +4.05%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹339.20 moving sideways between 50 DMA (₹332.05) and 200 DMA (₹337.11); conviction (4/5) thesis INTACT above invalidation (₹286.88).                                                                                                 | INTACT          |            4 |
| GAIL       | Oil & Gas            | 1.9%     | +29.46%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +29.46%, position weight 1.9%; conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                               | INTACT          |            4 |
| JIOFIN     | Financial Services   | 1.7%     | -8.41%         | N/A             | SELL        | Exit all 53 sh (~₹11,270)           | Trend exit: month-end close ₹224.55 < 10-month average ₹234.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INVALIDATED     |            3 |
| NTPGRE     | Power                | 1.7%     | -24.70%        | N/A             | SELL        | Exit all 138 sh (~₹11,222)          | Thesis invalidated: Price ₹81.32 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.3%     | -9.09%         | N/A             | SELL        | Exit all 39 sh (~₹8,635)            | Trend exit: month-end close ₹223.40 < 10-month average ₹242.76. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.3%     | +19.32%        | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.8%     | +3.44%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹384.80 moving sideways between 50 DMA (₹363.87) and 200 DMA (₹365.30); conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                 | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.7%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting     | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.7%     | +9.47%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +9.47%, position weight 0.7%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | +0.78%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹23.37 moving sideways between 50 DMA (₹22.57) and 200 DMA (₹22.73); conviction (4/5) thesis INTACT above invalidation (₹20.41).                                                                                                     | INTACT          |            4 |
| HDF250     | Broad Market         | 0.7%     | +3.60%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| NHPC       | Power                | 0.7%     | +33.52%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹78.00 moving sideways between 50 DMA (₹75.56) and 200 DMA (₹76.90); conviction (3/5) thesis INTACT above invalidation (₹53.75).                                                                                                     | INTACT          |            3 |
| NTPC       | Power                | 0.6%     | +13.10%        | N/A             | SELL        | Exit all 12 sh (~₹3,763)            | Trend exit: month-end close ₹335.35 < 10-month average ₹348.66. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| SJVLIM     | Power                | 0.6%     | -38.50%        | N/A             | SELL        | Exit all 67 sh (~₹3,609)            | Thesis invalidated: Price ₹53.87 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| GUJPPL     | Infrastructure       | 0.5%     | +99.41%        | ₹133.52         | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +99.41%, position weight 0.5%; conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                                | INTACT          |            3 |
| NIPNIT     | IT                   | 0.4%     | +19.04%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +19.04%, position weight 0.4%; conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                                | INTACT          |            4 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting     | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| TATPOW     | Power                | 0.4%     | +14.89%        | N/A             | SELL        | Exit all 8 sh (~₹2,606)             | Trend exit: month-end close ₹323.05 < 10-month average ₹375.19. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.4%     | +87.29%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,312)            | Trend exit: month-end close ₹229.15 < 10-month average ₹233.73. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +11.70%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +11.70%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹294.05 vs 200-day average ₹272.93 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Oil & Gas**: 20.1%
* **Banking**: 19.9%
* **Commodities**: 8.7%
* **Power**: 7.9%
* **IT**: 7.2%
* **Broad Market**: 5.2%
* **Consumption**: 5.2%
* **Defense**: 5.1%
* **Insurance**: 5.0%
* **Financial Services**: 4.1%
* **Consumer Electronics**: 3.5%
* **Telecom**: 2.7%
* **Auto**: 2.4%
* **Pharma**: 1.7%
* **Infrastructure**: 1.3%
* **Financials (combined)**: 29.0%
### Risk Factor Groups Concentration

Portfolio exposure across macro risk buckets (Risk Cap: **25.0%**):

| Risk Group        | Exposure   | Cap   | Status    | Top Constituents                                                                        |
|:------------------|:-----------|:------|:----------|:----------------------------------------------------------------------------------------|
| Financials        | 29.0%      | 25.0% | ⚠️ BREACH | FEDBAN (2.6%), HDFBAN (17.0%), KOTAKBKETF (0.3%), JIOFIN (1.7%), TATCAP (2.4%), +1 more |
| Energy & Power    | 28.0%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.7%), SJVLIM (0.6%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.6%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.9%), HINPET (0.8%), PETLNG (0.7%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.7%       | 25.0% | OK        | ICIGOL (4.1%), ICIPSE (4.6%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.0%           | 17.55%             | +0.44% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 14.9%           | 15.23%             | +0.33% via ICINIF                        |
| WIPRO    | 6.7%            | 6.75%              | Direct only                              |
| TATGLO   | 5.2%            | 5.21%              | Direct only                              |
| BHAELE   | 5.1%            | 5.14%              | Direct only                              |
| LIC      | 5.0%            | 4.97%              | Direct only                              |
| ICIPSE   | 4.6%            | 4.57%              | Direct only                              |
| ICIGOL   | 4.1%            | 4.15%              | Direct only                              |
| JSWENE   | 4.0%            | 3.96%              | Direct only                              |
| ICINIF   | 3.9%            | 3.86%              | Direct only                              |
| LGELEC   | 3.5%            | 3.46%              | Direct only                              |
| IDECEL   | 2.7%            | 2.72%              | Direct only                              |
| FEDBAN   | 2.6%            | 2.60%              | +0.01% via KOTAKBKETF                    |
| ASHLEY   | 2.4%            | 2.42%              | Direct only                              |
| TATCAP   | 2.4%            | 2.39%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.2%** (Target: 50.0%, Gap: +44.8%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.8%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.9%     | ₹25,158 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,534  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,378  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 17.0%    | ₹111,020 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 14.9%    | ₹97,189  | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.3%     | ₹8,502   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,763   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.7%     | ₹44,007  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 5.0%     | ₹32,424  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.5%     | ₹22,563  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.6%     | ₹16,896  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.4%     | ₹15,778  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.4%     | ₹15,603  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.9%     | ₹12,284  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,635   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.7%     | ₹4,837   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,928   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,606   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹1,996   | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.2%     | ₹33,960  | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.1%     | ₹33,544  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.6%     | ₹29,818  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.0%     | ₹25,828  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.7%     | ₹11,270  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹11,222  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.8%     | ₹5,387   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.7%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.7%     | ₹4,290   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.6%     | ₹3,609   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,405   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.1%     | ₹27,065  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.7%     | ₹17,715  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.4%     | ₹2,312   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹1,996)  |
| SEQSCI     | Pharma         | 0.4%     |            2 | Exit all 10 sh (~₹2,312)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,606)   |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,928)  |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,405)  |
| SJVLIM     | Power          | 0.6%     |            3 | Exit all 67 sh (~₹3,609)  |
| NHPC       | Power          | 0.7%     |            3 | Exit all 55 sh (~₹4,290)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,378)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,534) |
| PETLNG     | Oil & Gas      | 0.7%     |            4 | Exit all 14 sh (~₹4,837)  |
| ENGIND     | Infrastructure | 0.7%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.8%     |            3 | Exit all 14 sh (~₹5,387)  |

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
| Total Unrealised LTCG (> 365 days)    | ₹47,754.58  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹47,754.58  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹7,332.69   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹141,040**, Tax savings potential: **₹19,677**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹854.00  | ₹1455.47   | ₹33,081             | LTCG      | ₹4,135                |
| RELIND   |       57 | ₹1278.80 | ₹1746.39   | ₹26,652             | LTCG/STCG | ₹3,403                |
| LIC      |       45 | ₹405.30  | ₹895.05    | ₹22,039             | LTCG      | ₹2,755                |
| ICIPSE   |      193 | ₹154.50  | ₹250.36    | ₹18,500             | STCG      | ₹3,700                |
| WIPRO    |       70 | ₹200.03  | ₹453.66    | ₹17,754             | LTCG/STCG | ₹2,226                |
| ICIGOL   |      250 | ₹108.26  | ₹138.24    | ₹7,495              | STCG      | ₹1,499                |
| JSWENE   |       28 | ₹478.30  | ₹668.00    | ₹5,312              | LTCG      | ₹664                  |
| JIOFIN   |       28 | ₹212.65  | ₹344.38    | ₹3,689              | LTCG      | ₹461                  |
| ASHLEY   |       41 | ₹148.85  | ₹215.55    | ₹2,735              | LTCG      | ₹342                  |
| SJVLIM   |       67 | ₹53.87   | ₹86.95     | ₹2,216              | LTCG      | ₹277                  |

*Showing top 10 of 17 loss-harvest candidates.*


