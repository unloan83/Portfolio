# Orchestrated Multi-Agent Portfolio Audit - 2026-12-18

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-12-18
* **Portfolio XIRR**: **-5.19%** (Current Traded Positions Value: ₹496,340)
* **Benchmark XIRR**: **8.02%** (Simulated Benchmark Value: ₹687,191)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| KOTAKBKETF |         30 |           30 | ₹1,992          | 35.38%  | Full                 |
| FEDBAN     |         48 |           48 | ₹16,464         | 30.10%  | Full                 |
| NIPNIT     |         76 |           76 | ₹2,761          | 24.78%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹16,575         | 23.19%  | Full                 |
| GAIL       |         61 |           61 | ₹11,561         | 17.52%  | Full                 |
| BHAELE     |         80 |           48 | ₹20,122         | 15.77%  | Partial (48/80 sh)   |
| GUJPPL     |         20 |           20 | ₹3,242          | 15.47%  | Full                 |
| ICINIF     |         86 |           86 | ₹25,013         | 15.02%  | Full                 |
| ENGIND     |         21 |           21 | ₹4,866          | 14.92%  | Full                 |
| SEQSCI     |         10 |           10 | ₹2,269          | 14.54%  | Full                 |
| NHPC       |         55 |           55 | ₹4,191          | 9.45%   | Full                 |
| DRREDD     |          6 |            6 | ₹8,314          | 9.23%   | Full                 |
| TATGLO     |         30 |           30 | ₹34,986         | 7.93%   | Full                 |
| HDF250     |         24 |           24 | ₹4,380          | 7.71%   | Full                 |
| NTPC       |         12 |           12 | ₹3,871          | 5.42%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,584          | 4.68%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,761          | 4.38%   | Full                 |
| HINPET     |         14 |           14 | ₹5,502          | 3.33%   | Full                 |
| MIR150     |        194 |          194 | ₹4,534          | 1.58%   | Full                 |
| JSWENE     |         54 |           54 | ₹26,719         | -0.62%  | Full                 |
| GUJGA      |          7 |            7 | ₹2,808          | -7.27%  | Full                 |
| ONGC       |         39 |           39 | ₹8,463          | -7.85%  | Full                 |
| HDFBAN     |        130 |           75 | ₹65,734         | -8.66%  | Partial (75/130 sh)  |
| RELIND     |         76 |           74 | ₹92,204         | -9.37%  | Partial (74/76 sh)   |
| ASHLEY     |        106 |           53 | ₹7,768          | -9.45%  | Partial (53/106 sh)  |
| SJVLIM     |         67 |           67 | ₹3,587          | -14.74% | Full                 |
| JIOFIN     |         53 |           28 | ₹5,883          | -18.12% | Partial (28/53 sh)   |
| WIPRO      |        220 |          170 | ₹31,756         | -18.94% | Partial (170/220 sh) |
| ICIGOL     |        250 |          250 | ₹26,562         | -28.44% | Full                 |
| LIC        |         80 |           45 | ₹18,657         | -47.54% | Partial (45/80 sh)   |
| ICIPSE     |        193 |          193 | ₹28,211         | -49.36% | Full                 |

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
| HDFBAN     | Banking              | 17.6%    | +19.08%        | N/A             | TRIM        | Trim 71 sh (~₹62,228) → 8.0% weight | Position cap breach: Weight 17.6% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 14.6%    | +7.54%         | N/A             | TRIM        | Trim 35 sh (~₹43,610) → 7.9% weight | Position cap breach: Weight 14.6% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| WIPRO      | IT                   | 6.3%     | -20.98%        | N/A             | SELL        | Exit all 220 sh (~₹41,096)          | Thesis invalidated: Price ₹186.80 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| TATGLO     | Consumption          | 5.4%     | +45.66%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1166.20 moving sideways between 50 DMA (₹1072.88) and 200 DMA (₹1085.32); conviction (3/5) thesis INTACT above invalidation (₹736.57).                                                                                              | INTACT          |            3 |
| BHAELE     | Defense              | 5.2%     | +165.60%       | ₹330.97         | HOLD        | Hold                                | Consolidation hold: Price ₹419.20 moving sideways between 50 DMA (₹395.43) and 200 DMA (₹411.54); conviction (3/5) thesis INTACT above invalidation (₹145.20).                                                                                                 | INTACT          |            3 |
| LIC        | Insurance            | 5.1%     | -53.83%        | N/A             | SELL        | Exit all 80 sh (~₹33,168)           | Thesis invalidated: Price ₹414.60 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| ICIPSE     | Commodities          | 4.4%     | -41.83%        | N/A             | SELL        | Exit all 193 sh (~₹28,211)          | Thesis invalidated: Price ₹146.17 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| JSWENE     | Power                | 4.1%     | -2.73%         | N/A             | SELL        | Exit all 54 sh (~₹26,719)           | Trend exit: month-end close ₹478.20 < 10-month average ₹523.98. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICIGOL     | Commodities          | 4.1%     | -23.42%        | N/A             | SELL        | Exit all 250 sh (~₹26,562)          | Thesis invalidated: Price ₹106.25 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| ICINIF     | Broad Market         | 3.9%     | +7.29%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +7.29%, position weight 3.9%; conviction (4/5) thesis INTACT above invalidation (₹238.55).                                                                                                                | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.6%     | +56.64%        | ₹1285.20        | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| IDECEL     | Telecom              | 2.6%     | +49.53%        | N/A             | SELL        | Exit all 1500 sh (~₹16,575)         | Trend exit: month-end close ₹11.64 < 10-month average ₹12.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| FEDBAN     | Banking              | 2.5%     | +128.83%       | ₹264.63         | HOLD        | Hold                                | Consolidation hold: Price ₹343.00 moving sideways between 50 DMA (₹348.30) and 200 DMA (₹322.44); conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                 | INTACT          |            4 |
| TATCAP     | Financial Services   | 2.4%     | +5.35%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹343.45 moving sideways between 50 DMA (₹333.80) and 200 DMA (₹336.90); conviction (4/5) thesis INTACT above invalidation (₹286.88).                                                                                                 | INTACT          |            4 |
| ASHLEY     | Auto                 | 2.4%     | +48.08%        | N/A             | SELL        | Exit all 106 sh (~₹15,536)          | Trend exit: month-end close ₹152.22 < 10-month average ₹161.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| GAIL       | Oil & Gas            | 1.8%     | +21.85%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +21.85%, position weight 1.8%; conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                               | INTACT          |            4 |
| JIOFIN     | Financial Services   | 1.7%     | -9.50%         | N/A             | SELL        | Exit all 53 sh (~₹11,136)           | Thesis invalidated: Price ₹210.12 <= invalidation price ₹213.61.                                                                                                                                                                                               | INVALIDATED     |            3 |
| NTPGRE     | Power                | 1.7%     | -26.71%        | N/A             | SELL        | Exit all 138 sh (~₹10,923)          | Thesis invalidated: Price ₹79.15 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.3%     | -10.89%        | N/A             | SELL        | Exit all 39 sh (~₹8,463)            | Trend exit: month-end close ₹223.40 < 10-month average ₹242.76. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.3%     | +16.68%        | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.9%     | +5.64%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +5.64%, position weight 0.9%; conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                                | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.8%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting     | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.7%     | +7.75%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +7.75%, position weight 0.7%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | +0.78%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹23.37 moving sideways between 50 DMA (₹22.67) and 200 DMA (₹22.76); conviction (4/5) thesis INTACT above invalidation (₹20.41).                                                                                                     | INTACT          |            4 |
| HDF250     | Broad Market         | 0.7%     | +3.65%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| NHPC       | Power                | 0.6%     | +30.43%        | N/A             | HOLD        | Hold                                | Pullback hold: Price ₹76.20 < 200 DMA (₹76.95) with return +30.43%; thesis remains INTACT above invalidation (₹53.75).                                                                                                                                         | INTACT          |            3 |
| NTPC       | Power                | 0.6%     | +16.35%        | N/A             | SELL        | Exit all 12 sh (~₹3,871)            | Trend exit: month-end close ₹335.35 < 10-month average ₹348.66. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| SJVLIM     | Power                | 0.6%     | -38.87%        | N/A             | SELL        | Exit all 67 sh (~₹3,587)            | Thesis invalidated: Price ₹53.54 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| GUJPPL     | Infrastructure       | 0.5%     | +89.85%        | ₹133.52         | HOLD        | Hold                                | Consolidation hold: Price ₹162.09 moving sideways between 50 DMA (₹166.83) and 200 DMA (₹154.23); conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                  | INTACT          |            3 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting     | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| NIPNIT     | IT                   | 0.4%     | +12.27%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +12.27%, position weight 0.4%; conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                                | INTACT          |            4 |
| TATPOW     | Power                | 0.4%     | +13.90%        | N/A             | SELL        | Exit all 8 sh (~₹2,584)             | Trend exit: month-end close ₹323.05 < 10-month average ₹375.19. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.4%     | +83.84%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,269)            | Trend exit: month-end close ₹229.15 < 10-month average ₹233.73. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +11.45%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +11.45%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹294.23 vs 200-day average ₹273.07 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Banking**: 20.5%
* **Oil & Gas**: 19.7%
* **Commodities**: 8.5%
* **Power**: 8.0%
* **IT**: 6.8%
* **Consumption**: 5.4%
* **Broad Market**: 5.2%
* **Defense**: 5.2%
* **Insurance**: 5.1%
* **Financial Services**: 4.2%
* **Consumer Electronics**: 3.6%
* **Telecom**: 2.6%
* **Auto**: 2.4%
* **Pharma**: 1.6%
* **Infrastructure**: 1.3%
* **Financials (combined)**: 29.7%
### Risk Factor Groups Concentration

