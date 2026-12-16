# Orchestrated Multi-Agent Portfolio Audit - 2026-12-16

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-12-16
* **Portfolio XIRR**: **-4.80%** (Current Traded Positions Value: ₹501,190)
* **Benchmark XIRR**: **8.35%** (Simulated Benchmark Value: ₹692,612)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| KOTAKBKETF |         30 |           30 | ₹1,999          | 37.42%  | Full                 |
| NIPNIT     |         76 |           76 | ₹2,871          | 34.86%  | Full                 |
| FEDBAN     |         48 |           48 | ₹16,812         | 30.98%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹17,250         | 26.21%  | Full                 |
| ICINIF     |         86 |           86 | ₹25,235         | 17.25%  | Full                 |
| BHAELE     |         80 |           48 | ₹20,491         | 16.44%  | Partial (48/80 sh)   |
| GAIL       |         61 |           61 | ₹11,386         | 16.21%  | Full                 |
| GUJPPL     |         20 |           20 | ₹3,251          | 15.56%  | Full                 |
| SEQSCI     |         10 |           10 | ₹2,336          | 15.29%  | Full                 |
| ENGIND     |         21 |           21 | ₹4,866          | 14.96%  | Full                 |
| NHPC       |         55 |           55 | ₹4,222          | 9.74%   | Full                 |
| DRREDD     |          6 |            6 | ₹8,236          | 8.69%   | Full                 |
| TATGLO     |         30 |           30 | ₹34,317         | 7.52%   | Full                 |
| HDF250     |         24 |           24 | ₹4,362          | 6.87%   | Full                 |
| NTPC       |         12 |           12 | ₹3,828          | 5.04%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,598          | 4.89%   | Full                 |
| HINPET     |         14 |           14 | ₹5,522          | 3.54%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,633          | 2.92%   | Full                 |
| MIR150     |        194 |          194 | ₹4,532          | 1.51%   | Full                 |
| JSWENE     |         54 |           54 | ₹26,757         | -0.58%  | Full                 |
| GUJGA      |          7 |            7 | ₹2,808          | -7.29%  | Full                 |
| ONGC       |         39 |           39 | ₹8,502          | -7.56%  | Full                 |
| ASHLEY     |        106 |           53 | ₹8,046          | -8.36%  | Partial (53/106 sh)  |
| RELIND     |         76 |           74 | ₹94,054         | -8.67%  | Partial (74/76 sh)   |
| HDFBAN     |        130 |           75 | ₹65,565         | -8.73%  | Partial (75/130 sh)  |
| SJVLIM     |         67 |           67 | ₹3,698          | -13.90% | Full                 |
| WIPRO      |        220 |          170 | ₹33,012         | -17.40% | Partial (170/220 sh) |
| JIOFIN     |         53 |           28 | ₹5,949          | -17.79% | Partial (28/53 sh)   |
| ICIGOL     |        250 |          250 | ₹26,812         | -27.75% | Full                 |
| LIC        |         80 |           45 | ₹18,731         | -47.53% | Partial (45/80 sh)   |
| ICIPSE     |        193 |          193 | ₹28,508         | -48.92% | Full                 |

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
| HDFBAN     | Banking              | 17.4%    | +18.78%        | N/A             | TRIM        | Trim 71 sh (~₹62,068) → 7.9% weight | Position cap breach: Weight 17.4% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 14.8%    | +9.69%         | N/A             | TRIM        | Trim 35 sh (~₹44,485) → 8.0% weight | Position cap breach: Weight 14.8% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| WIPRO      | IT                   | 6.5%     | -17.86%        | N/A             | SELL        | Exit all 220 sh (~₹42,722)          | Thesis invalidated: Price ₹194.19 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| TATGLO     | Consumption          | 5.3%     | +42.88%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1143.90 moving sideways between 50 DMA (₹1057.35) and 200 DMA (₹1085.39); conviction (3/5) thesis INTACT above invalidation (₹736.57).                                                                                              | INTACT          |            3 |
| BHAELE     | Defense              | 5.2%     | +170.48%       | ₹330.97         | HOLD        | Hold                                | Consolidation hold: Price ₹426.90 moving sideways between 50 DMA (₹393.23) and 200 DMA (₹411.76); conviction (3/5) thesis INTACT above invalidation (₹145.20).                                                                                                 | INTACT          |            3 |
| LIC        | Insurance            | 5.1%     | -53.65%        | N/A             | SELL        | Exit all 80 sh (~₹33,300)           | Thesis invalidated: Price ₹416.25 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| ICIPSE     | Commodities          | 4.4%     | -41.21%        | N/A             | SELL        | Exit all 193 sh (~₹28,508)          | Thesis invalidated: Price ₹147.71 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ICIGOL     | Commodities          | 4.1%     | -22.70%        | N/A             | SELL        | Exit all 250 sh (~₹26,812)          | Thesis invalidated: Price ₹107.25 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| JSWENE     | Power                | 4.1%     | -2.59%         | N/A             | SELL        | Exit all 54 sh (~₹26,757)           | Trend exit: month-end close ₹478.20 < 10-month average ₹523.98. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICINIF     | Broad Market         | 3.9%     | +8.24%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.5%     | +53.97%        | ₹1285.20        | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| IDECEL     | Telecom              | 2.6%     | +55.62%        | ₹11.05          | SELL        | Exit all 1500 sh (~₹17,250)         | Trend exit: month-end close ₹11.64 < 10-month average ₹12.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| FEDBAN     | Banking              | 2.6%     | +133.67%       | ₹264.63         | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +133.67%, position weight 2.6%; conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                              | INTACT          |            4 |
| ASHLEY     | Auto                 | 2.5%     | +53.37%        | ₹147.37         | SELL        | Exit all 106 sh (~₹16,092)          | Trend exit: month-end close ₹152.22 < 10-month average ₹161.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| TATCAP     | Financial Services   | 2.4%     | +3.70%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹338.05 moving sideways between 50 DMA (₹332.58) and 200 DMA (₹336.90); conviction (4/5) thesis INTACT above invalidation (₹286.88).                                                                                                 | INTACT          |            4 |
| GAIL       | Oil & Gas            | 1.7%     | +19.99%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +19.99%, position weight 1.7%; conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                               | INTACT          |            4 |
| JIOFIN     | Financial Services   | 1.7%     | -8.50%         | N/A             | SELL        | Exit all 53 sh (~₹11,260)           | Thesis invalidated: Price ₹212.45 <= invalidation price ₹213.61.                                                                                                                                                                                               | INVALIDATED     |            3 |
| NTPGRE     | Power                | 1.7%     | -25.09%        | N/A             | SELL        | Exit all 138 sh (~₹11,164)          | Thesis invalidated: Price ₹80.90 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.3%     | -10.48%        | N/A             | SELL        | Exit all 39 sh (~₹8,502)            | Trend exit: month-end close ₹223.40 < 10-month average ₹242.76. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.3%     | +15.58%        | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.8%     | +6.03%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +6.03%, position weight 0.8%; conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                                | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.7%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting     | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.7%     | +4.85%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +4.85%, position weight 0.7%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | +0.73%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹23.36 moving sideways between 50 DMA (₹22.61) and 200 DMA (₹22.74); conviction (4/5) thesis INTACT above invalidation (₹20.41).                                                                                                     | INTACT          |            4 |
| HDF250     | Broad Market         | 0.7%     | +3.22%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| NHPC       | Power                | 0.6%     | +31.41%        | N/A             | HOLD        | Hold                                | Pullback hold: Price ₹76.77 < 200 DMA (₹76.91) with return +31.41%; thesis remains INTACT above invalidation (₹53.75).                                                                                                                                         | INTACT          |            3 |
| NTPC       | Power                | 0.6%     | +15.07%        | N/A             | SELL        | Exit all 12 sh (~₹3,828)            | Trend exit: month-end close ₹335.35 < 10-month average ₹348.66. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| SJVLIM     | Power                | 0.6%     | -36.98%        | N/A             | SELL        | Exit all 67 sh (~₹3,698)            | Thesis invalidated: Price ₹55.20 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| GUJPPL     | Infrastructure       | 0.5%     | +90.37%        | ₹133.52         | HOLD        | Hold                                | Consolidation hold: Price ₹162.54 moving sideways between 50 DMA (₹166.95) and 200 DMA (₹154.31); conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                  | INTACT          |            3 |
| NIPNIT     | IT                   | 0.4%     | +16.75%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +16.75%, position weight 0.4%; conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                                | INTACT          |            4 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting     | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| TATPOW     | Power                | 0.4%     | +14.55%        | N/A             | SELL        | Exit all 8 sh (~₹2,598)             | Trend exit: month-end close ₹323.05 < 10-month average ₹375.19. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.4%     | +89.25%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,336)            | Trend exit: month-end close ₹229.15 < 10-month average ₹233.73. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +11.85%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +11.85%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹294.88 vs 200-day average ₹272.97 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Banking**: 20.3%
* **Oil & Gas**: 19.8%
* **Commodities**: 8.5%
* **Power**: 8.0%
* **IT**: 7.0%
* **Consumption**: 5.3%
* **Defense**: 5.2%
* **Broad Market**: 5.2%
* **Insurance**: 5.1%
* **Financial Services**: 4.1%
* **Consumer Electronics**: 3.5%
* **Telecom**: 2.6%
* **Auto**: 2.5%
* **Pharma**: 1.6%
* **Infrastructure**: 1.2%
* **Financials (combined)**: 29.5%
### Risk Factor Groups Concentration

