# Orchestrated Multi-Agent Portfolio Audit - 2026-12-22

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-12-22
* **Portfolio XIRR**: **-5.61%** (Current Traded Positions Value: ₹491,058)
* **Benchmark XIRR**: **7.58%** (Simulated Benchmark Value: ₹680,157)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| FEDBAN     |         48 |           48 | ₹16,224         | 29.41%  | Full                 |
| KOTAKBKETF |         30 |           30 | ₹1,955          | 27.49%  | Full                 |
| NIPNIT     |         76 |           76 | ₹2,758          | 23.96%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹16,245         | 21.59%  | Full                 |
| BHAELE     |         80 |           48 | ₹20,448         | 16.28%  | Partial (48/80 sh)   |
| ENGIND     |         21 |           21 | ₹4,866          | 14.83%  | Full                 |
| GUJPPL     |         20 |           20 | ₹3,161          | 14.78%  | Full                 |
| ICINIF     |         86 |           86 | ₹25,013         | 14.67%  | Full                 |
| GAIL       |         61 |           61 | ₹11,140         | 14.04%  | Full                 |
| SEQSCI     |         10 |           10 | ₹2,150          | 13.16%  | Full                 |
| NHPC       |         55 |           55 | ₹4,240          | 9.84%   | Full                 |
| TATGLO     |         30 |           30 | ₹34,023         | 7.32%   | Full                 |
| DRREDD     |          6 |            6 | ₹7,927          | 6.38%   | Full                 |
| NTPC       |         12 |           12 | ₹3,815          | 4.90%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,581          | 4.63%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,725          | 3.95%   | Full                 |
| HDF250     |         24 |           24 | ₹4,306          | 3.86%   | Full                 |
| HINPET     |         14 |           14 | ₹5,500          | 3.29%   | Full                 |
| JSWENE     |         54 |           54 | ₹26,055         | -1.46%  | Full                 |
| MIR150     |        194 |          194 | ₹4,446          | -2.37%  | Full                 |
| GUJGA      |          7 |            7 | ₹2,808          | -7.23%  | Full                 |
| ONGC       |         39 |           39 | ₹8,465          | -7.78%  | Full                 |
| HDFBAN     |        130 |           75 | ₹64,853         | -8.94%  | Partial (75/130 sh)  |
| SJVLIM     |         67 |           67 | ₹4,276          | -9.64%  | Full                 |
| RELIND     |         76 |           74 | ₹91,390         | -9.65%  | Partial (74/76 sh)   |
| ASHLEY     |        106 |           53 | ₹7,526          | -10.40% | Partial (53/106 sh)  |
| WIPRO      |        220 |          170 | ₹32,190         | -18.30% | Partial (170/220 sh) |
| JIOFIN     |         53 |           28 | ₹5,650          | -19.37% | Partial (28/53 sh)   |
| ICIGOL     |        250 |          250 | ₹26,253         | -29.16% | Full                 |
| LIC        |         80 |           45 | ₹18,472         | -47.67% | Partial (45/80 sh)   |
| ICIPSE     |        193 |          193 | ₹27,599         | -50.26% | Full                 |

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
| HDFBAN     | Banking              | 17.6%    | +17.48%        | N/A             | TRIM        | Trim 71 sh (~₹61,394) → 8.0% weight | Position cap breach: Weight 17.6% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 14.7%    | +6.59%         | N/A             | TRIM        | Trim 35 sh (~₹43,225) → 7.9% weight | Position cap breach: Weight 14.7% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| WIPRO      | IT                   | 6.5%     | -19.91%        | N/A             | SELL        | Exit all 220 sh (~₹41,657)          | Thesis invalidated: Price ₹189.35 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| BHAELE     | Defense              | 5.3%     | +169.91%       | ₹330.97         | HOLD        | Hold                                | Consolidation hold: Price ₹426.00 moving sideways between 50 DMA (₹397.56) and 200 DMA (₹411.39); conviction (3/5) thesis INTACT above invalidation (₹145.20).                                                                                                 | INTACT          |            3 |
| TATGLO     | Consumption          | 5.3%     | +41.65%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1134.10 moving sideways between 50 DMA (₹1080.25) and 200 DMA (₹1085.20); conviction (3/5) thesis INTACT above invalidation (₹736.57).                                                                                              | INTACT          |            3 |
| LIC        | Insurance            | 5.1%     | -54.29%        | N/A             | SELL        | Exit all 80 sh (~₹32,840)           | Thesis invalidated: Price ₹410.50 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| ICIPSE     | Commodities          | 4.3%     | -43.09%        | N/A             | SELL        | Exit all 193 sh (~₹27,599)          | Thesis invalidated: Price ₹143.00 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ICIGOL     | Commodities          | 4.1%     | -24.31%        | N/A             | SELL        | Exit all 250 sh (~₹26,253)          | Thesis invalidated: Price ₹105.01 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| JSWENE     | Power                | 4.1%     | -5.15%         | N/A             | SELL        | Exit all 54 sh (~₹26,055)           | Trend exit: month-end close ₹478.20 < 10-month average ₹523.98. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICINIF     | Broad Market         | 3.9%     | +7.29%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +7.29%, position weight 3.9%; conviction (4/5) thesis INTACT above invalidation (₹238.55).                                                                                                                | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.4%     | +45.59%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1659.70 moving sideways between 50 DMA (₹1728.27) and 200 DMA (₹1615.26); conviction (4/5) thesis INTACT above invalidation (₹1003.20).                                                                                             | INTACT          |            4 |
| IDECEL     | Telecom              | 2.5%     | +46.55%        | N/A             | SELL        | Exit all 1500 sh (~₹16,245)         | Trend exit: month-end close ₹11.64 < 10-month average ₹12.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| FEDBAN     | Banking              | 2.5%     | +125.50%       | ₹264.63         | HOLD        | Hold                                | Consolidation hold: Price ₹338.00 moving sideways between 50 DMA (₹348.91) and 200 DMA (₹322.83); conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                 | INTACT          |            4 |
| TATCAP     | Financial Services   | 2.4%     | +3.01%         | N/A             | HOLD        | Hold                                | Pullback hold: Price ₹335.80 < 200 DMA (₹336.92) with return +3.01%; thesis remains INTACT above invalidation (₹286.88).                                                                                                                                       | INTACT          |            4 |
| ASHLEY     | Auto                 | 2.4%     | +43.46%        | N/A             | SELL        | Exit all 106 sh (~₹15,052)          | Trend exit: month-end close ₹152.22 < 10-month average ₹161.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| GAIL       | Oil & Gas            | 1.7%     | +17.40%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +17.40%, position weight 1.7%; conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                               | INTACT          |            4 |
| NTPGRE     | Power                | 1.7%     | -26.79%        | N/A             | SELL        | Exit all 138 sh (~₹10,912)          | Thesis invalidated: Price ₹79.07 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| JIOFIN     | Financial Services   | 1.7%     | -13.09%        | N/A             | SELL        | Exit all 53 sh (~₹10,694)           | Thesis invalidated: Price ₹201.78 <= invalidation price ₹213.61.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.3%     | -10.88%        | N/A             | SELL        | Exit all 39 sh (~₹8,465)            | Trend exit: month-end close ₹223.40 < 10-month average ₹242.76. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.2%     | +11.25%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1321.20 moving sideways between 50 DMA (₹1347.40) and 200 DMA (₹1267.29); conviction (5/5) thesis INTACT above invalidation (₹1009.47).                                                                                             | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.9%     | +5.60%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +5.60%, position weight 0.9%; conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                                | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.8%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting     | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.7%     | +6.94%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +6.94%, position weight 0.7%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | -1.16%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹22.92 moving sideways between 50 DMA (₹22.71) and 200 DMA (₹22.76); conviction (4/5) thesis INTACT above invalidation (₹20.41).                                                                                                     | INTACT          |            4 |
| HDF250     | Broad Market         | 0.7%     | +1.89%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| SJVLIM     | Power                | 0.7%     | -27.14%        | N/A             | SELL        | Exit all 67 sh (~₹4,276)            | Thesis invalidated: Price ₹63.82 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| NHPC       | Power                | 0.7%     | +31.98%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹77.10 moving sideways between 50 DMA (₹76.16) and 200 DMA (₹76.95); conviction (3/5) thesis INTACT above invalidation (₹53.75).                                                                                                     | INTACT          |            3 |
| NTPC       | Power                | 0.6%     | +14.67%        | N/A             | SELL        | Exit all 12 sh (~₹3,815)            | Trend exit: month-end close ₹335.35 < 10-month average ₹348.66. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| GUJPPL     | Infrastructure       | 0.5%     | +85.09%        | ₹133.52         | HOLD        | Hold                                | Consolidation hold: Price ₹158.03 moving sideways between 50 DMA (₹166.55) and 200 DMA (₹154.12); conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                  | INTACT          |            3 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting     | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| NIPNIT     | IT                   | 0.4%     | +12.14%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +12.14%, position weight 0.4%; conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                                | INTACT          |            4 |
| TATPOW     | Power                | 0.4%     | +13.78%        | N/A             | SELL        | Exit all 8 sh (~₹2,581)             | Trend exit: month-end close ₹323.05 < 10-month average ₹375.19. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.3%     | +74.16%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,150)            | Trend exit: month-end close ₹229.15 < 10-month average ₹233.73. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +9.37%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +9.37%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                 | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹290.45 vs 200-day average ₹273.05 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Banking**: 20.4%
* **Oil & Gas**: 19.8%
* **Commodities**: 8.4%
* **Power**: 8.1%
* **IT**: 7.0%
* **Defense**: 5.3%
* **Consumption**: 5.3%
* **Broad Market**: 5.3%
* **Insurance**: 5.1%
* **Financial Services**: 4.1%
* **Consumer Electronics**: 3.4%
* **Telecom**: 2.5%
* **Auto**: 2.4%
* **Pharma**: 1.6%
* **Infrastructure**: 1.3%
* **Financials (combined)**: 29.7%
### Risk Factor Groups Concentration

