# Orchestrated Multi-Agent Portfolio Audit - 2026-12-09

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-12-09
* **Portfolio XIRR**: **-4.16%** (Current Traded Positions Value: ₹509,335)
* **Benchmark XIRR**: **8.46%** (Simulated Benchmark Value: ₹693,463)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| NIPNIT     |         76 |           76 | ₹2,976          | 46.53%  | Full                 |
| KOTAKBKETF |         30 |           30 | ₹2,000          | 40.20%  | Full                 |
| FEDBAN     |         48 |           48 | ₹16,973         | 31.56%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹17,730         | 28.63%  | Full                 |
| GAIL       |         61 |           61 | ₹12,108         | 22.26%  | Full                 |
| ICINIF     |         86 |           86 | ₹25,361         | 19.23%  | Full                 |
| GUJPPL     |         20 |           20 | ₹3,455          | 17.21%  | Full                 |
| SEQSCI     |         10 |           10 | ₹2,349          | 15.50%  | Full                 |
| BHAELE     |         80 |           48 | ₹19,762         | 15.27%  | Partial (48/80 sh)   |
| ENGIND     |         21 |           21 | ₹4,866          | 15.12%  | Full                 |
| DRREDD     |          6 |            6 | ₹8,664          | 11.88%  | Full                 |
| NHPC       |         55 |           55 | ₹4,305          | 10.51%  | Full                 |
| HDF250     |         24 |           24 | ₹4,406          | 9.53%   | Full                 |
| TATGLO     |         30 |           30 | ₹34,365         | 7.59%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,853          | 5.49%   | Full                 |
| NTPC       |         12 |           12 | ₹3,814          | 4.94%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,598          | 4.91%   | Full                 |
| HINPET     |         14 |           14 | ₹5,458          | 2.94%   | Full                 |
| MIR150     |        194 |          194 | ₹4,551          | 2.52%   | Full                 |
| JSWENE     |         54 |           54 | ₹26,209         | -1.28%  | Full                 |
| ONGC       |         39 |           39 | ₹8,642          | -6.52%  | Full                 |
| RELIND     |         76 |           74 | ₹98,043         | -7.24%  | Partial (74/76 sh)   |
| GUJGA      |          7 |            7 | ₹2,808          | -7.36%  | Full                 |
| ASHLEY     |        106 |           53 | ₹7,946          | -8.81%  | Partial (53/106 sh)  |
| HDFBAN     |        130 |           75 | ₹64,988         | -8.97%  | Partial (75/130 sh)  |
| SJVLIM     |         67 |           67 | ₹3,623          | -14.57% | Full                 |
| WIPRO      |        220 |          170 | ₹34,729         | -15.48% | Partial (170/220 sh) |
| JIOFIN     |         53 |           28 | ₹6,040          | -17.40% | Partial (28/53 sh)   |
| ICIGOL     |        250 |          250 | ₹27,375         | -26.36% | Full                 |
| ICIPSE     |        193 |          193 | ₹29,820         | -46.73% | Full                 |
| LIC        |         80 |           45 | ₹18,518         | -48.59% | Partial (45/80 sh)   |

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
| HDFBAN     | Banking              | 17.1%    | +17.73%        | N/A             | TRIM        | Trim 70 sh (~₹60,655) → 7.9% weight | Position cap breach: Weight 17.1% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 15.2%    | +14.34%        | N/A             | TRIM        | Trim 37 sh (~₹49,021) → 7.8% weight | Position cap breach: Weight 15.2% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| WIPRO      | IT                   | 6.8%     | -13.59%        | N/A             | SELL        | Exit all 220 sh (~₹44,944)          | Thesis invalidated: Price ₹204.29 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| TATGLO     | Consumption          | 5.2%     | +43.08%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1145.50 moving sideways between 50 DMA (₹1047.13) and 200 DMA (₹1085.42); conviction (3/5) thesis INTACT above invalidation (₹736.57).                                                                                              | INTACT          |            3 |
| BHAELE     | Defense              | 5.0%     | +160.85%       | ₹330.97         | HOLD        | Hold                                | Pullback hold: Price ₹411.70 < 200 DMA (₹412.09) with return +160.85%; thesis remains INTACT above invalidation (₹145.20).                                                                                                                                     | INTACT          |            3 |
| LIC        | Insurance            | 5.0%     | -54.18%        | N/A             | SELL        | Exit all 80 sh (~₹32,920)           | Thesis invalidated: Price ₹411.50 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| ICIPSE     | Commodities          | 4.5%     | -38.51%        | N/A             | SELL        | Exit all 193 sh (~₹29,820)          | Thesis invalidated: Price ₹154.51 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ICIGOL     | Commodities          | 4.1%     | -21.08%        | N/A             | SELL        | Exit all 250 sh (~₹27,375)          | Thesis invalidated: Price ₹109.50 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| JSWENE     | Power                | 4.0%     | -4.59%         | N/A             | SELL        | Exit all 54 sh (~₹26,209)           | Trend exit: month-end close ₹478.20 < 10-month average ₹523.98. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICINIF     | Broad Market         | 3.8%     | +8.79%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.5%     | +54.77%        | ₹1285.20        | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| IDECEL     | Telecom              | 2.7%     | +59.95%        | ₹11.05          | SELL        | Exit all 1500 sh (~₹17,730)         | Trend exit: month-end close ₹11.64 < 10-month average ₹12.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| FEDBAN     | Banking              | 2.6%     | +135.91%       | ₹264.63         | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +135.91%, position weight 2.6%; conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                              | INTACT          |            4 |
| ASHLEY     | Auto                 | 2.4%     | +51.46%        | ₹147.37         | SELL        | Exit all 106 sh (~₹15,892)          | Trend exit: month-end close ₹152.22 < 10-month average ₹161.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| TATCAP     | Financial Services   | 2.4%     | +4.43%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹340.45 moving sideways between 50 DMA (₹332.05) and 200 DMA (₹337.20); conviction (4/5) thesis INTACT above invalidation (₹286.88).                                                                                                 | INTACT          |            4 |
| GAIL       | Oil & Gas            | 1.8%     | +27.61%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +27.61%, position weight 1.8%; conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                               | INTACT          |            4 |
| JIOFIN     | Financial Services   | 1.7%     | -7.10%         | N/A             | SELL        | Exit all 53 sh (~₹11,432)           | Trend exit: month-end close ₹224.55 < 10-month average ₹234.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| NTPGRE     | Power                | 1.7%     | -24.55%        | N/A             | SELL        | Exit all 138 sh (~₹11,246)          | Thesis invalidated: Price ₹81.49 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| DRREDD     | Pharma               | 1.3%     | +21.59%        | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            5 |
| ONGC       | Oil & Gas            | 1.3%     | -9.01%         | N/A             | SELL        | Exit all 39 sh (~₹8,642)            | Trend exit: month-end close ₹223.40 < 10-month average ₹242.76. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| HINPET     | Oil & Gas            | 0.8%     | +4.80%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹389.85 moving sideways between 50 DMA (₹363.19) and 200 DMA (₹365.52); conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                 | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.7%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting     | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.7%     | +9.84%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +9.84%, position weight 0.7%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | +1.16%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹23.46 moving sideways between 50 DMA (₹22.55) and 200 DMA (₹22.72); conviction (4/5) thesis INTACT above invalidation (₹20.41).                                                                                                     | INTACT          |            4 |
| HDF250     | Broad Market         | 0.7%     | +4.26%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| NHPC       | Power                | 0.7%     | +34.00%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹78.28 moving sideways between 50 DMA (₹75.52) and 200 DMA (₹76.90); conviction (3/5) thesis INTACT above invalidation (₹53.75).                                                                                                     | INTACT          |            3 |
| NTPC       | Power                | 0.6%     | +14.63%        | N/A             | SELL        | Exit all 12 sh (~₹3,814)            | Trend exit: month-end close ₹335.35 < 10-month average ₹348.66. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| SJVLIM     | Power                | 0.5%     | -38.26%        | N/A             | SELL        | Exit all 67 sh (~₹3,623)            | Thesis invalidated: Price ₹54.08 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| GUJPPL     | Infrastructure       | 0.5%     | +102.35%       | ₹133.52         | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +102.35%, position weight 0.5%; conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                               | INTACT          |            3 |
| NIPNIT     | IT                   | 0.5%     | +21.01%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +21.01%, position weight 0.5%; conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                                | INTACT          |            4 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting     | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| TATPOW     | Power                | 0.4%     | +14.53%        | N/A             | SELL        | Exit all 8 sh (~₹2,598)             | Trend exit: month-end close ₹323.05 < 10-month average ₹375.19. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.4%     | +90.29%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,349)            | Trend exit: month-end close ₹229.15 < 10-month average ₹233.73. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +11.92%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +11.92%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹296.03 vs 200-day average ₹272.92 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Oil & Gas**: 20.4%
* **Banking**: 19.9%
* **Commodities**: 8.7%
* **Power**: 7.8%
* **IT**: 7.3%
* **Consumption**: 5.2%
* **Broad Market**: 5.2%
* **Defense**: 5.0%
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
| Financials        | 29.0%      | 25.0% | ⚠️ BREACH | FEDBAN (2.6%), HDFBAN (17.1%), KOTAKBKETF (0.3%), JIOFIN (1.7%), TATCAP (2.4%), +1 more |
| Energy & Power    | 28.2%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.7%), SJVLIM (0.5%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.3%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.8%), HINPET (0.8%), PETLNG (0.7%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.7%       | 25.0% | OK        | ICIGOL (4.1%), ICIPSE (4.5%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.1%           | 17.58%             | +0.44% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 15.2%           | 15.57%             | +0.33% via ICINIF                        |
| WIPRO    | 6.8%            | 6.80%              | Direct only                              |
| TATGLO   | 5.2%            | 5.20%              | Direct only                              |
| BHAELE   | 5.0%            | 4.99%              | Direct only                              |
| LIC      | 5.0%            | 4.98%              | Direct only                              |
| ICIPSE   | 4.5%            | 4.51%              | Direct only                              |
| ICIGOL   | 4.1%            | 4.14%              | Direct only                              |
| JSWENE   | 4.0%            | 3.97%              | Direct only                              |
| ICINIF   | 3.8%            | 3.84%              | Direct only                              |
| LGELEC   | 3.5%            | 3.47%              | Direct only                              |
| IDECEL   | 2.7%            | 2.68%              | Direct only                              |
| FEDBAN   | 2.6%            | 2.58%              | +0.01% via KOTAKBKETF                    |
| ASHLEY   | 2.4%            | 2.41%              | Direct only                              |
| TATCAP   | 2.4%            | 2.37%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.2%** (Target: 50.0%, Gap: +44.8%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.8%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.8%     | ₹25,361 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,551  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,406  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 17.1%    | ₹112,645 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 15.2%    | ₹100,692 | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.3%     | ₹8,664   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,814   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.8%     | ₹44,944  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 5.0%     | ₹32,920  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.5%     | ₹22,937  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.6%     | ₹16,973  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.4%     | ₹15,892  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.4%     | ₹15,661  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.8%     | ₹12,108  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,642   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.7%     | ₹4,853   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.5%     | ₹2,976   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,598   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹2,000   | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.2%     | ₹34,365  | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.0%     | ₹32,936  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.5%     | ₹29,820  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.0%     | ₹26,209  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.7%     | ₹11,432  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹11,246  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.8%     | ₹5,458   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.7%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.7%     | ₹4,305   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.5%     | ₹3,623   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,455   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.1%     | ₹27,375  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.7%     | ₹17,730  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.4%     | ₹2,349   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹2,000)  |
| SEQSCI     | Pharma         | 0.4%     |            2 | Exit all 10 sh (~₹2,349)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,598)   |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| NIPNIT     | IT             | 0.5%     |            4 | Exit all 76 sh (~₹2,976)  |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,455)  |
| SJVLIM     | Power          | 0.5%     |            3 | Exit all 67 sh (~₹3,623)  |
| NHPC       | Power          | 0.7%     |            3 | Exit all 55 sh (~₹4,305)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,406)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,551) |
| PETLNG     | Oil & Gas      | 0.7%     |            4 | Exit all 14 sh (~₹4,853)  |
| ENGIND     | Infrastructure | 0.7%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.8%     |            3 | Exit all 14 sh (~₹5,458)  |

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
| Total Unrealised LTCG (> 365 days)    | ₹49,377.37  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹49,377.37  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹8,464.51   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹136,935**, Tax savings potential: **₹19,068**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹866.50  | ₹1455.47   | ₹32,394             | LTCG      | ₹4,049                |
| RELIND   |       32 | ₹1324.90 | ₹2089.85   | ₹24,478             | LTCG/STCG | ₹3,065                |
| LIC      |       45 | ₹411.50  | ₹895.05    | ₹21,760             | LTCG      | ₹2,720                |
| ICIPSE   |      193 | ₹154.51  | ₹250.36    | ₹18,498             | STCG      | ₹3,700                |
| WIPRO    |       55 | ₹204.29  | ₹521.89    | ₹17,468             | LTCG/STCG | ₹2,185                |
| ICIGOL   |      250 | ₹109.50  | ₹138.24    | ₹7,185              | STCG      | ₹1,437                |
| JSWENE   |       28 | ₹485.35  | ₹668.00    | ₹5,114              | LTCG      | ₹639                  |
| JIOFIN   |       28 | ₹215.70  | ₹344.38    | ₹3,603              | LTCG      | ₹450                  |
| ASHLEY   |       41 | ₹149.92  | ₹215.55    | ₹2,691              | LTCG      | ₹336                  |
| SJVLIM   |       67 | ₹54.08   | ₹86.95     | ₹2,202              | LTCG      | ₹275                  |

*Showing top 10 of 17 loss-harvest candidates.*