Portfolio exposure across macro risk buckets (Risk Cap: **25.0%**):

| Risk Group        | Exposure   | Cap   | Status    | Top Constituents                                                                        |
|:------------------|:-----------|:------|:----------|:----------------------------------------------------------------------------------------|
| Financials        | 29.5%      | 25.0% | ⚠️ BREACH | FEDBAN (2.6%), HDFBAN (17.4%), KOTAKBKETF (0.3%), JIOFIN (1.7%), TATCAP (2.4%), +1 more |
| Energy & Power    | 27.8%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.6%), SJVLIM (0.6%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.6%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.7%), HINPET (0.8%), PETLNG (0.7%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.5%       | 25.0% | OK        | ICIGOL (4.1%), ICIPSE (4.4%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.4%           | 17.95%             | +0.44% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 14.8%           | 15.13%             | +0.33% via ICINIF                        |
| WIPRO    | 6.5%            | 6.55%              | Direct only                              |
| TATGLO   | 5.3%            | 5.26%              | Direct only                              |
| BHAELE   | 5.2%            | 5.23%              | Direct only                              |
| LIC      | 5.1%            | 5.10%              | Direct only                              |
| ICIPSE   | 4.4%            | 4.37%              | Direct only                              |
| ICIGOL   | 4.1%            | 4.11%              | Direct only                              |
| JSWENE   | 4.1%            | 4.10%              | Direct only                              |
| ICINIF   | 3.9%            | 3.87%              | Direct only                              |
| LGELEC   | 3.5%            | 3.50%              | Direct only                              |
| IDECEL   | 2.6%            | 2.64%              | Direct only                              |
| FEDBAN   | 2.6%            | 2.58%              | +0.01% via KOTAKBKETF                    |
| ASHLEY   | 2.5%            | 2.47%              | Direct only                              |
| TATCAP   | 2.4%            | 2.38%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.2%** (Target: 50.0%, Gap: +44.8%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.8%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.9%     | ₹25,235 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,532  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,362  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 17.4%    | ₹113,646 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 14.8%    | ₹96,596  | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.3%     | ₹8,236   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,828   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.5%     | ₹42,722  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 5.1%     | ₹33,300  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.5%     | ₹22,819  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.6%     | ₹16,812  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.5%     | ₹16,092  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.4%     | ₹15,550  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.7%     | ₹11,386  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,502   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.7%     | ₹4,633   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,871   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,598   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹1,999   | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.3%     | ₹34,317  | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.2%     | ₹34,152  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.4%     | ₹28,508  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.1%     | ₹26,757  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.7%     | ₹11,260  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹11,164  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.8%     | ₹5,522   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.7%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.6%     | ₹4,222   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.6%     | ₹3,698   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,251   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.1%     | ₹26,812  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.6%     | ₹17,250  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.4%     | ₹2,336   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹1,999)  |
| SEQSCI     | Pharma         | 0.4%     |            2 | Exit all 10 sh (~₹2,336)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,598)   |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,871)  |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,251)  |
| SJVLIM     | Power          | 0.6%     |            3 | Exit all 67 sh (~₹3,698)  |
| NHPC       | Power          | 0.6%     |            3 | Exit all 55 sh (~₹4,222)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,362)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,532) |
| PETLNG     | Oil & Gas      | 0.7%     |            4 | Exit all 14 sh (~₹4,633)  |
| ENGIND     | Infrastructure | 0.7%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.8%     |            3 | Exit all 14 sh (~₹5,522)  |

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
| Total Unrealised LTCG (> 365 days)    | ₹47,582.60  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹47,582.60  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹7,131.73   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹141,952**, Tax savings potential: **₹19,970**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹874.20  | ₹1455.47   | ₹31,970             | LTCG      | ₹3,996                |
| RELIND   |       57 | ₹1271.00 | ₹1746.39   | ₹27,097             | LTCG/STCG | ₹3,473                |
| LIC      |       45 | ₹416.25  | ₹895.05    | ₹21,546             | LTCG      | ₹2,693                |
| ICIPSE   |      193 | ₹147.71  | ₹250.36    | ₹19,811             | STCG      | ₹3,962                |
| WIPRO    |      170 | ₹194.19  | ₹304.31    | ₹18,721             | LTCG/STCG | ₹2,397                |
| ICIGOL   |      250 | ₹107.25  | ₹138.24    | ₹7,748              | STCG      | ₹1,550                |
| JSWENE   |       28 | ₹495.50  | ₹668.00    | ₹4,830              | LTCG      | ₹604                  |
| JIOFIN   |       28 | ₹212.45  | ₹344.38    | ₹3,694              | LTCG      | ₹462                  |
| ASHLEY   |       41 | ₹151.81  | ₹215.55    | ₹2,613              | LTCG      | ₹327                  |
| SJVLIM   |       67 | ₹55.20   | ₹86.95     | ₹2,127              | LTCG      | ₹266                  |

*Showing top 10 of 17 loss-harvest candidates.*


