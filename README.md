# Orchestrated Multi-Agent Portfolio Audit - 2026-12-28

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-12-28
* **Portfolio XIRR**: **-5.81%** (Current Traded Positions Value: ₹488,141)
* **Benchmark XIRR**: **7.41%** (Simulated Benchmark Value: ₹678,166)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| FEDBAN     |         48 |           48 | ₹16,416         | 29.70%  | Full                 |
| KOTAKBKETF |         30 |           30 | ₹1,972          | 29.06%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹16,110         | 20.78%  | Full                 |
| NIPNIT     |         76 |           76 | ₹2,687          | 17.50%  | Full                 |
| BHAELE     |         80 |           48 | ₹19,862         | 15.19%  | Partial (48/80 sh)   |
| GUJPPL     |         20 |           20 | ₹3,202          | 15.05%  | Full                 |
| ENGIND     |         21 |           21 | ₹4,866          | 14.69%  | Full                 |
| SEQSCI     |         10 |           10 | ₹2,241          | 14.14%  | Full                 |
| GAIL       |         61 |           61 | ₹11,050         | 13.14%  | Full                 |
| ICINIF     |         86 |           86 | ₹24,697         | 11.49%  | Full                 |
| NHPC       |         55 |           55 | ₹4,249          | 9.86%   | Full                 |
| DRREDD     |          6 |            6 | ₹8,151          | 7.93%   | Full                 |
| TATGLO     |         30 |           30 | ₹33,744         | 7.12%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,827          | 5.06%   | Full                 |
| NTPC       |         12 |           12 | ₹3,828          | 4.99%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,542          | 4.08%   | Full                 |
| HDF250     |         24 |           24 | ₹4,300          | 3.44%   | Full                 |
| HINPET     |         14 |           14 | ₹5,515          | 3.41%   | Full                 |
| JSWENE     |         54 |           54 | ₹25,977         | -1.55%  | Full                 |
| MIR150     |        194 |          194 | ₹4,439          | -2.63%  | Full                 |
| GUJGA      |          7 |            7 | ₹2,808          | -7.17%  | Full                 |
| ONGC       |         39 |           39 | ₹8,463          | -7.70%  | Full                 |
| HDFBAN     |        130 |           75 | ₹64,316         | -9.10%  | Partial (75/130 sh)  |
| RELIND     |         76 |           74 | ₹91,050         | -9.72%  | Partial (74/76 sh)   |
| ASHLEY     |        106 |           53 | ₹7,362          | -11.02% | Partial (53/106 sh)  |
| SJVLIM     |         67 |           67 | ₹4,049          | -11.18% | Full                 |
| JIOFIN     |         53 |           28 | ₹5,706          | -18.94% | Partial (28/53 sh)   |
| WIPRO      |        220 |          170 | ₹31,151         | -19.49% | Partial (170/220 sh) |
| ICIGOL     |        250 |          250 | ₹26,487         | -27.88% | Full                 |
| LIC        |         80 |           45 | ₹18,090         | -48.11% | Partial (45/80 sh)   |
| ICIPSE     |        193 |          193 | ₹27,985         | -48.69% | Full                 |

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
| HDFBAN     | Banking              | 17.6%    | +16.51%        | N/A             | TRIM        | Trim 71 sh (~₹60,886) → 8.0% weight | Position cap breach: Weight 17.6% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 14.7%    | +6.19%         | N/A             | TRIM        | Trim 35 sh (~₹43,064) → 8.0% weight | Position cap breach: Weight 14.7% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| WIPRO      | IT                   | 6.4%     | -22.49%        | N/A             | SELL        | Exit all 220 sh (~₹40,313)          | Thesis invalidated: Price ₹183.24 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| TATGLO     | Consumption          | 5.3%     | +40.49%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +40.49%, position weight 5.3%; conviction (3/5) thesis INTACT above invalidation (₹736.57).                                                                                                               | INTACT          |            3 |
| BHAELE     | Defense              | 5.2%     | +162.18%       | ₹330.97         | HOLD        | Hold                                | Consolidation hold: Price ₹413.80 moving sideways between 50 DMA (₹400.12) and 200 DMA (₹410.95); conviction (3/5) thesis INTACT above invalidation (₹145.20).                                                                                                 | INTACT          |            3 |
| LIC        | Insurance            | 5.1%     | -55.23%        | N/A             | SELL        | Exit all 80 sh (~₹32,160)           | Thesis invalidated: Price ₹402.00 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| ICIPSE     | Commodities          | 4.4%     | -42.29%        | N/A             | SELL        | Exit all 193 sh (~₹27,985)          | Thesis invalidated: Price ₹145.00 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ICIGOL     | Commodities          | 4.2%     | -23.63%        | N/A             | SELL        | Exit all 250 sh (~₹26,487)          | Thesis invalidated: Price ₹105.95 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| JSWENE     | Power                | 4.1%     | -5.44%         | N/A             | SELL        | Exit all 54 sh (~₹25,977)           | Trend exit: month-end close ₹478.20 < 10-month average ₹523.98. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICINIF     | Broad Market         | 3.9%     | +5.94%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +5.94%, position weight 3.9%; conviction (4/5) thesis INTACT above invalidation (₹238.55).                                                                                                                | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.3%     | +42.78%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1627.70 moving sideways between 50 DMA (₹1722.12) and 200 DMA (₹1616.32); conviction (4/5) thesis INTACT above invalidation (₹1003.20).                                                                                             | INTACT          |            4 |
| FEDBAN     | Banking              | 2.6%     | +128.17%       | ₹264.63         | HOLD        | Hold                                | Consolidation hold: Price ₹342.00 moving sideways between 50 DMA (₹349.64) and 200 DMA (₹323.56); conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                 | INTACT          |            4 |
| IDECEL     | Telecom              | 2.5%     | +45.33%        | N/A             | SELL        | Exit all 1500 sh (~₹16,110)         | Trend exit: month-end close ₹11.64 < 10-month average ₹12.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| TATCAP     | Financial Services   | 2.5%     | +4.56%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹340.85 moving sideways between 50 DMA (₹335.35) and 200 DMA (₹337.09); conviction (4/5) thesis INTACT above invalidation (₹286.88).                                                                                                 | INTACT          |            4 |
| ASHLEY     | Auto                 | 2.3%     | +40.33%        | N/A             | SELL        | Exit all 106 sh (~₹14,723)          | Trend exit: month-end close ₹152.22 < 10-month average ₹161.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| GAIL       | Oil & Gas            | 1.7%     | +16.45%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +16.45%, position weight 1.7%; conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                               | INTACT          |            4 |
| NTPGRE     | Power                | 1.7%     | -27.25%        | N/A             | SELL        | Exit all 138 sh (~₹10,843)          | Thesis invalidated: Price ₹78.57 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| JIOFIN     | Financial Services   | 1.7%     | -12.22%        | N/A             | SELL        | Exit all 53 sh (~₹10,801)           | Thesis invalidated: Price ₹203.80 <= invalidation price ₹213.61.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.3%     | -10.89%        | N/A             | SELL        | Exit all 39 sh (~₹8,463)            | Trend exit: month-end close ₹223.40 < 10-month average ₹242.76. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.3%     | +14.39%        | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.9%     | +5.90%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +5.90%, position weight 0.9%; conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                                | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.8%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting     | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.8%     | +9.25%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +9.25%, position weight 0.8%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | -1.34%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹22.88 moving sideways between 50 DMA (₹22.75) and 200 DMA (₹22.78); conviction (4/5) thesis INTACT above invalidation (₹20.41).                                                                                                     | INTACT          |            4 |
| HDF250     | Broad Market         | 0.7%     | +1.74%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| NHPC       | Power                | 0.7%     | +32.25%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹77.26 moving sideways between 50 DMA (₹76.37) and 200 DMA (₹77.01); conviction (3/5) thesis INTACT above invalidation (₹53.75).                                                                                                     | INTACT          |            3 |
| SJVLIM     | Power                | 0.6%     | -31.01%        | N/A             | SELL        | Exit all 67 sh (~₹4,049)            | Thesis invalidated: Price ₹60.43 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| NTPC       | Power                | 0.6%     | +15.07%        | N/A             | SELL        | Exit all 12 sh (~₹3,828)            | Trend exit: month-end close ₹335.35 < 10-month average ₹348.66. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| GUJPPL     | Infrastructure       | 0.5%     | +87.51%        | ₹133.52         | HOLD        | Hold                                | Consolidation hold: Price ₹160.10 moving sideways between 50 DMA (₹166.03) and 200 DMA (₹154.07); conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                  | INTACT          |            3 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting     | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| NIPNIT     | IT                   | 0.4%     | +9.27%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹35.36 moving sideways between 50 DMA (₹36.07) and 200 DMA (₹33.42); conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                     | INTACT          |            4 |
| TATPOW     | Power                | 0.4%     | +12.05%        | N/A             | SELL        | Exit all 8 sh (~₹2,542)             | Trend exit: month-end close ₹323.05 < 10-month average ₹375.19. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.4%     | +81.55%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,241)            | Trend exit: month-end close ₹229.15 < 10-month average ₹233.73. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +10.32%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +10.32%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹288.94 vs 200-day average ₹273.13 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Banking**: 20.5%
* **Oil & Gas**: 19.9%
* **Commodities**: 8.6%
* **Power**: 8.1%
* **IT**: 6.8%
* **Consumption**: 5.3%
* **Broad Market**: 5.3%
* **Defense**: 5.2%
* **Insurance**: 5.1%
* **Financial Services**: 4.2%
* **Consumer Electronics**: 3.3%
* **Telecom**: 2.5%
* **Auto**: 2.3%
* **Pharma**: 1.6%
* **Infrastructure**: 1.3%
* **Financials (combined)**: 29.7%
### Risk Factor Groups Concentration

