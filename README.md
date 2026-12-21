# Orchestrated Multi-Agent Portfolio Audit - 2026-12-21

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-12-21
* **Portfolio XIRR**: **-5.45%** (Current Traded Positions Value: ₹493,047)
* **Benchmark XIRR**: **7.73%** (Simulated Benchmark Value: ₹682,757)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| FEDBAN     |         48 |           48 | ₹16,166         | 29.30%  | Full                 |
| KOTAKBKETF |         30 |           30 | ₹1,960          | 28.63%  | Full                 |
| NIPNIT     |         76 |           76 | ₹2,766          | 24.80%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹16,455         | 22.55%  | Full                 |
| BHAELE     |         80 |           48 | ₹20,455         | 16.31%  | Partial (48/80 sh)   |
| GAIL       |         61 |           61 | ₹11,376         | 15.95%  | Full                 |
| GUJPPL     |         20 |           20 | ₹3,213          | 15.21%  | Full                 |
| ENGIND     |         21 |           21 | ₹4,866          | 14.85%  | Full                 |
| ICINIF     |         86 |           86 | ₹25,013         | 14.76%  | Full                 |
| SEQSCI     |         10 |           10 | ₹2,200          | 13.74%  | Full                 |
| NHPC       |         55 |           55 | ₹4,160          | 9.16%   | Full                 |
| TATGLO     |         30 |           30 | ₹34,647         | 7.71%   | Full                 |
| DRREDD     |          6 |            6 | ₹7,962          | 6.65%   | Full                 |
| HDF250     |         24 |           24 | ₹4,344          | 5.79%   | Full                 |
| NTPC       |         12 |           12 | ₹3,829          | 5.02%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,595          | 4.82%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,655          | 3.16%   | Full                 |
| HINPET     |         14 |           14 | ₹5,464          | 2.94%   | Full                 |
| MIR150     |        194 |          194 | ₹4,481          | -0.82%  | Full                 |
| JSWENE     |         54 |           54 | ₹26,236         | -1.23%  | Full                 |
| GUJGA      |          7 |            7 | ₹2,808          | -7.24%  | Full                 |
| ONGC       |         39 |           39 | ₹8,458          | -7.85%  | Full                 |
| HDFBAN     |        130 |           75 | ₹65,134         | -8.85%  | Partial (75/130 sh)  |
| RELIND     |         76 |           74 | ₹91,427         | -9.64%  | Partial (74/76 sh)   |
| ASHLEY     |        106 |           53 | ₹7,635          | -9.96%  | Partial (53/106 sh)  |
| SJVLIM     |         67 |           67 | ₹3,564          | -14.89% | Full                 |
| WIPRO      |        220 |          170 | ₹32,232         | -18.27% | Partial (170/220 sh) |
| JIOFIN     |         53 |           28 | ₹5,726          | -18.96% | Partial (28/53 sh)   |
| ICIGOL     |        250 |          250 | ₹26,577         | -28.14% | Full                 |
| LIC        |         80 |           45 | ₹18,315         | -48.12% | Partial (45/80 sh)   |
| ICIPSE     |        193 |          193 | ₹28,327         | -48.74% | Full                 |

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
| HDFBAN     | Banking              | 17.6%    | +17.99%        | N/A             | TRIM        | Trim 71 sh (~₹61,660) → 8.0% weight | Position cap breach: Weight 17.6% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 14.6%    | +6.63%         | N/A             | TRIM        | Trim 35 sh (~₹43,242) → 7.9% weight | Position cap breach: Weight 14.6% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| WIPRO      | IT                   | 6.5%     | -19.80%        | N/A             | SELL        | Exit all 220 sh (~₹41,712)          | Thesis invalidated: Price ₹189.60 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| TATGLO     | Consumption          | 5.4%     | +44.25%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1154.90 moving sideways between 50 DMA (₹1076.61) and 200 DMA (₹1085.28); conviction (3/5) thesis INTACT above invalidation (₹736.57).                                                                                              | INTACT          |            3 |
| BHAELE     | Defense              | 5.3%     | +170.01%       | ₹330.97         | HOLD        | Hold                                | Consolidation hold: Price ₹426.15 moving sideways between 50 DMA (₹396.39) and 200 DMA (₹411.49); conviction (3/5) thesis INTACT above invalidation (₹145.20).                                                                                                 | INTACT          |            3 |
| LIC        | Insurance            | 5.1%     | -54.68%        | N/A             | SELL        | Exit all 80 sh (~₹32,560)           | Thesis invalidated: Price ₹407.00 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| ICIPSE     | Commodities          | 4.4%     | -41.59%        | N/A             | SELL        | Exit all 193 sh (~₹28,327)          | Thesis invalidated: Price ₹146.77 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ICIGOL     | Commodities          | 4.1%     | -23.37%        | N/A             | SELL        | Exit all 250 sh (~₹26,577)          | Thesis invalidated: Price ₹106.31 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| JSWENE     | Power                | 4.1%     | -4.49%         | N/A             | SELL        | Exit all 54 sh (~₹26,236)           | Trend exit: month-end close ₹478.20 < 10-month average ₹523.98. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICINIF     | Broad Market         | 3.9%     | +7.29%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +7.29%, position weight 3.9%; conviction (4/5) thesis INTACT above invalidation (₹238.55).                                                                                                                | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.4%     | +46.02%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1664.60 moving sideways between 50 DMA (₹1729.53) and 200 DMA (₹1614.76); conviction (4/5) thesis INTACT above invalidation (₹1003.20).                                                                                             | INTACT          |            4 |
| IDECEL     | Telecom              | 2.6%     | +48.44%        | N/A             | SELL        | Exit all 1500 sh (~₹16,455)         | Trend exit: month-end close ₹11.64 < 10-month average ₹12.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| FEDBAN     | Banking              | 2.5%     | +124.70%       | ₹264.63         | HOLD        | Hold                                | Consolidation hold: Price ₹336.80 moving sideways between 50 DMA (₹348.57) and 200 DMA (₹322.63); conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                 | INTACT          |            4 |
| TATCAP     | Financial Services   | 2.4%     | +3.34%         | N/A             | HOLD        | Hold                                | Pullback hold: Price ₹336.90 < 200 DMA (₹336.91) with return +3.34%; thesis remains INTACT above invalidation (₹286.88).                                                                                                                                       | INTACT          |            4 |
| ASHLEY     | Auto                 | 2.4%     | +45.53%        | N/A             | SELL        | Exit all 106 sh (~₹15,269)          | Trend exit: month-end close ₹152.22 < 10-month average ₹161.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| GAIL       | Oil & Gas            | 1.8%     | +19.90%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +19.90%, position weight 1.8%; conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                               | INTACT          |            4 |
| NTPGRE     | Power                | 1.7%     | -25.84%        | N/A             | SELL        | Exit all 138 sh (~₹11,052)          | Thesis invalidated: Price ₹80.09 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| JIOFIN     | Financial Services   | 1.7%     | -11.92%        | N/A             | SELL        | Exit all 53 sh (~₹10,838)           | Thesis invalidated: Price ₹204.50 <= invalidation price ₹213.61.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.3%     | -10.95%        | N/A             | SELL        | Exit all 39 sh (~₹8,458)            | Trend exit: month-end close ₹223.40 < 10-month average ₹242.76. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.2%     | +11.74%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1327.00 moving sideways between 50 DMA (₹1344.58) and 200 DMA (₹1267.24); conviction (5/5) thesis INTACT above invalidation (₹1009.47).                                                                                             | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.9%     | +4.90%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +4.90%, position weight 0.9%; conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                                | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.8%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting     | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.7%     | +5.35%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +5.35%, position weight 0.7%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | -0.39%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹23.10 moving sideways between 50 DMA (₹22.69) and 200 DMA (₹22.76); conviction (4/5) thesis INTACT above invalidation (₹20.41).                                                                                                     | INTACT          |            4 |
| HDF250     | Broad Market         | 0.7%     | +2.80%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| NHPC       | Power                | 0.6%     | +29.48%        | N/A             | HOLD        | Hold                                | Pullback hold: Price ₹75.64 < 200 DMA (₹76.95) with return +29.48%; thesis remains INTACT above invalidation (₹53.75).                                                                                                                                         | INTACT          |            3 |
| NTPC       | Power                | 0.6%     | +15.08%        | N/A             | SELL        | Exit all 12 sh (~₹3,829)            | Trend exit: month-end close ₹335.35 < 10-month average ₹348.66. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| SJVLIM     | Power                | 0.6%     | -39.27%        | N/A             | SELL        | Exit all 67 sh (~₹3,564)            | Thesis invalidated: Price ₹53.19 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| GUJPPL     | Infrastructure       | 0.5%     | +88.17%        | ₹133.52         | HOLD        | Hold                                | Consolidation hold: Price ₹160.66 moving sideways between 50 DMA (₹166.66) and 200 DMA (₹154.18); conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                  | INTACT          |            3 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting     | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| NIPNIT     | IT                   | 0.4%     | +12.48%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +12.48%, position weight 0.4%; conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                                | INTACT          |            4 |
| TATPOW     | Power                | 0.4%     | +14.41%        | N/A             | SELL        | Exit all 8 sh (~₹2,595)             | Trend exit: month-end close ₹323.05 < 10-month average ₹375.19. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.3%     | +78.21%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,200)            | Trend exit: month-end close ₹229.15 < 10-month average ₹233.73. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +9.65%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +9.65%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                 | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹291.73 vs 200-day average ₹273.06 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Banking**: 20.4%
* **Oil & Gas**: 19.7%
* **Commodities**: 8.6%
* **Power**: 8.0%
* **IT**: 6.9%
* **Consumption**: 5.4%
* **Defense**: 5.3%
* **Broad Market**: 5.3%
* **Insurance**: 5.1%
* **Financial Services**: 4.1%
* **Consumer Electronics**: 3.4%
* **Telecom**: 2.6%
* **Auto**: 2.4%
* **Pharma**: 1.6%
* **Infrastructure**: 1.3%
* **Financials (combined)**: 29.6%
### Risk Factor Groups Concentration

