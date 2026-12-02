# Orchestrated Multi-Agent Portfolio Audit - 2026-12-02

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-12-02
* **Portfolio XIRR**: **-4.10%** (Current Traded Positions Value: ₹510,545)
* **Benchmark XIRR**: **8.27%** (Simulated Benchmark Value: ₹689,118)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| KOTAKBKETF |         30 |           30 | ₹1,997          | 42.50%  | Full                 |
| NIPNIT     |         76 |           76 | ₹2,821          | 33.15%  | Full                 |
| FEDBAN     |         48 |           48 | ₹17,424         | 32.83%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹17,745         | 29.08%  | Full                 |
| ICINIF     |         86 |           86 | ₹25,324         | 19.73%  | Full                 |
| GAIL       |         61 |           61 | ₹11,646         | 18.89%  | Full                 |
| GUJPPL     |         20 |           20 | ₹3,450          | 17.24%  | Full                 |
| BHAELE     |         80 |           48 | ₹20,138         | 16.03%  | Partial (48/80 sh)   |
| ENGIND     |         21 |           21 | ₹4,866          | 15.29%  | Full                 |
| SEQSCI     |         10 |           10 | ₹2,272          | 14.72%  | Full                 |
| NHPC       |         55 |           55 | ₹4,403          | 11.41%  | Full                 |
| DRREDD     |          6 |            6 | ₹8,270          | 9.14%   | Full                 |
| TATGLO     |         30 |           30 | ₹34,002         | 7.39%   | Full                 |
| HDF250     |         24 |           24 | ₹4,346          | 6.60%   | Full                 |
| NTPC       |         12 |           12 | ₹3,928          | 6.02%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,641          | 5.52%   | Full                 |
| MIR150     |        194 |          194 | ₹4,565          | 3.33%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,654          | 3.23%   | Full                 |
| HINPET     |         14 |           14 | ₹5,375          | 2.13%   | Full                 |
| JSWENE     |         54 |           54 | ₹27,284         | 0.08%   | Full                 |
| ONGC       |         39 |           39 | ₹8,704          | -6.09%  | Full                 |
| RELIND     |         76 |           74 | ₹101,313        | -6.11%  | Partial (74/76 sh)   |
| GUJGA      |          7 |            7 | ₹2,808          | -7.43%  | Full                 |
| HDFBAN     |        130 |           75 | ₹65,104         | -8.97%  | Partial (75/130 sh)  |
| ASHLEY     |        106 |           53 | ₹7,849          | -9.26%  | Partial (53/106 sh)  |
| SJVLIM     |         67 |           67 | ₹3,705          | -14.01% | Full                 |
| JIOFIN     |         53 |           28 | ₹6,254          | -16.33% | Partial (28/53 sh)   |
| WIPRO      |        220 |          170 | ₹33,266         | -17.39% | Partial (170/220 sh) |
| ICIGOL     |        250 |          250 | ₹26,603         | -29.70% | Full                 |
| ICIPSE     |        193 |          193 | ₹29,294         | -48.82% | Full                 |
| LIC        |         80 |           45 | ₹18,495         | -49.21% | Partial (45/80 sh)   |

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
| Symbol     | Sector               | Weight   | Total Return   | Trailing Stop   | Decision    | Action                                                          | Reasoning                                                                                                                                                                                                                                                      | Thesis Status   |   Conviction |
|:-----------|:---------------------|:---------|:---------------|:----------------|:------------|:----------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------|-------------:|
| HDFBAN     | Banking              | 17.0%    | +17.94%        | N/A             | TRIM        | Trim 69 sh (~₹59,895) → 8.0% weight                             | Position cap breach: Weight 17.0% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 15.7%    | +18.16%        | N/A             | TRIM        | Trim 38 sh (~₹52,026) → 7.9% weight                             | Position cap breach: Weight 15.7% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| WIPRO      | IT                   | 6.5%     | -17.23%        | N/A             | SELL        | Exit all 220 sh (~₹43,050)                                      | Thesis invalidated: Price ₹195.68 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| TATGLO     | Consumption          | 5.1%     | +41.57%        | N/A             | HOLD        | Hold                                                            | Consolidation hold: Price ₹1133.40 moving sideways between 50 DMA (₹1033.16) and 200 DMA (₹1085.65); conviction (3/5) thesis INTACT above invalidation (₹736.57).                                                                                              | INTACT          |            3 |
| BHAELE     | Defense              | 5.1%     | +165.82%       | ₹330.97         | HOLD        | Hold                                                            | Consolidation hold: Price ₹419.55 moving sideways between 50 DMA (₹388.36) and 200 DMA (₹412.57); conviction (3/5) thesis INTACT above invalidation (₹145.20).                                                                                                 | INTACT          |            3 |
| LIC        | Insurance            | 5.0%     | -54.23%        | N/A             | SELL        | Exit all 80 sh (~₹32,880)                                       | Thesis invalidated: Price ₹411.00 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| ICIPSE     | Commodities          | 4.4%     | -39.59%        | N/A             | SELL        | Exit all 193 sh (~₹29,294)                                      | Thesis invalidated: Price ₹151.78 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| JSWENE     | Power                | 4.1%     | -0.68%         | N/A             | SELL        | Exit all 54 sh (~₹27,284)                                       | Trend exit: month-end close ₹478.20 < 10-month average ₹523.98. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICIGOL     | Commodities          | 4.0%     | -23.30%        | N/A             | SELL        | Exit all 250 sh (~₹26,603)                                      | Thesis invalidated: Price ₹106.41 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| ICINIF     | Broad Market         | 3.8%     | +8.63%         | N/A             | HOLD        | Hold                                                            | Consolidation hold: Price ₹294.47 moving sideways between 50 DMA (₹268.99) and 200 DMA (₹270.59); conviction (4/5) thesis INTACT above invalidation (₹238.55).                                                                                                 | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.5%     | +54.86%        | ₹1285.20        | ACCUMULATE  | ACCUMULATE (next monthly review)                                | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| IDECEL     | Telecom              | 2.7%     | +60.08%        | ₹11.05          | SELL        | Exit all 1500 sh (~₹17,745)                                     | Trend exit: month-end close ₹11.64 < 10-month average ₹12.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| FEDBAN     | Banking              | 2.6%     | +142.18%       | ₹264.63         | HOLD        | Hold                                                            | Position hold: Technical trend BULLISH, total return +142.18%, position weight 2.6%; conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                              | INTACT          |            4 |
| TATCAP     | Financial Services   | 2.4%     | +4.88%         | N/A             | HOLD        | Hold                                                            | Consolidation hold: Price ₹341.90 moving sideways between 50 DMA (₹332.69) and 200 DMA (₹337.61); conviction (4/5) thesis INTACT above invalidation (₹286.88).                                                                                                 | INTACT          |            4 |
| ASHLEY     | Auto                 | 2.4%     | +49.63%        | N/A             | SELL        | Exit all 106 sh (~₹15,699)                                      | Trend exit: month-end close ₹152.22 < 10-month average ₹161.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| JIOFIN     | Financial Services   | 1.8%     | -3.80%         | N/A             | SELL        | Exit all 53 sh (~₹11,838)                                       | Trend exit: month-end close ₹224.55 < 10-month average ₹234.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| GAIL       | Oil & Gas            | 1.8%     | +22.74%        | N/A             | HOLD        | Hold                                                            | Position hold: Technical trend BULLISH, total return +22.74%, position weight 1.8%; conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                               | INTACT          |            4 |
| NTPGRE     | Power                | 1.7%     | -24.05%        | N/A             | SELL        | Exit all 138 sh (~₹11,320)                                      | Thesis invalidated: Price ₹82.03 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.3%     | -8.36%         | N/A             | SELL        | Exit all 39 sh (~₹8,704)                                        | Trend exit: month-end close ₹223.40 < 10-month average ₹242.76. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.2%     | +16.06%        | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)                                | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.8%     | +3.20%         | N/A             | HOLD        | Hold                                                            | Consolidation hold: Price ₹383.90 moving sideways between 50 DMA (₹360.93) and 200 DMA (₹366.90); conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                 | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.7%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting                                 | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.7%     | +5.32%         | N/A             | HOLD        | Hold                                                            | Position hold: Technical trend BULLISH, total return +5.32%, position weight 0.7%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | +1.47%         | N/A             | HOLD        | Hold                                                            | Consolidation hold: Price ₹23.53 moving sideways between 50 DMA (₹22.54) and 200 DMA (₹22.70); conviction (4/5) thesis INTACT above invalidation (₹20.41).                                                                                                     | INTACT          |            4 |
| NHPC       | Power                | 0.7%     | +37.02%        | N/A             | HOLD        | Hold                                                            | Consolidation hold: Price ₹80.05 moving sideways between 50 DMA (₹75.31) and 200 DMA (₹76.85); conviction (3/5) thesis INTACT above invalidation (₹53.75).                                                                                                     | INTACT          |            3 |
| HDF250     | Broad Market         | 0.7%     | +2.85%         | N/A             | ACCUMULATE  | Accumulate: buy 268 sh (~₹48,535), stop ₹173.66, target ₹195.98 | Structural accumulation: Price ₹181.10 > 50 DMA (₹177.65) > 200 DMA (₹172.58); weight 0.7% < 8.0% max cap with conviction (4/5).                                                                                                                               | INTACT          |            4 |
| NTPC       | Power                | 0.6%     | +18.08%        | N/A             | SELL        | Exit all 12 sh (~₹3,928)                                        | Trend exit: month-end close ₹335.35 < 10-month average ₹348.66. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| SJVLIM     | Power                | 0.6%     | -36.86%        | N/A             | SELL        | Exit all 67 sh (~₹3,705)                                        | Thesis invalidated: Price ₹55.30 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| GUJPPL     | Infrastructure       | 0.5%     | +102.01%       | ₹133.52         | HOLD        | Hold                                                            | Position hold: Technical trend BULLISH, total return +102.01%, position weight 0.5%; conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                               | INTACT          |            3 |
| NIPNIT     | IT                   | 0.4%     | +14.71%        | N/A             | HOLD        | Hold                                                            | Position hold: Technical trend BULLISH, total return +14.71%, position weight 0.4%; conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                                | INTACT          |            4 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting                                 | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| TATPOW     | Power                | 0.4%     | +16.42%        | N/A             | SELL        | Exit all 8 sh (~₹2,641)                                         | Trend exit: month-end close ₹323.05 < 10-month average ₹375.19. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.3%     | +84.06%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,272)                                        | Trend exit: month-end close ₹229.15 < 10-month average ₹233.73. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +11.77%        | N/A             | HOLD        | Hold                                                            | Position hold: Technical trend BULLISH, total return +11.77%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹296.04 vs 200-day average ₹272.81 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Oil & Gas**: 20.7%
* **Banking**: 20.0%
* **Commodities**: 8.4%
* **Power**: 8.0%
* **IT**: 6.9%
* **Broad Market**: 5.2%
* **Consumption**: 5.1%
* **Defense**: 5.1%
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
| Financials        | 29.1%      | 25.0% | ⚠️ BREACH | FEDBAN (2.6%), HDFBAN (17.0%), KOTAKBKETF (0.3%), JIOFIN (1.8%), TATCAP (2.4%), +1 more |
| Energy & Power    | 28.8%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.7%), SJVLIM (0.6%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.3%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.8%), HINPET (0.8%), PETLNG (0.7%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.4%       | 25.0% | OK        | ICIGOL (4.0%), ICIPSE (4.4%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.0%           | 17.57%             | +0.44% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 15.7%           | 16.04%             | +0.33% via ICINIF                        |
| WIPRO    | 6.5%            | 6.50%              | Direct only                              |
| TATGLO   | 5.1%            | 5.14%              | Direct only                              |
| BHAELE   | 5.1%            | 5.07%              | Direct only                              |
| LIC      | 5.0%            | 4.97%              | Direct only                              |
| ICIPSE   | 4.4%            | 4.42%              | Direct only                              |
| JSWENE   | 4.1%            | 4.12%              | Direct only                              |
| ICIGOL   | 4.0%            | 4.02%              | Direct only                              |
| ICINIF   | 3.8%            | 3.83%              | Direct only                              |
| LGELEC   | 3.5%            | 3.47%              | Direct only                              |
| IDECEL   | 2.7%            | 2.68%              | Direct only                              |
| FEDBAN   | 2.6%            | 2.64%              | +0.01% via KOTAKBKETF                    |
| TATCAP   | 2.4%            | 2.38%              | Direct only                              |
| ASHLEY   | 2.4%            | 2.37%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.2%** (Target: 50.0%, Gap: +44.8%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.8%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.8%     | ₹25,324 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,565  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,346  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 17.0%    | ₹112,846 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 15.7%    | ₹104,052 | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.2%     | ₹8,270   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,928   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.5%     | ₹43,050  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 5.0%     | ₹32,880  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.5%     | ₹22,950  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.6%     | ₹17,424  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.4%     | ₹15,727  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.4%     | ₹15,699  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.8%     | ₹11,646  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,704   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.7%     | ₹4,654   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,821   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,641   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹1,997   | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.1%     | ₹34,002  | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.1%     | ₹33,564  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.4%     | ₹29,294  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.1%     | ₹27,284  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.8%     | ₹11,838  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹11,320  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.8%     | ₹5,375   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.7%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.7%     | ₹4,403   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.6%     | ₹3,705   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,450   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.0%     | ₹26,603  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.7%     | ₹17,745  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.3%     | ₹2,272   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹1,997)  |
| SEQSCI     | Pharma         | 0.3%     |            2 | Exit all 10 sh (~₹2,272)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,641)   |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,821)  |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,450)  |
| SJVLIM     | Power          | 0.6%     |            3 | Exit all 67 sh (~₹3,705)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,346)  |
| NHPC       | Power          | 0.7%     |            3 | Exit all 55 sh (~₹4,403)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,565) |
| PETLNG     | Oil & Gas      | 0.7%     |            4 | Exit all 14 sh (~₹4,654)  |
| ENGIND     | Infrastructure | 0.7%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.8%     |            3 | Exit all 14 sh (~₹5,375)  |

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
| Total Unrealised LTCG (> 365 days)    | ₹50,767.18  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹50,767.18  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹8,536.10   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹137,187**, Tax savings potential: **₹19,241**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹868.05  | ₹1455.47   | ₹32,308             | LTCG      | ₹4,039                |
| RELIND   |       27 | ₹1369.10 | ₹2228.99   | ₹23,217             | LTCG      | ₹2,902                |
| LIC      |       45 | ₹411.00  | ₹895.05    | ₹21,782             | LTCG      | ₹2,723                |
| ICIPSE   |      193 | ₹151.78  | ₹250.36    | ₹19,025             | STCG      | ₹3,805                |
| WIPRO    |      170 | ₹195.68  | ₹304.31    | ₹18,467             | LTCG/STCG | ₹2,352                |
| ICIGOL   |      250 | ₹106.41  | ₹138.24    | ₹7,957              | STCG      | ₹1,591                |
| JSWENE   |       28 | ₹505.25  | ₹668.00    | ₹4,557              | LTCG      | ₹570                  |
| JIOFIN   |       28 | ₹223.36  | ₹344.38    | ₹3,389              | LTCG      | ₹424                  |
| ASHLEY   |       41 | ₹148.10  | ₹215.55    | ₹2,766              | LTCG      | ₹346                  |
| SJVLIM   |       67 | ₹55.30   | ₹86.95     | ₹2,121              | LTCG      | ₹265                  |

*Showing top 10 of 17 loss-harvest candidates.*


