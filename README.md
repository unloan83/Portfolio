# Orchestrated Multi-Agent Portfolio Audit - 2026-12-17

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-12-17
* **Portfolio XIRR**: **-5.15%** (Current Traded Positions Value: ₹496,849)
* **Benchmark XIRR**: **7.92%** (Simulated Benchmark Value: ₹685,367)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| KOTAKBKETF |         30 |           30 | ₹1,978          | 33.13%  | Full                 |
| FEDBAN     |         48 |           48 | ₹16,608         | 30.47%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹16,740         | 23.96%  | Full                 |
| NIPNIT     |         76 |           76 | ₹2,741          | 23.21%  | Full                 |
| GAIL       |         61 |           61 | ₹11,408         | 16.35%  | Full                 |
| BHAELE     |         80 |           48 | ₹20,304         | 16.10%  | Partial (48/80 sh)   |
| ICINIF     |         86 |           86 | ₹25,088         | 15.79%  | Full                 |
| GUJPPL     |         20 |           20 | ₹3,255          | 15.58%  | Full                 |
| ENGIND     |         21 |           21 | ₹4,866          | 14.94%  | Full                 |
| SEQSCI     |         10 |           10 | ₹2,297          | 14.85%  | Full                 |
| DRREDD     |          6 |            6 | ₹8,371          | 9.65%   | Full                 |
| NHPC       |         55 |           55 | ₹4,200          | 9.54%   | Full                 |
| TATGLO     |         30 |           30 | ₹34,470         | 7.62%   | Full                 |
| HDF250     |         24 |           24 | ₹4,366          | 7.01%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,616          | 5.12%   | Full                 |
| NTPC       |         12 |           12 | ₹3,816          | 4.93%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,697          | 3.66%   | Full                 |
| HINPET     |         14 |           14 | ₹5,470          | 3.03%   | Full                 |
| MIR150     |        194 |          194 | ₹4,509          | 0.42%   | Full                 |
| JSWENE     |         54 |           54 | ₹26,730         | -0.61%  | Full                 |
| GUJGA      |          7 |            7 | ₹2,808          | -7.28%  | Full                 |
| ONGC       |         39 |           39 | ₹8,404          | -8.35%  | Full                 |
| HDFBAN     |        130 |           75 | ₹65,812         | -8.63%  | Partial (75/130 sh)  |
| ASHLEY     |        106 |           53 | ₹7,827          | -9.22%  | Partial (53/106 sh)  |
| RELIND     |         76 |           74 | ₹92,056         | -9.44%  | Partial (74/76 sh)   |
| SJVLIM     |         67 |           67 | ₹3,582          | -14.79% | Full                 |
| JIOFIN     |         53 |           28 | ₹5,914          | -17.97% | Partial (28/53 sh)   |
| WIPRO      |        220 |          170 | ₹31,909         | -18.77% | Partial (170/220 sh) |
| ICIGOL     |        250 |          250 | ₹26,750         | -27.88% | Full                 |
| LIC        |         80 |           45 | ₹18,625         | -47.70% | Partial (45/80 sh)   |
| ICIPSE     |        193 |          193 | ₹28,632         | -48.52% | Full                 |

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
| HDFBAN     | Banking              | 17.6%    | +19.22%        | N/A             | TRIM        | Trim 71 sh (~₹62,302) → 8.0% weight | Position cap breach: Weight 17.6% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 14.6%    | +7.36%         | N/A             | TRIM        | Trim 35 sh (~₹43,540) → 7.9% weight | Position cap breach: Weight 14.6% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| WIPRO      | IT                   | 6.4%     | -20.60%        | N/A             | SELL        | Exit all 220 sh (~₹41,294)          | Thesis invalidated: Price ₹187.70 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| TATGLO     | Consumption          | 5.3%     | +43.51%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1149.00 moving sideways between 50 DMA (₹1069.07) and 200 DMA (₹1085.32); conviction (3/5) thesis INTACT above invalidation (₹736.57).                                                                                              | INTACT          |            3 |
| BHAELE     | Defense              | 5.2%     | +168.01%       | ₹330.97         | HOLD        | Hold                                | Consolidation hold: Price ₹423.00 moving sideways between 50 DMA (₹394.79) and 200 DMA (₹411.61); conviction (3/5) thesis INTACT above invalidation (₹145.20).                                                                                                 | INTACT          |            3 |
| LIC        | Insurance            | 5.1%     | -53.91%        | N/A             | SELL        | Exit all 80 sh (~₹33,112)           | Thesis invalidated: Price ₹413.90 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| ICIPSE     | Commodities          | 4.4%     | -40.96%        | N/A             | SELL        | Exit all 193 sh (~₹28,632)          | Thesis invalidated: Price ₹148.35 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ICIGOL     | Commodities          | 4.1%     | -22.88%        | N/A             | SELL        | Exit all 250 sh (~₹26,750)          | Thesis invalidated: Price ₹107.00 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| JSWENE     | Power                | 4.1%     | -2.69%         | N/A             | SELL        | Exit all 54 sh (~₹26,730)           | Trend exit: month-end close ₹478.20 < 10-month average ₹523.98. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICINIF     | Broad Market         | 3.9%     | +7.61%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +7.61%, position weight 3.9%; conviction (4/5) thesis INTACT above invalidation (₹238.55).                                                                                                                | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.6%     | +55.96%        | ₹1285.20        | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| IDECEL     | Telecom              | 2.6%     | +51.01%        | ₹11.05          | SELL        | Exit all 1500 sh (~₹16,740)         | Trend exit: month-end close ₹11.64 < 10-month average ₹12.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| FEDBAN     | Banking              | 2.6%     | +130.84%       | ₹264.63         | HOLD        | Hold                                | Consolidation hold: Price ₹346.00 moving sideways between 50 DMA (₹347.84) and 200 DMA (₹322.20); conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                 | INTACT          |            4 |
| TATCAP     | Financial Services   | 2.4%     | +4.43%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹340.45 moving sideways between 50 DMA (₹333.38) and 200 DMA (₹336.87); conviction (4/5) thesis INTACT above invalidation (₹286.88).                                                                                                 | INTACT          |            4 |
| ASHLEY     | Auto                 | 2.4%     | +49.20%        | N/A             | SELL        | Exit all 106 sh (~₹15,654)          | Trend exit: month-end close ₹152.22 < 10-month average ₹161.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| GAIL       | Oil & Gas            | 1.8%     | +20.23%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +20.23%, position weight 1.8%; conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                               | INTACT          |            4 |
| JIOFIN     | Financial Services   | 1.7%     | -9.04%         | N/A             | SELL        | Exit all 53 sh (~₹11,194)           | Thesis invalidated: Price ₹211.20 <= invalidation price ₹213.61.                                                                                                                                                                                               | INVALIDATED     |            3 |
| NTPGRE     | Power                | 1.7%     | -25.61%        | N/A             | SELL        | Exit all 138 sh (~₹11,087)          | Thesis invalidated: Price ₹80.34 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.3%     | -11.51%        | N/A             | SELL        | Exit all 39 sh (~₹8,404)            | Trend exit: month-end close ₹223.40 < 10-month average ₹242.76. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.3%     | +17.47%        | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.8%     | +5.04%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +5.04%, position weight 0.8%; conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                                | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.8%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting     | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.7%     | +6.31%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +6.31%, position weight 0.7%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | +0.22%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹23.24 moving sideways between 50 DMA (₹22.65) and 200 DMA (₹22.75); conviction (4/5) thesis INTACT above invalidation (₹20.41).                                                                                                     | INTACT          |            4 |
| HDF250     | Broad Market         | 0.7%     | +3.31%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| NHPC       | Power                | 0.6%     | +30.71%        | N/A             | HOLD        | Hold                                | Pullback hold: Price ₹76.36 < 200 DMA (₹76.94) with return +30.71%; thesis remains INTACT above invalidation (₹53.75).                                                                                                                                         | INTACT          |            3 |
| NTPC       | Power                | 0.6%     | +14.71%        | N/A             | SELL        | Exit all 12 sh (~₹3,816)            | Trend exit: month-end close ₹335.35 < 10-month average ₹348.66. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| SJVLIM     | Power                | 0.6%     | -38.95%        | N/A             | SELL        | Exit all 67 sh (~₹3,582)            | Thesis invalidated: Price ₹53.47 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| GUJPPL     | Infrastructure       | 0.5%     | +90.64%        | ₹133.52         | HOLD        | Hold                                | Consolidation hold: Price ₹162.77 moving sideways between 50 DMA (₹166.90) and 200 DMA (₹154.25); conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                  | INTACT          |            3 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting     | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| NIPNIT     | IT                   | 0.4%     | +11.46%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +11.46%, position weight 0.4%; conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                                | INTACT          |            4 |
| TATPOW     | Power                | 0.4%     | +15.33%        | N/A             | SELL        | Exit all 8 sh (~₹2,616)             | Trend exit: month-end close ₹323.05 < 10-month average ₹375.19. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.4%     | +86.04%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,297)            | Trend exit: month-end close ₹229.15 < 10-month average ₹233.73. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +10.69%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +10.69%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹292.62 vs 200-day average ₹273.04 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Banking**: 20.5%
* **Oil & Gas**: 19.7%
* **Commodities**: 8.5%
* **Power**: 8.0%
* **IT**: 6.8%
* **Consumption**: 5.3%
* **Broad Market**: 5.2%
* **Defense**: 5.2%
* **Insurance**: 5.1%
* **Financial Services**: 4.1%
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
| Financials        | 29.7%      | 25.0% | ⚠️ BREACH | FEDBAN (2.6%), HDFBAN (17.6%), KOTAKBKETF (0.3%), JIOFIN (1.7%), TATCAP (2.4%), +1 more |
| Energy & Power    | 27.7%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.6%), SJVLIM (0.6%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.6%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.8%), HINPET (0.8%), PETLNG (0.7%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.5%       | 25.0% | OK        | ICIGOL (4.1%), ICIPSE (4.4%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.6%           | 18.14%             | +0.45% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 14.6%           | 14.92%             | +0.33% via ICINIF                        |
| WIPRO    | 6.4%            | 6.37%              | Direct only                              |
| TATGLO   | 5.3%            | 5.32%              | Direct only                              |
| BHAELE   | 5.2%            | 5.22%              | Direct only                              |
| LIC      | 5.1%            | 5.11%              | Direct only                              |
| ICIPSE   | 4.4%            | 4.42%              | Direct only                              |
| ICIGOL   | 4.1%            | 4.13%              | Direct only                              |
| JSWENE   | 4.1%            | 4.13%              | Direct only                              |
| ICINIF   | 3.9%            | 3.87%              | Direct only                              |
| LGELEC   | 3.6%            | 3.57%              | Direct only                              |
| IDECEL   | 2.6%            | 2.58%              | Direct only                              |
| FEDBAN   | 2.6%            | 2.57%              | +0.01% via KOTAKBKETF                    |
| TATCAP   | 2.4%            | 2.42%              | Direct only                              |
| ASHLEY   | 2.4%            | 2.42%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.2%** (Target: 50.0%, Gap: +44.8%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.8%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.9%     | ₹25,088 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,509  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,366  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 17.6%    | ₹114,075 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 14.6%    | ₹94,544  | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.3%     | ₹8,371   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,816   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.4%     | ₹41,294  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 5.1%     | ₹33,112  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.6%     | ₹23,114  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.6%     | ₹16,608  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.4%     | ₹15,661  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.4%     | ₹15,654  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.8%     | ₹11,408  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,404   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.7%     | ₹4,697   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,741   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,616   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹1,978   | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.3%     | ₹34,470  | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.2%     | ₹33,840  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.4%     | ₹28,632  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.1%     | ₹26,730  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.7%     | ₹11,194  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹11,087  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.8%     | ₹5,470   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.8%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.6%     | ₹4,200   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.6%     | ₹3,582   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,255   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.1%     | ₹26,750  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.6%     | ₹16,740  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.4%     | ₹2,297   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹1,978)  |
| SEQSCI     | Pharma         | 0.4%     |            2 | Exit all 10 sh (~₹2,297)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,616)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,741)  |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,255)  |
| SJVLIM     | Power          | 0.6%     |            3 | Exit all 67 sh (~₹3,582)  |
| NHPC       | Power          | 0.6%     |            3 | Exit all 55 sh (~₹4,200)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,366)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,509) |
| PETLNG     | Oil & Gas      | 0.7%     |            4 | Exit all 14 sh (~₹4,697)  |
| ENGIND     | Infrastructure | 0.8%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.8%     |            3 | Exit all 14 sh (~₹5,470)  |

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
| Total Unrealised LTCG (> 365 days)    | ₹46,523.04  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹46,523.04  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹6,905.48   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹145,007**, Tax savings potential: **₹20,459**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹877.50  | ₹1455.47   | ₹31,788             | LTCG      | ₹3,974                |
| RELIND   |       62 | ₹1244.00 | ₹1707.69   | ₹28,749             | LTCG/STCG | ₹3,730                |
| LIC      |       45 | ₹413.90  | ₹895.05    | ₹21,652             | LTCG      | ₹2,706                |
| WIPRO    |      170 | ₹187.70  | ₹304.31    | ₹19,824             | LTCG/STCG | ₹2,594                |
| ICIPSE   |      193 | ₹148.35  | ₹250.36    | ₹19,687             | STCG      | ₹3,937                |
| ICIGOL   |      250 | ₹107.00  | ₹138.24    | ₹7,810              | STCG      | ₹1,562                |
| JSWENE   |       28 | ₹495.00  | ₹668.00    | ₹4,844              | LTCG      | ₹605                  |
| JIOFIN   |       28 | ₹211.20  | ₹344.38    | ₹3,729              | LTCG      | ₹466                  |
| ASHLEY   |       41 | ₹147.68  | ₹215.55    | ₹2,783              | LTCG      | ₹348                  |
| SJVLIM   |       67 | ₹53.47   | ₹86.95     | ₹2,243              | LTCG      | ₹280                  |

*Showing top 10 of 17 loss-harvest candidates.*