Portfolio exposure across macro risk buckets (Risk Cap: **25.0%**):

| Risk Group        | Exposure   | Cap   | Status    | Top Constituents                                                                        |
|:------------------|:-----------|:------|:----------|:----------------------------------------------------------------------------------------|
| Financials        | 29.7%      | 25.0% | ⚠️ BREACH | FEDBAN (2.5%), HDFBAN (17.6%), KOTAKBKETF (0.3%), JIOFIN (1.7%), TATCAP (2.4%), +1 more |
| Energy & Power    | 27.8%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.6%), SJVLIM (0.6%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.7%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.8%), HINPET (0.9%), PETLNG (0.7%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.5%       | 25.0% | OK        | ICIGOL (4.1%), ICIPSE (4.4%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.6%           | 18.14%             | +0.44% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 14.6%           | 14.96%             | +0.33% via ICINIF                        |
| WIPRO    | 6.3%            | 6.35%              | Direct only                              |
| TATGLO   | 5.4%            | 5.41%              | Direct only                              |
| BHAELE   | 5.2%            | 5.18%              | Direct only                              |
| LIC      | 5.1%            | 5.12%              | Direct only                              |
| ICIPSE   | 4.4%            | 4.36%              | Direct only                              |
| JSWENE   | 4.1%            | 4.13%              | Direct only                              |
| ICIGOL   | 4.1%            | 4.10%              | Direct only                              |
| ICINIF   | 3.9%            | 3.86%              | Direct only                              |
| LGELEC   | 3.6%            | 3.59%              | Direct only                              |
| IDECEL   | 2.6%            | 2.56%              | Direct only                              |
| FEDBAN   | 2.5%            | 2.55%              | +0.01% via KOTAKBKETF                    |
| TATCAP   | 2.4%            | 2.44%              | Direct only                              |
| ASHLEY   | 2.4%            | 2.40%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.2%** (Target: 50.0%, Gap: +44.8%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.8%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.9%     | ₹25,013 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,534  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,380  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 17.6%    | ₹113,939 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 14.6%    | ₹94,696  | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.3%     | ₹8,314   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,871   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.3%     | ₹41,096  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 5.1%     | ₹33,168  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.6%     | ₹23,214  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.5%     | ₹16,464  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.4%     | ₹15,799  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.4%     | ₹15,536  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.8%     | ₹11,561  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,463   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.7%     | ₹4,761   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,761   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,584   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹1,992   | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.4%     | ₹34,986  | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.2%     | ₹33,536  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.4%     | ₹28,211  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.1%     | ₹26,719  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.7%     | ₹11,136  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹10,923  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.9%     | ₹5,502   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.8%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.6%     | ₹4,191   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.6%     | ₹3,587   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,242   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.1%     | ₹26,562  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.6%     | ₹16,575  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.4%     | ₹2,269   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹1,992)  |
| SEQSCI     | Pharma         | 0.4%     |            2 | Exit all 10 sh (~₹2,269)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,584)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,761)  |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,242)  |
| SJVLIM     | Power          | 0.6%     |            3 | Exit all 67 sh (~₹3,587)  |
| NHPC       | Power          | 0.6%     |            3 | Exit all 55 sh (~₹4,191)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,380)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,534) |
| PETLNG     | Oil & Gas      | 0.7%     |            4 | Exit all 14 sh (~₹4,761)  |
| ENGIND     | Infrastructure | 0.8%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.9%     |            3 | Exit all 14 sh (~₹5,502)  |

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
| Total Unrealised LTCG (> 365 days)    | ₹46,583.68  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹46,583.68  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹6,967.03   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹145,639**, Tax savings potential: **₹20,585**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹876.45  | ₹1455.47   | ₹31,846             | LTCG      | ₹3,981                |
| RELIND   |       62 | ₹1246.00 | ₹1707.69   | ₹28,625             | LTCG/STCG | ₹3,711                |
| LIC      |       45 | ₹414.60  | ₹895.05    | ₹21,620             | LTCG      | ₹2,703                |
| ICIPSE   |      193 | ₹146.17  | ₹250.36    | ₹20,108             | STCG      | ₹4,022                |
| WIPRO    |      170 | ₹186.80  | ₹304.31    | ₹19,977             | LTCG/STCG | ₹2,621                |
| ICIGOL   |      250 | ₹106.25  | ₹138.24    | ₹7,998              | STCG      | ₹1,600                |
| JSWENE   |       28 | ₹494.80  | ₹668.00    | ₹4,850              | LTCG      | ₹606                  |
| JIOFIN   |       28 | ₹210.12  | ₹344.38    | ₹3,759              | LTCG      | ₹470                  |
| ASHLEY   |       43 | ₹146.57  | ₹212.38    | ₹2,830              | LTCG      | ₹354                  |
| SJVLIM   |       67 | ₹53.54   | ₹86.95     | ₹2,238              | LTCG      | ₹280                  |

*Showing top 10 of 17 loss-harvest candidates.*


