# Orchestrated Multi-Agent Portfolio Audit - 2026-12-15

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-12-15
* **Portfolio XIRR**: **-4.64%** (Current Traded Positions Value: ₹503,205)
* **Benchmark XIRR**: **8.36%** (Simulated Benchmark Value: ₹692,612)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| KOTAKBKETF |         30 |           30 | ₹2,009          | 39.77%  | Full                 |
| NIPNIT     |         76 |           76 | ₹2,899          | 37.64%  | Full                 |
| FEDBAN     |         48 |           48 | ₹16,603         | 30.51%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹17,010         | 25.22%  | Full                 |
| GAIL       |         61 |           61 | ₹12,254         | 23.08%  | Full                 |
| ICINIF     |         86 |           86 | ₹25,319         | 18.15%  | Full                 |
| BHAELE     |         80 |           48 | ₹20,371         | 16.25%  | Partial (48/80 sh)   |
| GUJPPL     |         20 |           20 | ₹3,310          | 16.03%  | Full                 |
| SEQSCI     |         10 |           10 | ₹2,336          | 15.30%  | Full                 |
| ENGIND     |         21 |           21 | ₹4,866          | 14.98%  | Full                 |
| NHPC       |         55 |           55 | ₹4,222          | 9.75%   | Full                 |
| DRREDD     |          6 |            6 | ₹8,207          | 8.49%   | Full                 |
| TATGLO     |         30 |           30 | ₹34,317         | 7.53%   | Full                 |
| HDF250     |         24 |           24 | ₹4,365          | 7.07%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,871          | 5.65%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,628          | 5.28%   | Full                 |
| NTPC       |         12 |           12 | ₹3,828          | 5.05%   | Full                 |
| HINPET     |         14 |           14 | ₹5,459          | 2.93%   | Full                 |
| MIR150     |        194 |          194 | ₹4,524          | 1.15%   | Full                 |
| JSWENE     |         54 |           54 | ₹26,700         | -0.65%  | Full                 |
| ONGC       |         39 |           39 | ₹8,580          | -6.94%  | Full                 |
| GUJGA      |          7 |            7 | ₹2,808          | -7.30%  | Full                 |
| RELIND     |         76 |           74 | ₹94,994         | -8.33%  | Partial (74/76 sh)   |
| ASHLEY     |        106 |           53 | ₹7,999          | -8.55%  | Partial (53/106 sh)  |
| HDFBAN     |        130 |           75 | ₹65,625         | -8.71%  | Partial (75/130 sh)  |
| SJVLIM     |         67 |           67 | ₹3,481          | -15.61% | Full                 |
| WIPRO      |        220 |          170 | ₹33,354         | -17.01% | Partial (170/220 sh) |
| JIOFIN     |         53 |           28 | ₹5,950          | -17.80% | Partial (28/53 sh)   |
| ICIGOL     |        250 |          250 | ₹26,745         | -28.07% | Full                 |
| ICIPSE     |        193 |          193 | ₹29,029         | -47.84% | Full                 |
| LIC        |         80 |           45 | ₹18,540         | -48.06% | Partial (45/80 sh)   |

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
| HDFBAN     | Banking              | 17.4%    | +18.88%        | N/A             | TRIM        | Trim 71 sh (~₹62,125) → 7.9% weight | Position cap breach: Weight 17.4% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 14.9%    | +10.79%        | N/A             | TRIM        | Trim 36 sh (~₹46,213) → 7.8% weight | Position cap breach: Weight 14.9% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| WIPRO      | IT                   | 6.6%     | -17.01%        | N/A             | SELL        | Exit all 220 sh (~₹43,164)          | Thesis invalidated: Price ₹196.20 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| TATGLO     | Consumption          | 5.2%     | +42.88%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1143.90 moving sideways between 50 DMA (₹1057.35) and 200 DMA (₹1085.39); conviction (3/5) thesis INTACT above invalidation (₹736.57).                                                                                              | INTACT          |            3 |
| BHAELE     | Defense              | 5.2%     | +168.90%       | ₹330.97         | HOLD        | Hold                                | Consolidation hold: Price ₹424.40 moving sideways between 50 DMA (₹392.46) and 200 DMA (₹411.79); conviction (3/5) thesis INTACT above invalidation (₹145.20).                                                                                                 | INTACT          |            3 |
| LIC        | Insurance            | 5.0%     | -54.12%        | N/A             | SELL        | Exit all 80 sh (~₹32,960)           | Thesis invalidated: Price ₹412.00 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| ICIPSE     | Commodities          | 4.4%     | -40.14%        | N/A             | SELL        | Exit all 193 sh (~₹29,029)          | Thesis invalidated: Price ₹150.41 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ICIGOL     | Commodities          | 4.1%     | -22.89%        | N/A             | SELL        | Exit all 250 sh (~₹26,745)          | Thesis invalidated: Price ₹106.98 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| JSWENE     | Power                | 4.1%     | -2.80%         | N/A             | SELL        | Exit all 54 sh (~₹26,700)           | Trend exit: month-end close ₹478.20 < 10-month average ₹523.98. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICINIF     | Broad Market         | 3.9%     | +8.61%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.5%     | +54.15%        | ₹1285.20        | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| IDECEL     | Telecom              | 2.6%     | +53.45%        | ₹11.05          | SELL        | Exit all 1500 sh (~₹17,010)         | Trend exit: month-end close ₹11.64 < 10-month average ₹12.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| FEDBAN     | Banking              | 2.5%     | +130.77%       | ₹264.63         | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +130.77%, position weight 2.5%; conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                              | INTACT          |            4 |
| ASHLEY     | Auto                 | 2.4%     | +52.49%        | ₹147.37         | SELL        | Exit all 106 sh (~₹15,999)          | Trend exit: month-end close ₹152.22 < 10-month average ₹161.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| TATCAP     | Financial Services   | 2.4%     | +3.59%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹337.70 moving sideways between 50 DMA (₹332.37) and 200 DMA (₹336.94); conviction (4/5) thesis INTACT above invalidation (₹286.88).                                                                                                 | INTACT          |            4 |
| GAIL       | Oil & Gas            | 1.9%     | +29.14%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +29.14%, position weight 1.9%; conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                               | INTACT          |            4 |
| JIOFIN     | Financial Services   | 1.7%     | -8.48%         | N/A             | SELL        | Exit all 53 sh (~₹11,262)           | Thesis invalidated: Price ₹212.49 <= invalidation price ₹213.61.                                                                                                                                                                                               | INVALIDATED     |            3 |
| NTPGRE     | Power                | 1.7%     | -25.09%        | N/A             | SELL        | Exit all 138 sh (~₹11,164)          | Thesis invalidated: Price ₹80.90 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.3%     | -9.66%         | N/A             | SELL        | Exit all 39 sh (~₹8,580)            | Trend exit: month-end close ₹223.40 < 10-month average ₹242.76. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.3%     | +15.17%        | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.8%     | +4.82%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +4.82%, position weight 0.8%; conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                                | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.7%     | +10.25%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +10.25%, position weight 0.7%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                               | INTACT          |            4 |
| ENGIND     | Infrastructure       | 0.7%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting     | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| MIR150     | Broad Market         | 0.7%     | +0.56%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹23.32 moving sideways between 50 DMA (₹22.59) and 200 DMA (₹22.74); conviction (4/5) thesis INTACT above invalidation (₹20.41).                                                                                                     | INTACT          |            4 |
| HDF250     | Broad Market         | 0.7%     | +3.29%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| NHPC       | Power                | 0.6%     | +31.41%        | N/A             | HOLD        | Hold                                | Pullback hold: Price ₹76.77 < 200 DMA (₹76.91) with return +31.41%; thesis remains INTACT above invalidation (₹53.75).                                                                                                                                         | INTACT          |            3 |
| NTPC       | Power                | 0.6%     | +15.07%        | N/A             | SELL        | Exit all 12 sh (~₹3,828)            | Trend exit: month-end close ₹335.35 < 10-month average ₹348.66. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| SJVLIM     | Power                | 0.5%     | -40.68%        | N/A             | SELL        | Exit all 67 sh (~₹3,481)            | Thesis invalidated: Price ₹51.96 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| GUJPPL     | Infrastructure       | 0.5%     | +93.83%        | ₹133.52         | HOLD        | Hold                                | Consolidation hold: Price ₹165.49 moving sideways between 50 DMA (₹166.98) and 200 DMA (₹154.32); conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                  | INTACT          |            3 |
| NIPNIT     | IT                   | 0.4%     | +17.89%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +17.89%, position weight 0.4%; conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                                | INTACT          |            4 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting     | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| TATPOW     | Power                | 0.4%     | +15.86%        | N/A             | SELL        | Exit all 8 sh (~₹2,628)             | Trend exit: month-end close ₹323.05 < 10-month average ₹375.19. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.4%     | +89.25%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,336)            | Trend exit: month-end close ₹229.15 < 10-month average ₹233.73. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +12.42%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +12.42%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹295.96 vs 200-day average ₹272.96 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Banking**: 20.2%
* **Oil & Gas**: 20.1%
* **Commodities**: 8.5%
* **Power**: 7.9%
* **IT**: 7.0%
* **Consumption**: 5.2%
* **Broad Market**: 5.2%
* **Defense**: 5.2%
* **Insurance**: 5.0%
* **Financial Services**: 4.1%
* **Consumer Electronics**: 3.5%
* **Telecom**: 2.6%
* **Auto**: 2.4%
* **Pharma**: 1.6%
* **Infrastructure**: 1.2%
* **Financials (combined)**: 29.4%
### Risk Factor Groups Concentration

