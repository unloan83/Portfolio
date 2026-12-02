# Orchestrated Multi-Agent Portfolio Audit - 2026-12-02

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-12-02
* **Portfolio XIRR**: **-4.64%** (Current Traded Positions Value: ₹504,073)
* **Benchmark XIRR**: **7.97%** (Simulated Benchmark Value: ₹684,117)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| KOTAKBKETF |         30 |           30 | ₹1,982          | 38.93%  | Full                 |
| FEDBAN     |         48 |           48 | ₹17,227         | 32.37%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹17,520         | 28.09%  | Full                 |
| NIPNIT     |         76 |           76 | ₹2,741          | 25.43%  | Full                 |
| ICINIF     |         86 |           86 | ₹25,324         | 19.73%  | Full                 |
| GAIL       |         61 |           61 | ₹11,507         | 17.75%  | Full                 |
| GUJPPL     |         20 |           20 | ₹3,484          | 17.50%  | Full                 |
| BHAELE     |         80 |           48 | ₹20,030         | 15.84%  | Partial (48/80 sh)   |
| ENGIND     |         21 |           21 | ₹4,866          | 15.29%  | Full                 |
| SEQSCI     |         10 |           10 | ₹2,244          | 14.41%  | Full                 |
| NHPC       |         55 |           55 | ₹4,265          | 10.24%  | Full                 |
| DRREDD     |          6 |            6 | ₹8,153          | 8.28%   | Full                 |
| HDF250     |         24 |           24 | ₹4,358          | 7.28%   | Full                 |
| TATGLO     |         30 |           30 | ₹33,591         | 7.12%   | Full                 |
| NTPC       |         12 |           12 | ₹3,925          | 5.99%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,613          | 5.15%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,614          | 2.76%   | Full                 |
| HINPET     |         14 |           14 | ₹5,212          | 0.49%   | Full                 |
| MIR150     |        194 |          194 | ₹4,509          | 0.46%   | Full                 |
| JSWENE     |         54 |           54 | ₹26,722         | -0.63%  | Full                 |
| RELIND     |         76 |           74 | ₹99,782         | -6.66%  | Partial (74/76 sh)   |
| ONGC       |         39 |           39 | ₹8,628          | -6.73%  | Full                 |
| GUJGA      |          7 |            7 | ₹2,808          | -7.43%  | Full                 |
| ASHLEY     |        106 |           53 | ₹7,984          | -8.72%  | Partial (53/106 sh)  |
| HDFBAN     |        130 |           75 | ₹63,926         | -9.40%  | Partial (75/130 sh)  |
| SJVLIM     |         67 |           67 | ₹3,643          | -14.49% | Full                 |
| JIOFIN     |         53 |           28 | ₹6,141          | -16.96% | Partial (28/53 sh)   |
| WIPRO      |        220 |          170 | ₹32,584         | -18.25% | Partial (170/220 sh) |
| ICIGOL     |        250 |          250 | ₹26,448         | -30.25% | Full                 |
| ICIPSE     |        193 |          193 | ₹28,960         | -49.60% | Full                 |
| LIC        |         80 |           45 | ₹18,281         | -49.72% | Partial (45/80 sh)   |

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
| HDFBAN     | Banking              | 16.9%    | +15.81%        | N/A             | TRIM        | Trim 69 sh (~₹58,812) → 8.0% weight | Position cap breach: Weight 16.9% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 15.7%    | +16.37%        | N/A             | TRIM        | Trim 38 sh (~₹51,239) → 7.8% weight | Position cap breach: Weight 15.7% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| WIPRO      | IT                   | 6.4%     | -18.92%        | N/A             | SELL        | Exit all 220 sh (~₹42,167)          | Thesis invalidated: Price ₹191.67 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| TATGLO     | Consumption          | 5.1%     | +39.85%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1119.70 moving sideways between 50 DMA (₹1032.89) and 200 DMA (₹1085.58); conviction (3/5) thesis INTACT above invalidation (₹736.57).                                                                                              | INTACT          |            3 |
| BHAELE     | Defense              | 5.1%     | +164.40%       | ₹330.97         | HOLD        | Hold                                | Consolidation hold: Price ₹417.30 moving sideways between 50 DMA (₹388.32) and 200 DMA (₹412.55); conviction (3/5) thesis INTACT above invalidation (₹145.20).                                                                                                 | INTACT          |            3 |
| LIC        | Insurance            | 5.0%     | -54.76%        | N/A             | SELL        | Exit all 80 sh (~₹32,500)           | Thesis invalidated: Price ₹406.25 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| ICIPSE     | Commodities          | 4.4%     | -40.28%        | N/A             | SELL        | Exit all 193 sh (~₹28,960)          | Thesis invalidated: Price ₹150.05 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| JSWENE     | Power                | 4.1%     | -2.72%         | N/A             | SELL        | Exit all 54 sh (~₹26,722)           | Trend exit: month-end close ₹478.20 < 10-month average ₹523.98. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICIGOL     | Commodities          | 4.0%     | -23.75%        | N/A             | SELL        | Exit all 250 sh (~₹26,448)          | Thesis invalidated: Price ₹105.79 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| ICINIF     | Broad Market         | 3.9%     | +8.63%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹294.47 moving sideways between 50 DMA (₹268.99) and 200 DMA (₹270.59); conviction (4/5) thesis INTACT above invalidation (₹238.55).                                                                                                 | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.4%     | +52.15%        | ₹1285.20        | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| IDECEL     | Telecom              | 2.7%     | +58.05%        | ₹11.05          | SELL        | Exit all 1500 sh (~₹17,520)         | Trend exit: month-end close ₹11.64 < 10-month average ₹12.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| FEDBAN     | Banking              | 2.6%     | +139.44%       | ₹264.63         | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +139.44%, position weight 2.6%; conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                              | INTACT          |            4 |
| ASHLEY     | Auto                 | 2.4%     | +52.20%        | ₹147.37         | SELL        | Exit all 106 sh (~₹15,969)          | Trend exit: month-end close ₹152.22 < 10-month average ₹161.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| TATCAP     | Financial Services   | 2.4%     | +5.44%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹343.75 moving sideways between 50 DMA (₹332.73) and 200 DMA (₹337.62); conviction (4/5) thesis INTACT above invalidation (₹286.88).                                                                                                 | INTACT          |            4 |
| JIOFIN     | Financial Services   | 1.8%     | -5.53%         | N/A             | SELL        | Exit all 53 sh (~₹11,624)           | Trend exit: month-end close ₹224.55 < 10-month average ₹234.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| GAIL       | Oil & Gas            | 1.8%     | +21.27%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +21.27%, position weight 1.8%; conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                               | INTACT          |            4 |
| NTPGRE     | Power                | 1.7%     | -24.35%        | N/A             | SELL        | Exit all 138 sh (~₹11,275)          | Thesis invalidated: Price ₹81.70 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.3%     | -9.16%         | N/A             | SELL        | Exit all 39 sh (~₹8,628)            | Trend exit: month-end close ₹223.40 < 10-month average ₹242.76. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.2%     | +14.42%        | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.8%     | +0.08%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹372.30 moving sideways between 50 DMA (₹360.70) and 200 DMA (₹366.85); conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                 | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.7%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting     | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.7%     | +4.42%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +4.42%, position weight 0.7%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | +0.22%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹23.24 moving sideways between 50 DMA (₹22.54) and 200 DMA (₹22.71); conviction (4/5) thesis INTACT above invalidation (₹20.41).                                                                                                     | INTACT          |            4 |
| HDF250     | Broad Market         | 0.7%     | +3.13%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| NHPC       | Power                | 0.7%     | +32.75%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹77.55 moving sideways between 50 DMA (₹75.26) and 200 DMA (₹76.84); conviction (3/5) thesis INTACT above invalidation (₹53.75).                                                                                                     | INTACT          |            3 |
| NTPC       | Power                | 0.6%     | +17.99%        | N/A             | SELL        | Exit all 12 sh (~₹3,925)            | Trend exit: month-end close ₹335.35 < 10-month average ₹348.66. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| SJVLIM     | Power                | 0.6%     | -37.92%        | N/A             | SELL        | Exit all 67 sh (~₹3,643)            | Thesis invalidated: Price ₹54.38 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| GUJPPL     | Infrastructure       | 0.5%     | +104.03%       | ₹133.52         | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +104.03%, position weight 0.5%; conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                               | INTACT          |            3 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting     | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| NIPNIT     | IT                   | 0.4%     | +11.46%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +11.46%, position weight 0.4%; conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                                | INTACT          |            4 |
| TATPOW     | Power                | 0.4%     | +15.19%        | N/A             | SELL        | Exit all 8 sh (~₹2,613)             | Trend exit: month-end close ₹323.05 < 10-month average ₹375.19. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.3%     | +81.77%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,244)            | Trend exit: month-end close ₹229.15 < 10-month average ₹233.73. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +10.88%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +10.88%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹292.60 vs 200-day average ₹272.82 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Oil & Gas**: 20.7%
* **Banking**: 19.9%
* **Commodities**: 8.5%
* **Power**: 8.0%
* **IT**: 6.9%
* **Broad Market**: 5.2%
* **Consumption**: 5.1%
* **Defense**: 5.1%
* **Insurance**: 5.0%
* **Financial Services**: 4.2%
* **Consumer Electronics**: 3.4%
* **Telecom**: 2.7%
* **Auto**: 2.4%
* **Pharma**: 1.6%
* **Infrastructure**: 1.3%
* **Financials (combined)**: 29.0%
### Risk Factor Groups Concentration

