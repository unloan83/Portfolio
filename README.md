# Orchestrated Multi-Agent Portfolio Audit - 2026-12-29

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-12-28
* **Portfolio XIRR**: **-5.83%** (Current Traded Positions Value: ₹487,905)
* **Benchmark XIRR**: **7.24%** (Simulated Benchmark Value: ₹675,221)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| FEDBAN     |         48 |           48 | ₹16,373         | 29.60%  | Full                 |
| KOTAKBKETF |         30 |           30 | ₹1,972          | 29.06%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹16,245         | 21.37%  | Full                 |
| NIPNIT     |         76 |           76 | ₹2,687          | 17.50%  | Full                 |
| BHAELE     |         80 |           48 | ₹19,795         | 15.07%  | Partial (48/80 sh)   |
| GUJPPL     |         20 |           20 | ₹3,182          | 14.89%  | Full                 |
| ENGIND     |         21 |           21 | ₹4,866          | 14.69%  | Full                 |
| SEQSCI     |         10 |           10 | ₹2,229          | 14.00%  | Full                 |
| GAIL       |         61 |           61 | ₹11,017         | 12.89%  | Full                 |
| ICINIF     |         86 |           86 | ₹24,697         | 11.49%  | Full                 |
| NHPC       |         55 |           55 | ₹4,206          | 9.49%   | Full                 |
| TATGLO     |         30 |           30 | ₹34,200         | 7.40%   | Full                 |
| DRREDD     |          6 |            6 | ₹7,977          | 6.68%   | Full                 |
| NTPC       |         12 |           12 | ₹3,794          | 4.69%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,759          | 4.29%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,535          | 4.00%   | Full                 |
| HDF250     |         24 |           24 | ₹4,300          | 3.44%   | Full                 |
| HINPET     |         14 |           14 | ₹5,505          | 3.31%   | Full                 |
| JSWENE     |         54 |           54 | ₹25,655         | -1.96%  | Full                 |
| MIR150     |        194 |          194 | ₹4,439          | -2.63%  | Full                 |
| GUJGA      |          7 |            7 | ₹2,808          | -7.17%  | Full                 |
| ONGC       |         39 |           39 | ₹8,445          | -7.84%  | Full                 |
| HDFBAN     |        130 |           75 | ₹64,485         | -9.04%  | Partial (75/130 sh)  |
| RELIND     |         76 |           74 | ₹90,931         | -9.77%  | Partial (74/76 sh)   |
| SJVLIM     |         67 |           67 | ₹4,167          | -10.34% | Full                 |
| ASHLEY     |        106 |           53 | ₹7,447          | -10.67% | Partial (53/106 sh)  |
| JIOFIN     |         53 |           28 | ₹5,687          | -19.05% | Partial (28/53 sh)   |
| WIPRO      |        220 |          170 | ₹30,962         | -19.74% | Partial (170/220 sh) |
| ICIGOL     |        250 |          250 | ₹26,487         | -27.88% | Full                 |
| LIC        |         80 |           45 | ₹18,068         | -48.16% | Partial (45/80 sh)   |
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
| HDFBAN     | Banking              | 17.6%    | +16.82%        | N/A             | TRIM        | Trim 71 sh (~₹61,046) → 8.0% weight | Position cap breach: Weight 17.6% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 14.7%    | +6.05%         | N/A             | TRIM        | Trim 35 sh (~₹43,008) → 7.9% weight | Position cap breach: Weight 14.7% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| WIPRO      | IT                   | 6.3%     | -22.96%        | N/A             | SELL        | Exit all 220 sh (~₹40,069)          | Thesis invalidated: Price ₹182.13 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| TATGLO     | Consumption          | 5.4%     | +42.39%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +42.39%, position weight 5.4%; conviction (3/5) thesis INTACT above invalidation (₹736.57).                                                                                                               | INTACT          |            3 |
| BHAELE     | Defense              | 5.2%     | +161.29%       | ₹330.97         | HOLD        | Hold                                | Consolidation hold: Price ₹412.40 moving sideways between 50 DMA (₹399.45) and 200 DMA (₹411.10); conviction (3/5) thesis INTACT above invalidation (₹145.20).                                                                                                 | INTACT          |            3 |
| LIC        | Insurance            | 5.1%     | -55.29%        | N/A             | SELL        | Exit all 80 sh (~₹32,120)           | Thesis invalidated: Price ₹401.50 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| ICIPSE     | Commodities          | 4.4%     | -42.29%        | N/A             | SELL        | Exit all 193 sh (~₹27,985)          | Thesis invalidated: Price ₹145.00 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ICIGOL     | Commodities          | 4.2%     | -23.63%        | N/A             | SELL        | Exit all 250 sh (~₹26,487)          | Thesis invalidated: Price ₹105.95 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| JSWENE     | Power                | 4.0%     | -6.61%         | N/A             | SELL        | Exit all 54 sh (~₹25,655)           | Trend exit: month-end close ₹478.20 < 10-month average ₹523.98. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICINIF     | Broad Market         | 3.9%     | +5.94%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +5.94%, position weight 3.9%; conviction (4/5) thesis INTACT above invalidation (₹238.55).                                                                                                                | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.4%     | +45.49%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1658.60 moving sideways between 50 DMA (₹1724.73) and 200 DMA (₹1615.91); conviction (4/5) thesis INTACT above invalidation (₹1003.20).                                                                                             | INTACT          |            4 |
| FEDBAN     | Banking              | 2.6%     | +127.57%       | ₹264.63         | HOLD        | Hold                                | Consolidation hold: Price ₹341.10 moving sideways between 50 DMA (₹349.39) and 200 DMA (₹323.28); conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                 | INTACT          |            4 |
| IDECEL     | Telecom              | 2.6%     | +46.55%        | N/A             | SELL        | Exit all 1500 sh (~₹16,245)         | Trend exit: month-end close ₹11.64 < 10-month average ₹12.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| TATCAP     | Financial Services   | 2.4%     | +3.37%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹337.00 moving sideways between 50 DMA (₹335.08) and 200 DMA (₹336.98); conviction (4/5) thesis INTACT above invalidation (₹286.88).                                                                                                 | INTACT          |            4 |
| ASHLEY     | Auto                 | 2.3%     | +41.96%        | N/A             | SELL        | Exit all 106 sh (~₹14,894)          | Trend exit: month-end close ₹152.22 < 10-month average ₹161.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| GAIL       | Oil & Gas            | 1.7%     | +16.11%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +16.11%, position weight 1.7%; conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                               | INTACT          |            4 |
| NTPGRE     | Power                | 1.7%     | -26.83%        | N/A             | SELL        | Exit all 138 sh (~₹10,905)          | Thesis invalidated: Price ₹79.02 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| JIOFIN     | Financial Services   | 1.7%     | -12.52%        | N/A             | SELL        | Exit all 53 sh (~₹10,764)           | Thesis invalidated: Price ₹203.10 <= invalidation price ₹213.61.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.3%     | -11.08%        | N/A             | SELL        | Exit all 39 sh (~₹8,445)            | Trend exit: month-end close ₹223.40 < 10-month average ₹242.76. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.3%     | +11.95%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1329.50 moving sideways between 50 DMA (₹1352.36) and 200 DMA (₹1267.84); conviction (5/5) thesis INTACT above invalidation (₹1009.47).                                                                                             | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.9%     | +5.70%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +5.70%, position weight 0.9%; conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                                | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.8%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting     | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.7%     | +7.70%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +7.70%, position weight 0.7%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | -1.34%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹22.88 moving sideways between 50 DMA (₹22.75) and 200 DMA (₹22.78); conviction (4/5) thesis INTACT above invalidation (₹20.41).                                                                                                     | INTACT          |            4 |
| HDF250     | Broad Market         | 0.7%     | +1.74%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| NHPC       | Power                | 0.7%     | +30.91%        | N/A             | HOLD        | Hold                                | Pullback hold: Price ₹76.48 < 200 DMA (₹76.98) with return +30.91%; thesis remains INTACT above invalidation (₹53.75).                                                                                                                                         | INTACT          |            3 |
| SJVLIM     | Power                | 0.7%     | -28.99%        | N/A             | SELL        | Exit all 67 sh (~₹4,167)            | Thesis invalidated: Price ₹62.20 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| NTPC       | Power                | 0.6%     | +14.06%        | N/A             | SELL        | Exit all 12 sh (~₹3,794)            | Trend exit: month-end close ₹335.35 < 10-month average ₹348.66. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| GUJPPL     | Infrastructure       | 0.5%     | +86.34%        | ₹133.52         | HOLD        | Hold                                | Consolidation hold: Price ₹159.10 moving sideways between 50 DMA (₹166.20) and 200 DMA (₹154.05); conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                  | INTACT          |            3 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting     | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| NIPNIT     | IT                   | 0.4%     | +9.27%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹35.36 moving sideways between 50 DMA (₹36.07) and 200 DMA (₹33.42); conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                     | INTACT          |            4 |
| TATPOW     | Power                | 0.4%     | +11.77%        | N/A             | SELL        | Exit all 8 sh (~₹2,535)             | Trend exit: month-end close ₹323.05 < 10-month average ₹375.19. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.4%     | +80.55%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,229)            | Trend exit: month-end close ₹229.15 < 10-month average ₹233.73. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +10.32%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +10.32%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹288.94 vs 200-day average ₹273.13 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Banking**: 20.5%
* **Oil & Gas**: 19.8%
* **Commodities**: 8.6%
* **Power**: 8.1%
* **IT**: 6.7%
* **Consumption**: 5.4%
* **Broad Market**: 5.3%
* **Defense**: 5.2%
* **Insurance**: 5.1%
* **Financial Services**: 4.1%
* **Consumer Electronics**: 3.4%
* **Telecom**: 2.6%
* **Auto**: 2.3%
* **Pharma**: 1.6%
* **Infrastructure**: 1.3%
* **Financials (combined)**: 29.7%
### Risk Factor Groups Concentration