Portfolio exposure across macro risk buckets (Risk Cap: **25.0%**):

| Risk Group        | Exposure   | Cap   | Status    | Top Constituents                                                                        |
|:------------------|:-----------|:------|:----------|:----------------------------------------------------------------------------------------|
| Financials        | 29.4%      | 25.0% | ⚠️ BREACH | FEDBAN (2.5%), HDFBAN (17.4%), KOTAKBKETF (0.3%), JIOFIN (1.7%), TATCAP (2.4%), +1 more |
| Energy & Power    | 28.0%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.6%), SJVLIM (0.5%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.6%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.9%), HINPET (0.8%), PETLNG (0.7%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.5%       | 25.0% | OK        | ICIGOL (4.1%), ICIPSE (4.4%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.4%           | 17.91%             | +0.44% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 14.9%           | 15.23%             | +0.33% via ICINIF                        |
| WIPRO    | 6.6%            | 6.59%              | Direct only                              |
| TATGLO   | 5.2%            | 5.24%              | Direct only                              |
| BHAELE   | 5.2%            | 5.19%              | Direct only                              |
| LIC      | 5.0%            | 5.04%              | Direct only                              |
| ICIPSE   | 4.4%            | 4.43%              | Direct only                              |
| ICIGOL   | 4.1%            | 4.09%              | Direct only                              |
| JSWENE   | 4.1%            | 4.08%              | Direct only                              |
| ICINIF   | 3.9%            | 3.87%              | Direct only                              |
| LGELEC   | 3.5%            | 3.49%              | Direct only                              |
| IDECEL   | 2.6%            | 2.60%              | Direct only                              |
| FEDBAN   | 2.5%            | 2.54%              | +0.01% via KOTAKBKETF                    |
| ASHLEY   | 2.4%            | 2.44%              | Direct only                              |
| TATCAP   | 2.4%            | 2.37%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.2%** (Target: 50.0%, Gap: +44.8%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.8%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.9%     | ₹25,319 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,524  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,365  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 17.4%    | ₹113,750 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 14.9%    | ₹97,561  | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.3%     | ₹8,207   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,828   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.6%     | ₹43,164  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 5.0%     | ₹32,960  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.5%     | ₹22,845  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.5%     | ₹16,603  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.4%     | ₹15,999  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.4%     | ₹15,534  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.9%     | ₹12,254  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,580   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.7%     | ₹4,871   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,899   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,628   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹2,009   | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.2%     | ₹34,317  | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.2%     | ₹33,952  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.4%     | ₹29,029  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.1%     | ₹26,700  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.7%     | ₹11,262  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹11,164  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.8%     | ₹5,459   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.7%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.6%     | ₹4,222   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.5%     | ₹3,481   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,310   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.1%     | ₹26,745  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.6%     | ₹17,010  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.4%     | ₹2,336   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹2,009)  |
| SEQSCI     | Pharma         | 0.4%     |            2 | Exit all 10 sh (~₹2,336)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,628)   |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,899)  |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,310)  |
| SJVLIM     | Power          | 0.5%     |            3 | Exit all 67 sh (~₹3,481)  |
| NHPC       | Power          | 0.6%     |            3 | Exit all 55 sh (~₹4,222)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,365)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,524) |
| ENGIND     | Infrastructure | 0.7%     |            3 | Exit all 21 sh (~₹4,866)  |
| PETLNG     | Oil & Gas      | 0.7%     |            4 | Exit all 14 sh (~₹4,871)  |
| HINPET     | Oil & Gas      | 0.8%     |            3 | Exit all 14 sh (~₹5,459)  |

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
| Total Unrealised LTCG (> 365 days)    | ₹47,613.49  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹47,613.49  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹7,837.62   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹140,674**, Tax savings potential: **₹19,733**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹875.00  | ₹1455.47   | ₹31,926             | LTCG      | ₹3,991                |
| RELIND   |       57 | ₹1283.70 | ₹1746.39   | ₹26,373             | LTCG/STCG | ₹3,359                |
| LIC      |       45 | ₹412.00  | ₹895.05    | ₹21,737             | LTCG      | ₹2,717                |
| ICIPSE   |      193 | ₹150.41  | ₹250.36    | ₹19,289             | STCG      | ₹3,858                |
| WIPRO    |      170 | ₹196.20  | ₹304.31    | ₹18,379             | LTCG/STCG | ₹2,336                |
| ICIGOL   |      250 | ₹106.98  | ₹138.24    | ₹7,815              | STCG      | ₹1,563                |
| JSWENE   |       28 | ₹494.45  | ₹668.00    | ₹4,859              | LTCG      | ₹607                  |
| JIOFIN   |       28 | ₹212.49  | ₹344.38    | ₹3,693              | LTCG      | ₹462                  |
| ASHLEY   |       41 | ₹150.93  | ₹215.55    | ₹2,650              | LTCG      | ₹331                  |
| SJVLIM   |       67 | ₹51.96   | ₹86.95     | ₹2,344              | LTCG      | ₹293                  |

*Showing top 10 of 17 loss-harvest candidates.*


