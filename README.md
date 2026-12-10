# Orchestrated Multi-Agent Portfolio Audit - 2026-12-10

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-12-10
* **Portfolio XIRR**: **-4.03%** (Current Traded Positions Value: ₹510,839)
* **Benchmark XIRR**: **8.41%** (Simulated Benchmark Value: ₹692,715)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| NIPNIT     |         76 |           76 | ₹2,936          | 42.33%  | Full                 |
| KOTAKBKETF |         30 |           30 | ₹2,001          | 40.06%  | Full                 |
| FEDBAN     |         48 |           48 | ₹17,232         | 32.14%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹17,925         | 29.42%  | Full                 |
| GAIL       |         61 |           61 | ₹12,261         | 23.41%  | Full                 |
| ICINIF     |         86 |           86 | ₹25,361         | 19.12%  | Full                 |
| GUJPPL     |         20 |           20 | ₹3,361          | 16.48%  | Full                 |
| ENGIND     |         21 |           21 | ₹4,866          | 15.10%  | Full                 |
| SEQSCI     |         10 |           10 | ₹2,313          | 15.10%  | Full                 |
| BHAELE     |         80 |           48 | ₹19,644         | 15.04%  | Partial (48/80 sh)   |
| DRREDD     |          6 |            6 | ₹8,681          | 11.98%  | Full                 |
| NHPC       |         55 |           55 | ₹4,378          | 11.12%  | Full                 |
| HDF250     |         24 |           24 | ₹4,384          | 8.28%   | Full                 |
| TATGLO     |         30 |           30 | ₹34,644         | 7.76%   | Full                 |
| NTPC       |         12 |           12 | ₹3,870          | 5.45%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,622          | 5.22%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,754          | 4.36%   | Full                 |
| HINPET     |         14 |           14 | ₹5,432          | 2.68%   | Full                 |
| MIR150     |        194 |          194 | ₹4,551          | 2.51%   | Full                 |
| JSWENE     |         54 |           54 | ₹26,528         | -0.87%  | Full                 |
| ONGC       |         39 |           39 | ₹8,775          | -5.42%  | Full                 |
| RELIND     |         76 |           74 | ₹98,205         | -7.18%  | Partial (74/76 sh)   |
| GUJGA      |          7 |            7 | ₹2,808          | -7.35%  | Full                 |
| ASHLEY     |        106 |           53 | ₹8,045          | -8.41%  | Partial (53/106 sh)  |
| HDFBAN     |        130 |           75 | ₹65,318         | -8.85%  | Partial (75/130 sh)  |
| SJVLIM     |         67 |           67 | ₹3,606          | -14.69% | Full                 |
| WIPRO      |        220 |          170 | ₹34,401         | -15.85% | Partial (170/220 sh) |
| JIOFIN     |         53 |           28 | ₹6,000          | -17.61% | Partial (28/53 sh)   |
| ICIGOL     |        250 |          250 | ₹27,375         | -26.28% | Full                 |
| ICIPSE     |        193 |          193 | ₹30,112         | -45.93% | Full                 |
| LIC        |         80 |           45 | ₹18,450         | -48.67% | Partial (45/80 sh)   |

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
| HDFBAN     | Banking              | 17.1%    | +18.33%        | N/A             | TRIM        | Trim 70 sh (~₹60,963) → 7.9% weight | Position cap breach: Weight 17.1% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 15.2%    | +14.53%        | N/A             | TRIM        | Trim 37 sh (~₹49,103) → 7.8% weight | Position cap breach: Weight 15.2% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| WIPRO      | IT                   | 6.7%     | -14.40%        | N/A             | SELL        | Exit all 220 sh (~₹44,519)          | Thesis invalidated: Price ₹202.36 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| TATGLO     | Consumption          | 5.2%     | +44.24%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1154.80 moving sideways between 50 DMA (₹1043.95) and 200 DMA (₹1085.31); conviction (3/5) thesis INTACT above invalidation (₹736.57).                                                                                              | INTACT          |            3 |
| LIC        | Insurance            | 5.0%     | -54.34%        | N/A             | SELL        | Exit all 80 sh (~₹32,800)           | Thesis invalidated: Price ₹410.00 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| BHAELE     | Defense              | 4.9%     | +159.30%       | ₹330.97         | HOLD        | Hold                                | Pullback hold: Price ₹409.25 < 200 DMA (₹412.20) with return +159.30%; thesis remains INTACT above invalidation (₹145.20).                                                                                                                                     | INTACT          |            3 |
| ICIPSE     | Commodities          | 4.5%     | -37.90%        | N/A             | SELL        | Exit all 193 sh (~₹30,112)          | Thesis invalidated: Price ₹156.02 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ICIGOL     | Commodities          | 4.1%     | -21.08%        | N/A             | SELL        | Exit all 250 sh (~₹27,375)          | Thesis invalidated: Price ₹109.50 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| JSWENE     | Power                | 4.0%     | -3.43%         | N/A             | SELL        | Exit all 54 sh (~₹26,528)           | Trend exit: month-end close ₹478.20 < 10-month average ₹523.98. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICINIF     | Broad Market         | 3.8%     | +8.79%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.4%     | +52.81%        | ₹1285.20        | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| IDECEL     | Telecom              | 2.7%     | +61.71%        | ₹11.05          | SELL        | Exit all 1500 sh (~₹17,925)         | Trend exit: month-end close ₹11.64 < 10-month average ₹12.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| FEDBAN     | Banking              | 2.6%     | +139.51%       | ₹264.63         | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +139.51%, position weight 2.6%; conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                              | INTACT          |            4 |
| ASHLEY     | Auto                 | 2.4%     | +53.35%        | ₹147.37         | SELL        | Exit all 106 sh (~₹16,090)          | Trend exit: month-end close ₹152.22 < 10-month average ₹161.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| TATCAP     | Financial Services   | 2.3%     | +3.65%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹337.90 moving sideways between 50 DMA (₹331.96) and 200 DMA (₹337.26); conviction (4/5) thesis INTACT above invalidation (₹286.88).                                                                                                 | INTACT          |            4 |
| GAIL       | Oil & Gas            | 1.9%     | +29.22%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +29.22%, position weight 1.9%; conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                               | INTACT          |            4 |
| JIOFIN     | Financial Services   | 1.7%     | -7.70%         | N/A             | SELL        | Exit all 53 sh (~₹11,358)           | Trend exit: month-end close ₹224.55 < 10-month average ₹234.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| NTPGRE     | Power                | 1.7%     | -24.32%        | N/A             | SELL        | Exit all 138 sh (~₹11,279)          | Thesis invalidated: Price ₹81.73 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.3%     | -7.61%         | N/A             | SELL        | Exit all 39 sh (~₹8,775)            | Trend exit: month-end close ₹223.40 < 10-month average ₹242.76. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.3%     | +21.82%        | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.8%     | +4.30%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹388.00 moving sideways between 50 DMA (₹362.40) and 200 DMA (₹365.71); conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                 | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.7%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting     | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.7%     | +7.60%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +7.60%, position weight 0.7%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | +1.16%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹23.46 moving sideways between 50 DMA (₹22.55) and 200 DMA (₹22.72); conviction (4/5) thesis INTACT above invalidation (₹20.41).                                                                                                     | INTACT          |            4 |
| HDF250     | Broad Market         | 0.7%     | +3.73%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| NHPC       | Power                | 0.7%     | +36.25%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹79.60 moving sideways between 50 DMA (₹75.47) and 200 DMA (₹76.88); conviction (3/5) thesis INTACT above invalidation (₹53.75).                                                                                                     | INTACT          |            3 |
| NTPC       | Power                | 0.6%     | +16.33%        | N/A             | SELL        | Exit all 12 sh (~₹3,870)            | Trend exit: month-end close ₹335.35 < 10-month average ₹348.66. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| SJVLIM     | Power                | 0.5%     | -38.55%        | N/A             | SELL        | Exit all 67 sh (~₹3,606)            | Thesis invalidated: Price ₹53.82 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| GUJPPL     | Infrastructure       | 0.5%     | +96.85%        | ₹133.52         | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +96.85%, position weight 0.5%; conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                                | INTACT          |            3 |
| NIPNIT     | IT                   | 0.4%     | +19.38%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +19.38%, position weight 0.4%; conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                                | INTACT          |            4 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting     | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| TATPOW     | Power                | 0.4%     | +15.57%        | N/A             | SELL        | Exit all 8 sh (~₹2,622)             | Trend exit: month-end close ₹323.05 < 10-month average ₹375.19. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.3%     | +87.35%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,313)            | Trend exit: month-end close ₹229.15 < 10-month average ₹233.73. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +11.99%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +11.99%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹296.29 vs 200-day average ₹272.88 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Oil & Gas**: 20.4%
* **Banking**: 20.0%
* **Commodities**: 8.7%
* **Power**: 7.9%
* **IT**: 7.2%
* **Consumption**: 5.2%
* **Broad Market**: 5.2%
* **Insurance**: 5.0%
* **Defense**: 4.9%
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
| Energy & Power    | 28.3%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.7%), SJVLIM (0.5%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.3%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.9%), HINPET (0.8%), PETLNG (0.7%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.7%       | 25.0% | OK        | ICIGOL (4.1%), ICIPSE (4.5%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.1%           | 17.64%             | +0.44% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 15.2%           | 15.57%             | +0.33% via ICINIF                        |
| WIPRO    | 6.7%            | 6.73%              | Direct only                              |
| TATGLO   | 5.2%            | 5.23%              | Direct only                              |
| LIC      | 5.0%            | 4.96%              | Direct only                              |
| BHAELE   | 4.9%            | 4.95%              | Direct only                              |
| ICIPSE   | 4.5%            | 4.55%              | Direct only                              |
| ICIGOL   | 4.1%            | 4.14%              | Direct only                              |
| JSWENE   | 4.0%            | 4.01%              | Direct only                              |
| ICINIF   | 3.8%            | 3.83%              | Direct only                              |
| LGELEC   | 3.4%            | 3.42%              | Direct only                              |
| IDECEL   | 2.7%            | 2.71%              | Direct only                              |
| FEDBAN   | 2.6%            | 2.61%              | +0.01% via KOTAKBKETF                    |
| ASHLEY   | 2.4%            | 2.43%              | Direct only                              |
| TATCAP   | 2.3%            | 2.35%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.2%** (Target: 50.0%, Gap: +44.8%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.8%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.8%     | ₹25,361 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,551  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,384  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 17.1%    | ₹113,217 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 15.2%    | ₹100,860 | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.3%     | ₹8,681   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,870   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.7%     | ₹44,519  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 5.0%     | ₹32,800  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.4%     | ₹22,646  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.6%     | ₹17,232  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.4%     | ₹16,090  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.3%     | ₹15,543  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.9%     | ₹12,261  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,775   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.7%     | ₹4,754   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,936   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,622   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹2,001   | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.2%     | ₹34,644  | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 4.9%     | ₹32,740  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.5%     | ₹30,112  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.0%     | ₹26,528  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.7%     | ₹11,358  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹11,279  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.8%     | ₹5,432   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.7%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.7%     | ₹4,378   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.5%     | ₹3,606   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,361   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.1%     | ₹27,375  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.7%     | ₹17,925  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.3%     | ₹2,313   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹2,001)  |
| SEQSCI     | Pharma         | 0.3%     |            2 | Exit all 10 sh (~₹2,313)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,622)   |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,936)  |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,361)  |
| SJVLIM     | Power          | 0.5%     |            3 | Exit all 67 sh (~₹3,606)  |
| NHPC       | Power          | 0.7%     |            3 | Exit all 55 sh (~₹4,378)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,384)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,551) |
| PETLNG     | Oil & Gas      | 0.7%     |            4 | Exit all 14 sh (~₹4,754)  |
| ENGIND     | Infrastructure | 0.7%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.8%     |            3 | Exit all 14 sh (~₹5,432)  |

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
| Total Unrealised LTCG (> 365 days)    | ₹50,190.71  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹50,190.71  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹8,435.44   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹136,215**, Tax savings potential: **₹18,954**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹870.90  | ₹1455.47   | ₹32,151             | LTCG      | ₹4,019                |
| RELIND   |       32 | ₹1327.10 | ₹2089.85   | ₹24,408             | LTCG/STCG | ₹3,055                |
| LIC      |       45 | ₹410.00  | ₹895.05    | ₹21,827             | LTCG      | ₹2,728                |
| ICIPSE   |      193 | ₹156.02  | ₹250.36    | ₹18,207             | STCG      | ₹3,641                |
| WIPRO    |       70 | ₹202.36  | ₹453.66    | ₹17,591             | LTCG/STCG | ₹2,202                |
| ICIGOL   |      250 | ₹109.50  | ₹138.24    | ₹7,185              | STCG      | ₹1,437                |
| JSWENE   |       28 | ₹491.25  | ₹668.00    | ₹4,949              | LTCG      | ₹619                  |
| JIOFIN   |       28 | ₹214.30  | ₹344.38    | ₹3,642              | LTCG      | ₹455                  |
| ASHLEY   |       41 | ₹151.79  | ₹215.55    | ₹2,614              | LTCG      | ₹327                  |
| SJVLIM   |       67 | ₹53.82   | ₹86.95     | ₹2,220              | LTCG      | ₹277                  |

*Showing top 10 of 17 loss-harvest candidates.*