Portfolio exposure across macro risk buckets (Risk Cap: **25.0%**):

| Risk Group        | Exposure   | Cap   | Status    | Top Constituents                                                                        |
|:------------------|:-----------|:------|:----------|:----------------------------------------------------------------------------------------|
| Financials        | 29.7%      | 25.0% | ⚠️ BREACH | FEDBAN (2.6%), HDFBAN (17.6%), KOTAKBKETF (0.3%), JIOFIN (1.7%), TATCAP (2.4%), +1 more |
| Energy & Power    | 27.9%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.7%), SJVLIM (0.7%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.8%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.7%), HINPET (0.9%), PETLNG (0.7%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.6%       | 25.0% | OK        | ICIGOL (4.2%), ICIPSE (4.4%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.6%           | 18.15%             | +0.45% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 14.7%           | 15.05%             | +0.33% via ICINIF                        |
| WIPRO    | 6.3%            | 6.31%              | Direct only                              |
| TATGLO   | 5.4%            | 5.39%              | Direct only                              |
| BHAELE   | 5.2%            | 5.20%              | Direct only                              |
| LIC      | 5.1%            | 5.06%              | Direct only                              |
| ICIPSE   | 4.4%            | 4.41%              | Direct only                              |
| ICIGOL   | 4.2%            | 4.17%              | Direct only                              |
| JSWENE   | 4.0%            | 4.04%              | Direct only                              |
| ICINIF   | 3.9%            | 3.89%              | Direct only                              |
| LGELEC   | 3.4%            | 3.40%              | Direct only                              |
| FEDBAN   | 2.6%            | 2.59%              | +0.01% via KOTAKBKETF                    |
| IDECEL   | 2.6%            | 2.56%              | Direct only                              |
| TATCAP   | 2.4%            | 2.44%              | Direct only                              |
| ASHLEY   | 2.3%            | 2.35%              | Direct only                              |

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
| HDFBAN     | Banking              | Single Stock  |            5 | 17.6%    | ₹111,774 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 14.7%    | ₹93,389  | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.3%     | ₹7,977   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,794   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.3%     | ₹40,069  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 5.1%     | ₹32,120  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.4%     | ₹21,562  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.6%     | ₹16,373  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.4%     | ₹15,502  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.3%     | ₹14,894  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.7%     | ₹11,017  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,445   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.7%     | ₹4,759   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,687   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,535   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹1,972   | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.4%     | ₹34,200  | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.2%     | ₹32,992  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.4%     | ₹27,985  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.0%     | ₹25,655  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹10,905  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.7%     | ₹10,764  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.9%     | ₹5,505   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.8%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.7%     | ₹4,206   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.7%     | ₹4,167   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,182   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.2%     | ₹26,487  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.6%     | ₹16,245  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.4%     | ₹2,229   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹1,972)  |
| SEQSCI     | Pharma         | 0.4%     |            2 | Exit all 10 sh (~₹2,229)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,535)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,687)  |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,182)  |
| SJVLIM     | Power          | 0.7%     |            3 | Exit all 67 sh (~₹4,167)  |
| NHPC       | Power          | 0.7%     |            3 | Exit all 55 sh (~₹4,206)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,300)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,439) |
| PETLNG     | Oil & Gas      | 0.7%     |            4 | Exit all 14 sh (~₹4,759)  |
| ENGIND     | Infrastructure | 0.8%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.9%     |            3 | Exit all 14 sh (~₹5,505)  |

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
| Total Unrealised LTCG (> 365 days)    | ₹43,607.85  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹43,607.85  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹5,775.18   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹149,906**, Tax savings potential: **₹21,209**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹859.80  | ₹1455.47   | ₹32,762             | LTCG      | ₹4,095                |
| RELIND   |       62 | ₹1228.80 | ₹1707.69   | ₹29,691             | LTCG/STCG | ₹3,876                |
| LIC      |       45 | ₹401.50  | ₹895.05    | ₹22,210             | LTCG      | ₹2,776                |
| WIPRO    |      170 | ₹182.13  | ₹304.31    | ₹20,771             | LTCG/STCG | ₹2,762                |
| ICIPSE   |      193 | ₹145.00  | ₹250.36    | ₹20,334             | STCG      | ₹4,067                |
| ICIGOL   |      250 | ₹105.95  | ₹138.24    | ₹8,073              | STCG      | ₹1,615                |
| JSWENE   |       28 | ₹475.10  | ₹668.00    | ₹5,401              | LTCG      | ₹675                  |
| JIOFIN   |       28 | ₹203.10  | ₹344.38    | ₹3,956              | LTCG      | ₹494                  |
| ASHLEY   |       43 | ₹140.51  | ₹212.38    | ₹3,090              | LTCG      | ₹386                  |
| SJVLIM   |       67 | ₹62.20   | ₹86.95     | ₹1,658              | LTCG      | ₹207                  |

*Showing top 10 of 17 loss-harvest candidates.*