Portfolio exposure across macro risk buckets (Risk Cap: **25.0%**):

| Risk Group        | Exposure   | Cap   | Status    | Top Constituents                                                                        |
|:------------------|:-----------|:------|:----------|:----------------------------------------------------------------------------------------|
| Financials        | 29.7%      | 25.0% | ⚠️ BREACH | FEDBAN (2.6%), HDFBAN (17.6%), KOTAKBKETF (0.3%), JIOFIN (1.7%), TATCAP (2.5%), +1 more |
| Energy & Power    | 28.0%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.7%), SJVLIM (0.6%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.8%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.7%), HINPET (0.9%), PETLNG (0.8%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.6%       | 25.0% | OK        | ICIGOL (4.2%), ICIPSE (4.4%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.6%           | 18.11%             | +0.45% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 14.7%           | 15.07%             | +0.33% via ICINIF                        |
| WIPRO    | 6.4%            | 6.35%              | Direct only                              |
| TATGLO   | 5.3%            | 5.32%              | Direct only                              |
| BHAELE   | 5.2%            | 5.22%              | Direct only                              |
| LIC      | 5.1%            | 5.07%              | Direct only                              |
| ICIPSE   | 4.4%            | 4.41%              | Direct only                              |
| ICIGOL   | 4.2%            | 4.18%              | Direct only                              |
| JSWENE   | 4.1%            | 4.09%              | Direct only                              |
| ICINIF   | 3.9%            | 3.89%              | Direct only                              |
| LGELEC   | 3.3%            | 3.34%              | Direct only                              |
| FEDBAN   | 2.6%            | 2.60%              | +0.01% via KOTAKBKETF                    |
| IDECEL   | 2.5%            | 2.54%              | Direct only                              |
| TATCAP   | 2.5%            | 2.47%              | Direct only                              |
| ASHLEY   | 2.3%            | 2.32%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.3%** (Target: 50.0%, Gap: +44.7%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.7%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.9%     | ₹24,697 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,439  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,300  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 17.6%    | ₹111,481 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 14.7%    | ₹93,510  | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.3%     | ₹8,151   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,828   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.4%     | ₹40,313  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 5.1%     | ₹32,160  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.3%     | ₹21,160  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.6%     | ₹16,416  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.5%     | ₹15,679  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.3%     | ₹14,723  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.7%     | ₹11,050  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,463   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.8%     | ₹4,827   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,687   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,542   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹1,972   | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.3%     | ₹33,744  | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.2%     | ₹33,104  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.4%     | ₹27,985  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.1%     | ₹25,977  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹10,843  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.7%     | ₹10,801  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.9%     | ₹5,515   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.8%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.7%     | ₹4,249   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.6%     | ₹4,049   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,202   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.2%     | ₹26,487  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.5%     | ₹16,110  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.4%     | ₹2,241   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹1,972)  |
| SEQSCI     | Pharma         | 0.4%     |            2 | Exit all 10 sh (~₹2,241)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,542)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,687)  |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,202)  |
| SJVLIM     | Power          | 0.6%     |            3 | Exit all 67 sh (~₹4,049)  |
| NHPC       | Power          | 0.7%     |            3 | Exit all 55 sh (~₹4,249)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,300)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,439) |
| PETLNG     | Oil & Gas      | 0.8%     |            4 | Exit all 14 sh (~₹4,827)  |
| ENGIND     | Infrastructure | 0.8%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.9%     |            3 | Exit all 14 sh (~₹5,515)  |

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
| Total Unrealised LTCG (> 365 days)    | ₹43,646.91  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹43,646.91  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹5,751.38   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹149,686**, Tax savings potential: **₹21,169**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹857.55  | ₹1455.47   | ₹32,886             | LTCG      | ₹4,111                |
| RELIND   |       62 | ₹1230.40 | ₹1707.69   | ₹29,592             | LTCG/STCG | ₹3,861                |
| LIC      |       45 | ₹402.00  | ₹895.05    | ₹22,187             | LTCG      | ₹2,773                |
| WIPRO    |      170 | ₹183.24  | ₹304.31    | ₹20,582             | LTCG/STCG | ₹2,729                |
| ICIPSE   |      193 | ₹145.00  | ₹250.36    | ₹20,334             | STCG      | ₹4,067                |
| ICIGOL   |      250 | ₹105.95  | ₹138.24    | ₹8,073              | STCG      | ₹1,615                |
| JSWENE   |       28 | ₹481.05  | ₹668.00    | ₹5,235              | LTCG      | ₹654                  |
| JIOFIN   |       28 | ₹203.80  | ₹344.38    | ₹3,936              | LTCG      | ₹492                  |
| ASHLEY   |       43 | ₹138.90  | ₹212.38    | ₹3,160              | LTCG      | ₹395                  |
| SJVLIM   |       67 | ₹60.43   | ₹86.95     | ₹1,777              | LTCG      | ₹222                  |

*Showing top 10 of 17 loss-harvest candidates.*