Portfolio exposure across macro risk buckets (Risk Cap: **25.0%**):

| Risk Group        | Exposure   | Cap   | Status    | Top Constituents                                                                        |
|:------------------|:-----------|:------|:----------|:----------------------------------------------------------------------------------------|
| Financials        | 29.6%      | 25.0% | ⚠️ BREACH | FEDBAN (2.5%), HDFBAN (17.6%), KOTAKBKETF (0.3%), JIOFIN (1.7%), TATCAP (2.4%), +1 more |
| Energy & Power    | 27.8%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.6%), SJVLIM (0.6%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.8%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.8%), HINPET (0.9%), PETLNG (0.7%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.6%       | 25.0% | OK        | ICIGOL (4.1%), ICIPSE (4.4%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.6%           | 18.13%             | +0.45% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 14.6%           | 14.97%             | +0.33% via ICINIF                        |
| WIPRO    | 6.5%            | 6.50%              | Direct only                              |
| TATGLO   | 5.4%            | 5.40%              | Direct only                              |
| BHAELE   | 5.3%            | 5.31%              | Direct only                              |
| LIC      | 5.1%            | 5.07%              | Direct only                              |
| ICIPSE   | 4.4%            | 4.42%              | Direct only                              |
| ICIGOL   | 4.1%            | 4.14%              | Direct only                              |
| JSWENE   | 4.1%            | 4.09%              | Direct only                              |
| ICINIF   | 3.9%            | 3.90%              | Direct only                              |
| LGELEC   | 3.4%            | 3.37%              | Direct only                              |
| IDECEL   | 2.6%            | 2.56%              | Direct only                              |
| FEDBAN   | 2.5%            | 2.53%              | +0.01% via KOTAKBKETF                    |
| TATCAP   | 2.4%            | 2.42%              | Direct only                              |
| ASHLEY   | 2.4%            | 2.38%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.3%** (Target: 50.0%, Gap: +44.7%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.7%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.9%     | ₹25,013 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,481  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,344  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 17.6%    | ₹112,899 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 14.6%    | ₹93,898  | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.2%     | ₹7,962   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,829   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.5%     | ₹41,712  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 5.1%     | ₹32,560  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.4%     | ₹21,640  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.5%     | ₹16,166  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.4%     | ₹15,497  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.4%     | ₹15,269  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.8%     | ₹11,376  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,458   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.7%     | ₹4,655   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,766   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,595   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹1,960   | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.4%     | ₹34,647  | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.3%     | ₹34,092  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.4%     | ₹28,327  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.1%     | ₹26,236  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹11,052  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.7%     | ₹10,838  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.9%     | ₹5,464   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.8%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.6%     | ₹4,160   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.6%     | ₹3,564   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,213   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.1%     | ₹26,577  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.6%     | ₹16,455  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.3%     | ₹2,200   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹1,960)  |
| SEQSCI     | Pharma         | 0.3%     |            2 | Exit all 10 sh (~₹2,200)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,595)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,766)  |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,213)  |
| SJVLIM     | Power          | 0.6%     |            3 | Exit all 67 sh (~₹3,564)  |
| NHPC       | Power          | 0.6%     |            3 | Exit all 55 sh (~₹4,160)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,344)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,481) |
| PETLNG     | Oil & Gas      | 0.7%     |            4 | Exit all 14 sh (~₹4,655)  |
| ENGIND     | Infrastructure | 0.8%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.9%     |            3 | Exit all 14 sh (~₹5,464)  |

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
| Total Unrealised LTCG (> 365 days)    | ₹45,109.73  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹45,109.73  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹6,610.18   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹147,102**, Tax savings potential: **₹20,750**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹868.45  | ₹1455.47   | ₹32,286             | LTCG      | ₹4,036                |
| RELIND   |       62 | ₹1235.50 | ₹1707.69   | ₹29,276             | LTCG/STCG | ₹3,812                |
| LIC      |       45 | ₹407.00  | ₹895.05    | ₹21,962             | LTCG      | ₹2,745                |
| ICIPSE   |      193 | ₹146.77  | ₹250.36    | ₹19,992             | STCG      | ₹3,998                |
| WIPRO    |      170 | ₹189.60  | ₹304.31    | ₹19,501             | LTCG/STCG | ₹2,536                |
| ICIGOL   |      250 | ₹106.31  | ₹138.24    | ₹7,983              | STCG      | ₹1,597                |
| JSWENE   |       28 | ₹485.85  | ₹668.00    | ₹5,100              | LTCG      | ₹638                  |
| JIOFIN   |       28 | ₹204.50  | ₹344.38    | ₹3,917              | LTCG      | ₹490                  |
| ASHLEY   |       43 | ₹144.05  | ₹212.38    | ₹2,938              | LTCG      | ₹367                  |
| SJVLIM   |       67 | ₹53.19   | ₹86.95     | ₹2,262              | LTCG      | ₹283                  |

*Showing top 10 of 17 loss-harvest candidates.*