Portfolio exposure across macro risk buckets (Risk Cap: **25.0%**):

| Risk Group        | Exposure   | Cap   | Status    | Top Constituents                                                                        |
|:------------------|:-----------|:------|:----------|:----------------------------------------------------------------------------------------|
| Financials        | 29.7%      | 25.0% | ⚠️ BREACH | FEDBAN (2.5%), HDFBAN (17.6%), KOTAKBKETF (0.3%), JIOFIN (1.7%), TATCAP (2.4%), +1 more |
| Energy & Power    | 27.9%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.7%), SJVLIM (0.7%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 20.0%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.7%), HINPET (0.9%), PETLNG (0.7%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.4%       | 25.0% | OK        | ICIGOL (4.1%), ICIPSE (4.3%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.6%           | 18.13%             | +0.45% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 14.7%           | 15.02%             | +0.33% via ICINIF                        |
| WIPRO    | 6.5%            | 6.52%              | Direct only                              |
| BHAELE   | 5.3%            | 5.33%              | Direct only                              |
| TATGLO   | 5.3%            | 5.32%              | Direct only                              |
| LIC      | 5.1%            | 5.14%              | Direct only                              |
| ICIPSE   | 4.3%            | 4.32%              | Direct only                              |
| ICIGOL   | 4.1%            | 4.11%              | Direct only                              |
| JSWENE   | 4.1%            | 4.08%              | Direct only                              |
| ICINIF   | 3.9%            | 3.91%              | Direct only                              |
| LGELEC   | 3.4%            | 3.38%              | Direct only                              |
| FEDBAN   | 2.5%            | 2.55%              | +0.01% via KOTAKBKETF                    |
| IDECEL   | 2.5%            | 2.54%              | Direct only                              |
| TATCAP   | 2.4%            | 2.42%              | Direct only                              |
| ASHLEY   | 2.4%            | 2.36%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.3%** (Target: 50.0%, Gap: +44.7%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.7%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.9%     | ₹25,013 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,446  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,306  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 17.6%    | ₹112,411 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 14.7%    | ₹93,860  | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.2%     | ₹7,927   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,815   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.5%     | ₹41,657  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 5.1%     | ₹32,840  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.4%     | ₹21,576  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.5%     | ₹16,224  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.4%     | ₹15,447  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.4%     | ₹15,052  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.7%     | ₹11,140  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,465   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.7%     | ₹4,725   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,758   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,581   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹1,955   | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.3%     | ₹34,080  | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.3%     | ₹34,023  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.3%     | ₹27,599  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.1%     | ₹26,055  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹10,912  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.7%     | ₹10,694  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.9%     | ₹5,500   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.8%     | ₹4,866   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.7%     | ₹4,276   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.7%     | ₹4,240   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,161   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.1%     | ₹26,253  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.5%     | ₹16,245  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.3%     | ₹2,150   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹1,955)  |
| SEQSCI     | Pharma         | 0.3%     |            2 | Exit all 10 sh (~₹2,150)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,581)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,758)  |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,161)  |
| NHPC       | Power          | 0.7%     |            3 | Exit all 55 sh (~₹4,240)  |
| SJVLIM     | Power          | 0.7%     |            3 | Exit all 67 sh (~₹4,276)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,306)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,446) |
| PETLNG     | Oil & Gas      | 0.7%     |            4 | Exit all 14 sh (~₹4,725)  |
| ENGIND     | Infrastructure | 0.8%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.9%     |            3 | Exit all 14 sh (~₹5,500)  |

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
| Total Unrealised LTCG (> 365 days)    | ₹44,158.37  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹44,158.37  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹6,329.60   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹147,859**, Tax savings potential: **₹20,929**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹864.70  | ₹1455.47   | ₹32,492             | LTCG      | ₹4,062                |
| RELIND   |       62 | ₹1235.00 | ₹1707.69   | ₹29,307             | LTCG/STCG | ₹3,817                |
| LIC      |       45 | ₹410.50  | ₹895.05    | ₹21,805             | LTCG      | ₹2,726                |
| ICIPSE   |      193 | ₹143.00  | ₹250.36    | ₹20,720             | STCG      | ₹4,144                |
| WIPRO    |      170 | ₹189.35  | ₹304.31    | ₹19,543             | LTCG/STCG | ₹2,544                |
| ICIGOL   |      250 | ₹105.01  | ₹138.24    | ₹8,307              | STCG      | ₹1,661                |
| JSWENE   |       28 | ₹482.50  | ₹668.00    | ₹5,194              | LTCG      | ₹649                  |
| JIOFIN   |       28 | ₹201.78  | ₹344.38    | ₹3,993              | LTCG      | ₹499                  |
| ASHLEY   |       43 | ₹142.00  | ₹212.38    | ₹3,026              | LTCG      | ₹378                  |
| SJVLIM   |       67 | ₹63.82   | ₹86.95     | ₹1,550              | LTCG      | ₹194                  |

*Showing top 10 of 17 loss-harvest candidates.*


