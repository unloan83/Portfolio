# Orchestrated Multi-Agent Portfolio Audit - 2026-12-05

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-12-04
* **Portfolio XIRR**: **-4.49%** (Current Traded Positions Value: ₹505,679)
* **Benchmark XIRR**: **8.01%** (Simulated Benchmark Value: ₹685,053)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| KOTAKBKETF |         30 |           30 | ₹1,966          | 34.72%  | Full                 |
| FEDBAN     |         48 |           48 | ₹16,752         | 31.19%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹17,850         | 29.42%  | Full                 |
| NIPNIT     |         76 |           76 | ₹2,736          | 24.61%  | Full                 |
| GAIL       |         61 |           61 | ₹11,588         | 18.32%  | Full                 |
| GUJPPL     |         20 |           20 | ₹3,447          | 17.20%  | Full                 |
| ICINIF     |         86 |           86 | ₹25,034         | 16.56%  | Full                 |
| BHAELE     |         80 |           48 | ₹20,362         | 16.39%  | Partial (48/80 sh)   |
| ENGIND     |         21 |           21 | ₹4,866          | 15.24%  | Full                 |
| SEQSCI     |         10 |           10 | ₹2,254          | 14.51%  | Full                 |
| NHPC       |         55 |           55 | ₹4,331          | 10.79%  | Full                 |
| DRREDD     |          6 |            6 | ₹8,430          | 10.28%  | Full                 |
| HDF250     |         24 |           24 | ₹4,371          | 7.90%   | Full                 |
| TATGLO     |         30 |           30 | ₹33,774         | 7.23%   | Full                 |
| NTPC       |         12 |           12 | ₹3,916          | 5.89%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,616          | 5.18%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,672          | 3.44%   | Full                 |
| HINPET     |         14 |           14 | ₹5,235          | 0.72%   | Full                 |
| MIR150     |        194 |          194 | ₹4,507          | 0.35%   | Full                 |
| JSWENE     |         54 |           54 | ₹27,049         | -0.22%  | Full                 |
| ONGC       |         39 |           39 | ₹8,714          | -5.99%  | Full                 |
| RELIND     |         76 |           74 | ₹98,842         | -6.99%  | Partial (74/76 sh)   |
| GUJGA      |          7 |            7 | ₹2,808          | -7.41%  | Full                 |
| ASHLEY     |        106 |           53 | ₹7,967          | -8.77%  | Partial (53/106 sh)  |
| HDFBAN     |        130 |           75 | ₹64,650         | -9.12%  | Partial (75/130 sh)  |
| SJVLIM     |         67 |           67 | ₹3,631          | -14.56% | Full                 |
| JIOFIN     |         53 |           28 | ₹6,107          | -17.12% | Partial (28/53 sh)   |
| WIPRO      |        220 |          170 | ₹32,394         | -18.45% | Partial (170/220 sh) |
| ICIGOL     |        250 |          250 | ₹26,583         | -29.59% | Full                 |
| ICIPSE     |        193 |          193 | ₹30,048         | -46.80% | Full                 |
| LIC        |         80 |           45 | ₹18,180         | -49.80% | Partial (45/80 sh)   |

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
| HDFBAN     | Banking              | 17.1%    | +17.12%        | N/A             | TRIM        | Trim 70 sh (~₹60,340) → 7.9% weight | Position cap breach: Weight 17.1% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 15.5%    | +15.28%        | N/A             | TRIM        | Trim 37 sh (~₹49,421) → 7.9% weight | Position cap breach: Weight 15.5% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| WIPRO      | IT                   | 6.4%     | -19.40%        | N/A             | SELL        | Exit all 220 sh (~₹41,921)          | Thesis invalidated: Price ₹190.55 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| BHAELE     | Defense              | 5.2%     | +168.77%       | ₹330.97         | HOLD        | Hold                                | Consolidation hold: Price ₹424.20 moving sideways between 50 DMA (₹388.94) and 200 DMA (₹412.50); conviction (3/5) thesis INTACT above invalidation (₹145.20).                                                                                                 | INTACT          |            3 |
| TATGLO     | Consumption          | 5.1%     | +40.62%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1125.80 moving sideways between 50 DMA (₹1035.33) and 200 DMA (₹1085.38); conviction (3/5) thesis INTACT above invalidation (₹736.57).                                                                                              | INTACT          |            3 |
| LIC        | Insurance            | 4.9%     | -55.01%        | N/A             | SELL        | Exit all 80 sh (~₹32,320)           | Thesis invalidated: Price ₹404.00 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| ICIPSE     | Commodities          | 4.6%     | -38.04%        | N/A             | SELL        | Exit all 193 sh (~₹30,048)          | Thesis invalidated: Price ₹155.69 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| JSWENE     | Power                | 4.1%     | -1.53%         | N/A             | SELL        | Exit all 54 sh (~₹27,049)           | Trend exit: month-end close ₹478.20 < 10-month average ₹523.98. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICIGOL     | Commodities          | 4.1%     | -23.36%        | N/A             | SELL        | Exit all 250 sh (~₹26,583)          | Thesis invalidated: Price ₹106.33 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| ICINIF     | Broad Market         | 3.8%     | +7.38%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹291.09 moving sideways between 50 DMA (₹270.58) and 200 DMA (₹270.63); conviction (4/5) thesis INTACT above invalidation (₹238.55).                                                                                                 | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.5%     | +53.96%        | ₹1285.20        | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| IDECEL     | Telecom              | 2.7%     | +61.03%        | ₹11.05          | SELL        | Exit all 1500 sh (~₹17,850)         | Trend exit: month-end close ₹11.64 < 10-month average ₹12.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| FEDBAN     | Banking              | 2.6%     | +132.84%       | ₹264.63         | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +132.84%, position weight 2.6%; conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                              | INTACT          |            4 |
| ASHLEY     | Auto                 | 2.4%     | +51.88%        | ₹147.37         | SELL        | Exit all 106 sh (~₹15,935)          | Trend exit: month-end close ₹152.22 < 10-month average ₹161.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| TATCAP     | Financial Services   | 2.4%     | +4.95%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹342.15 moving sideways between 50 DMA (₹332.46) and 200 DMA (₹337.55); conviction (4/5) thesis INTACT above invalidation (₹286.88).                                                                                                 | INTACT          |            4 |
| GAIL       | Oil & Gas            | 1.8%     | +22.12%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +22.12%, position weight 1.8%; conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                               | INTACT          |            4 |
| JIOFIN     | Financial Services   | 1.8%     | -6.06%         | N/A             | SELL        | Exit all 53 sh (~₹11,559)           | Trend exit: month-end close ₹224.55 < 10-month average ₹234.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| NTPGRE     | Power                | 1.7%     | -24.86%        | N/A             | SELL        | Exit all 138 sh (~₹11,199)          | Thesis invalidated: Price ₹81.15 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.3%     | -8.25%         | N/A             | SELL        | Exit all 39 sh (~₹8,714)            | Trend exit: month-end close ₹223.40 < 10-month average ₹242.76. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.3%     | +18.30%        | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.8%     | +0.52%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹373.95 moving sideways between 50 DMA (₹360.99) and 200 DMA (₹366.51); conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                 | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.7%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting     | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.7%     | +5.75%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +5.75%, position weight 0.7%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | +0.17%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹23.23 moving sideways between 50 DMA (₹22.54) and 200 DMA (₹22.71); conviction (4/5) thesis INTACT above invalidation (₹20.41).                                                                                                     | INTACT          |            4 |
| HDF250     | Broad Market         | 0.7%     | +3.44%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| NHPC       | Power                | 0.7%     | +34.80%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹78.75 moving sideways between 50 DMA (₹75.31) and 200 DMA (₹76.85); conviction (3/5) thesis INTACT above invalidation (₹53.75).                                                                                                     | INTACT          |            3 |
| NTPC       | Power                | 0.6%     | +17.70%        | N/A             | SELL        | Exit all 12 sh (~₹3,916)            | Trend exit: month-end close ₹335.35 < 10-month average ₹348.66. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| SJVLIM     | Power                | 0.6%     | -38.12%        | N/A             | SELL        | Exit all 67 sh (~₹3,631)            | Thesis invalidated: Price ₹54.20 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| GUJPPL     | Infrastructure       | 0.5%     | +101.87%       | ₹133.52         | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +101.87%, position weight 0.5%; conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                               | INTACT          |            3 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting     | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| NIPNIT     | IT                   | 0.4%     | +11.25%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +11.25%, position weight 0.4%; conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                                | INTACT          |            4 |
| TATPOW     | Power                | 0.4%     | +15.33%        | N/A             | SELL        | Exit all 8 sh (~₹2,616)             | Trend exit: month-end close ₹323.05 < 10-month average ₹375.19. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.3%     | +82.62%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,254)            | Trend exit: month-end close ₹229.15 < 10-month average ₹233.73. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +9.99%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +9.99%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                 | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹292.68 vs 200-day average ₹272.85 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Oil & Gas**: 20.5%
* **Banking**: 19.9%
* **Commodities**: 8.6%
* **Power**: 8.0%
* **IT**: 6.8%
* **Defense**: 5.2%
* **Broad Market**: 5.2%
* **Consumption**: 5.1%
* **Insurance**: 4.9%
* **Financial Services**: 4.2%
* **Consumer Electronics**: 3.5%
* **Telecom**: 2.7%
* **Auto**: 2.4%
* **Pharma**: 1.6%
* **Infrastructure**: 1.3%
* **Financials (combined)**: 29.0%
### Risk Factor Groups Concentration