Portfolio exposure across macro risk buckets (Risk Cap: **25.0%**):

| Risk Group        | Exposure   | Cap   | Status    | Top Constituents                                                                        |
|:------------------|:-----------|:------|:----------|:----------------------------------------------------------------------------------------|
| Financials        | 29.0%      | 25.0% | ⚠️ BREACH | FEDBAN (2.6%), HDFBAN (16.9%), KOTAKBKETF (0.3%), JIOFIN (1.8%), TATCAP (2.4%), +1 more |
| Energy & Power    | 28.7%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.7%), SJVLIM (0.6%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.4%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.8%), HINPET (0.8%), PETLNG (0.7%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.5%       | 25.0% | OK        | ICIGOL (4.0%), ICIPSE (4.4%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 16.9%           | 17.48%             | +0.45% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 15.7%           | 16.00%             | +0.33% via ICINIF                        |
| WIPRO    | 6.4%            | 6.45%              | Direct only                              |
| TATGLO   | 5.1%            | 5.14%              | Direct only                              |
| BHAELE   | 5.1%            | 5.11%              | Direct only                              |
| LIC      | 5.0%            | 4.97%              | Direct only                              |
| ICIPSE   | 4.4%            | 4.43%              | Direct only                              |
| JSWENE   | 4.1%            | 4.09%              | Direct only                              |
| ICIGOL   | 4.0%            | 4.04%              | Direct only                              |
| ICINIF   | 3.9%            | 3.87%              | Direct only                              |
| LGELEC   | 3.4%            | 3.45%              | Direct only                              |
| IDECEL   | 2.7%            | 2.68%              | Direct only                              |
| FEDBAN   | 2.6%            | 2.64%              | +0.01% via KOTAKBKETF                    |
| ASHLEY   | 2.4%            | 2.44%              | Direct only                              |
| TATCAP   | 2.4%            | 2.42%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.2%** (Target: 50.0%, Gap: +44.8%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.8%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.9%     | ₹25,324 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,509  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,358  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 16.9%    | ₹110,805 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 15.7%    | ₹102,478 | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.2%     | ₹8,153   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,925   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.4%     | ₹42,167  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 5.0%     | ₹32,500  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.4%     | ₹22,548  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.6%     | ₹17,227  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.4%     | ₹15,969  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.4%     | ₹15,812  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.8%     | ₹11,507  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,628   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.7%     | ₹4,614   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,741   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,613   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹1,982   | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.1%     | ₹33,591  | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.1%     | ₹33,384  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.4%     | ₹28,960  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.1%     | ₹26,722  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.8%     | ₹11,624  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹11,275  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.8%     | ₹5,212   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.7%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.7%     | ₹4,265   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.6%     | ₹3,643   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,484   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.0%     | ₹26,448  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.7%     | ₹17,520  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.3%     | ₹2,244   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹1,982)  |
| SEQSCI     | Pharma         | 0.3%     |            2 | Exit all 10 sh (~₹2,244)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,613)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,741)  |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,484)  |
| SJVLIM     | Power          | 0.6%     |            3 | Exit all 67 sh (~₹3,643)  |
| NHPC       | Power          | 0.7%     |            3 | Exit all 55 sh (~₹4,265)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,358)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,509) |
| PETLNG     | Oil & Gas      | 0.7%     |            4 | Exit all 14 sh (~₹4,614)  |
| ENGIND     | Infrastructure | 0.7%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.8%     |            3 | Exit all 14 sh (~₹5,212)  |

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
| Total Unrealised LTCG (> 365 days)    | ₹48,685.68  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹48,685.68  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹7,493.21   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹140,534**, Tax savings potential: **₹19,736**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹852.35  | ₹1455.47   | ₹33,172             | LTCG      | ₹4,146                |
| RELIND   |       27 | ₹1348.40 | ₹2228.99   | ₹23,776             | LTCG      | ₹2,972                |
| LIC      |       45 | ₹406.25  | ₹895.05    | ₹21,996             | LTCG      | ₹2,750                |
| ICIPSE   |      193 | ₹150.05  | ₹250.36    | ₹19,359             | STCG      | ₹3,872                |
| WIPRO    |      170 | ₹191.67  | ₹304.31    | ₹19,149             | LTCG/STCG | ₹2,474                |
| ICIGOL   |      250 | ₹105.79  | ₹138.24    | ₹8,112              | STCG      | ₹1,622                |
| JSWENE   |       28 | ₹494.85  | ₹668.00    | ₹4,848              | LTCG      | ₹606                  |
| JIOFIN   |       28 | ₹219.33  | ₹344.38    | ₹3,501              | LTCG      | ₹438                  |
| ASHLEY   |       41 | ₹150.65  | ₹215.55    | ₹2,661              | LTCG      | ₹333                  |
| SJVLIM   |       67 | ₹54.38   | ₹86.95     | ₹2,182              | LTCG      | ₹273                  |

*Showing top 10 of 17 loss-harvest candidates.*