Portfolio exposure across macro risk buckets (Risk Cap: **25.0%**):

| Risk Group        | Exposure   | Cap   | Status    | Top Constituents                                                                        |
|:------------------|:-----------|:------|:----------|:----------------------------------------------------------------------------------------|
| Financials        | 29.0%      | 25.0% | ⚠️ BREACH | FEDBAN (2.6%), HDFBAN (17.1%), KOTAKBKETF (0.3%), JIOFIN (1.8%), TATCAP (2.4%), +1 more |
| Energy & Power    | 28.5%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.7%), SJVLIM (0.6%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.4%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.8%), HINPET (0.8%), PETLNG (0.7%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.6%       | 25.0% | OK        | ICIGOL (4.1%), ICIPSE (4.6%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.1%           | 17.60%             | +0.44% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 15.5%           | 15.79%             | +0.32% via ICINIF                        |
| WIPRO    | 6.4%            | 6.39%              | Direct only                              |
| BHAELE   | 5.2%            | 5.17%              | Direct only                              |
| TATGLO   | 5.1%            | 5.15%              | Direct only                              |
| LIC      | 4.9%            | 4.93%              | Direct only                              |
| ICIPSE   | 4.6%            | 4.58%              | Direct only                              |
| JSWENE   | 4.1%            | 4.12%              | Direct only                              |
| ICIGOL   | 4.1%            | 4.05%              | Direct only                              |
| ICINIF   | 3.8%            | 3.82%              | Direct only                              |
| LGELEC   | 3.5%            | 3.48%              | Direct only                              |
| IDECEL   | 2.7%            | 2.72%              | Direct only                              |
| FEDBAN   | 2.6%            | 2.56%              | +0.01% via KOTAKBKETF                    |
| ASHLEY   | 2.4%            | 2.43%              | Direct only                              |
| TATCAP   | 2.4%            | 2.40%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.2%** (Target: 50.0%, Gap: +44.8%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.8%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.8%     | ₹25,034 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,507  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,371  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 17.1%    | ₹112,060 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 15.5%    | ₹101,513 | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.3%     | ₹8,430   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,916   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.4%     | ₹41,921  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 4.9%     | ₹32,320  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.5%     | ₹22,818  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.6%     | ₹16,752  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.4%     | ₹15,935  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.4%     | ₹15,739  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.8%     | ₹11,588  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,714   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.7%     | ₹4,672   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,736   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,616   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹1,966   | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.2%     | ₹33,936  | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.1%     | ₹33,774  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.6%     | ₹30,048  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.1%     | ₹27,049  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.8%     | ₹11,559  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹11,199  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.8%     | ₹5,235   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.7%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.7%     | ₹4,331   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.6%     | ₹3,631   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,447   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.1%     | ₹26,583  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.7%     | ₹17,850  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.3%     | ₹2,254   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹1,966)  |
| SEQSCI     | Pharma         | 0.3%     |            2 | Exit all 10 sh (~₹2,254)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,616)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,736)  |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,447)  |
| SJVLIM     | Power          | 0.6%     |            3 | Exit all 67 sh (~₹3,631)  |
| NHPC       | Power          | 0.7%     |            3 | Exit all 55 sh (~₹4,331)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,371)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,507) |
| PETLNG     | Oil & Gas      | 0.7%     |            4 | Exit all 14 sh (~₹4,672)  |
| ENGIND     | Infrastructure | 0.7%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.8%     |            3 | Exit all 14 sh (~₹5,235)  |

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
| Total Unrealised LTCG (> 365 days)    | ₹49,313.44  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹49,313.44  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹7,131.93   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹139,195**, Tax savings potential: **₹19,485**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹862.00  | ₹1455.47   | ₹32,641             | LTCG      | ₹4,080                |
| RELIND   |       32 | ₹1335.70 | ₹2089.85   | ₹24,133             | LTCG/STCG | ₹3,018                |
| LIC      |       45 | ₹404.00  | ₹895.05    | ₹22,097             | LTCG      | ₹2,762                |
| WIPRO    |      170 | ₹190.55  | ₹304.31    | ₹19,339             | LTCG/STCG | ₹2,507                |
| ICIPSE   |      193 | ₹155.69  | ₹250.36    | ₹18,270             | STCG      | ₹3,654                |
| ICIGOL   |      250 | ₹106.33  | ₹138.24    | ₹7,977              | STCG      | ₹1,595                |
| JSWENE   |       28 | ₹500.90  | ₹668.00    | ₹4,679              | LTCG      | ₹585                  |
| JIOFIN   |       28 | ₹218.10  | ₹344.38    | ₹3,536              | LTCG      | ₹442                  |
| ASHLEY   |       41 | ₹150.33  | ₹215.55    | ₹2,674              | LTCG      | ₹334                  |
| SJVLIM   |       67 | ₹54.20   | ₹86.95     | ₹2,194              | LTCG      | ₹274                  |

*Showing top 10 of 17 loss-harvest candidates.*


