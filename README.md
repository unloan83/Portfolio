# Orchestrated Multi-Agent Portfolio Audit - 2026-12-18

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-12-18
* **Portfolio XIRR**: **-5.02%** (Current Traded Positions Value: ₹498,411)
* **Benchmark XIRR**: **8.14%** (Simulated Benchmark Value: ₹689,315)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| KOTAKBKETF |         30 |           30 | ₹1,993          | 35.61%  | Full                 |
| FEDBAN     |         48 |           48 | ₹16,459         | 30.08%  | Full                 |
| NIPNIT     |         76 |           76 | ₹2,766          | 25.24%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹16,665         | 23.59%  | Full                 |
| GAIL       |         61 |           61 | ₹11,553         | 17.46%  | Full                 |
| BHAELE     |         80 |           48 | ₹20,304         | 16.09%  | Partial (48/80 sh)   |
| GUJPPL     |         20 |           20 | ₹3,248          | 15.51%  | Full                 |
| ICINIF     |         86 |           86 | ₹25,013         | 15.02%  | Full                 |
| ENGIND     |         21 |           21 | ₹4,866          | 14.92%  | Full                 |
| SEQSCI     |         10 |           10 | ₹2,270          | 14.55%  | Full                 |
| NHPC       |         55 |           55 | ₹4,231          | 9.79%   | Full                 |
| DRREDD     |          6 |            6 | ₹8,290          | 9.06%   | Full                 |
| TATGLO     |         30 |           30 | ₹35,091         | 8.00%   | Full                 |
| HDF250     |         24 |           24 | ₹4,363          | 6.84%   | Full                 |
| NTPC       |         12 |           12 | ₹3,837          | 5.11%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,608          | 5.01%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,718          | 3.89%   | Full                 |
| HINPET     |         14 |           14 | ₹5,546          | 3.76%   | Full                 |
| MIR150     |        194 |          194 | ₹4,538          | 1.76%   | Full                 |
| JSWENE     |         54 |           54 | ₹26,978         | -0.30%  | Full                 |
| GUJGA      |          7 |            7 | ₹2,808          | -7.27%  | Full                 |
| ONGC       |         39 |           39 | ₹8,514          | -7.44%  | Full                 |
| HDFBAN     |        130 |           75 | ₹66,112         | -8.52%  | Partial (75/130 sh)  |
| RELIND     |         76 |           74 | ₹92,944         | -9.08%  | Partial (74/76 sh)   |
| ASHLEY     |        106 |           53 | ₹7,823          | -9.23%  | Partial (53/106 sh)  |
| SJVLIM     |         67 |           67 | ₹3,587          | -14.74% | Full                 |
| JIOFIN     |         53 |           28 | ₹5,886          | -18.10% | Partial (28/53 sh)   |
| WIPRO      |        220 |          170 | ₹32,048         | -18.57% | Partial (170/220 sh) |
| ICIGOL     |        250 |          250 | ₹26,552         | -28.48% | Full                 |
| LIC        |         80 |           45 | ₹18,549         | -47.80% | Partial (45/80 sh)   |
| ICIPSE     |        193 |          193 | ₹28,249         | -49.27% | Full                 |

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
| HDFBAN     | Banking              | 17.6%    | +19.77%        | N/A             | TRIM        | Trim 72 sh (~₹63,468) → 7.9% weight | Position cap breach: Weight 17.6% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 14.7%    | +8.40%         | N/A             | TRIM        | Trim 35 sh (~₹43,960) → 7.9% weight | Position cap breach: Weight 14.7% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| WIPRO      | IT                   | 6.4%     | -20.26%        | N/A             | SELL        | Exit all 220 sh (~₹41,474)          | Thesis invalidated: Price ₹188.52 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| TATGLO     | Consumption          | 5.4%     | +46.10%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1169.70 moving sideways between 50 DMA (₹1072.95) and 200 DMA (₹1085.33); conviction (3/5) thesis INTACT above invalidation (₹736.57).                                                                                              | INTACT          |            3 |
| BHAELE     | Defense              | 5.2%     | +168.01%       | ₹330.97         | HOLD        | Hold                                | Consolidation hold: Price ₹423.00 moving sideways between 50 DMA (₹395.51) and 200 DMA (₹411.56); conviction (3/5) thesis INTACT above invalidation (₹145.20).                                                                                                 | INTACT          |            3 |
| LIC        | Insurance            | 5.1%     | -54.10%        | N/A             | SELL        | Exit all 80 sh (~₹32,976)           | Thesis invalidated: Price ₹412.20 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| ICIPSE     | Commodities          | 4.3%     | -41.75%        | N/A             | SELL        | Exit all 193 sh (~₹28,249)          | Thesis invalidated: Price ₹146.37 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| JSWENE     | Power                | 4.2%     | -1.79%         | N/A             | SELL        | Exit all 54 sh (~₹26,978)           | Trend exit: month-end close ₹478.20 < 10-month average ₹523.98. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICIGOL     | Commodities          | 4.1%     | -23.45%        | N/A             | SELL        | Exit all 250 sh (~₹26,552)          | Thesis invalidated: Price ₹106.21 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| ICINIF     | Broad Market         | 3.9%     | +7.29%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +7.29%, position weight 3.9%; conviction (4/5) thesis INTACT above invalidation (₹238.55).                                                                                                                | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.6%     | +56.36%        | ₹1285.20        | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| IDECEL     | Telecom              | 2.6%     | +50.34%        | ₹11.05          | SELL        | Exit all 1500 sh (~₹16,665)         | Trend exit: month-end close ₹11.64 < 10-month average ₹12.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| FEDBAN     | Banking              | 2.5%     | +128.77%       | ₹264.63         | HOLD        | Hold                                | Consolidation hold: Price ₹342.90 moving sideways between 50 DMA (₹348.30) and 200 DMA (₹322.44); conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                 | INTACT          |            4 |
| TATCAP     | Financial Services   | 2.4%     | +4.60%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹341.00 moving sideways between 50 DMA (₹333.76) and 200 DMA (₹336.89); conviction (4/5) thesis INTACT above invalidation (₹286.88).                                                                                                 | INTACT          |            4 |
| ASHLEY     | Auto                 | 2.4%     | +49.12%        | N/A             | SELL        | Exit all 106 sh (~₹15,646)          | Trend exit: month-end close ₹152.22 < 10-month average ₹161.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| GAIL       | Oil & Gas            | 1.8%     | +21.76%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +21.76%, position weight 1.8%; conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                               | INTACT          |            4 |
| JIOFIN     | Financial Services   | 1.7%     | -9.45%         | N/A             | SELL        | Exit all 53 sh (~₹11,142)           | Thesis invalidated: Price ₹210.23 <= invalidation price ₹213.61.                                                                                                                                                                                               | INVALIDATED     |            3 |
| NTPGRE     | Power                | 1.7%     | -26.81%        | N/A             | SELL        | Exit all 138 sh (~₹10,909)          | Thesis invalidated: Price ₹79.05 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.3%     | -10.36%        | N/A             | SELL        | Exit all 39 sh (~₹8,514)            | Trend exit: month-end close ₹223.40 < 10-month average ₹242.76. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.3%     | +16.34%        | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.9%     | +6.49%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +6.49%, position weight 0.9%; conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                                | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.7%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting     | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.7%     | +6.78%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +6.78%, position weight 0.7%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | +0.86%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹23.39 moving sideways between 50 DMA (₹22.67) and 200 DMA (₹22.76); conviction (4/5) thesis INTACT above invalidation (₹20.41).                                                                                                     | INTACT          |            4 |
| HDF250     | Broad Market         | 0.7%     | +3.24%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| NHPC       | Power                | 0.7%     | +31.67%        | N/A             | HOLD        | Hold                                | Pullback hold: Price ₹76.92 < 200 DMA (₹76.95) with return +31.67%; thesis remains INTACT above invalidation (₹53.75).                                                                                                                                         | INTACT          |            3 |
| NTPC       | Power                | 0.6%     | +15.34%        | N/A             | SELL        | Exit all 12 sh (~₹3,837)            | Trend exit: month-end close ₹335.35 < 10-month average ₹348.66. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| SJVLIM     | Power                | 0.6%     | -38.89%        | N/A             | SELL        | Exit all 67 sh (~₹3,587)            | Thesis invalidated: Price ₹53.53 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| GUJPPL     | Infrastructure       | 0.5%     | +90.19%        | ₹133.52         | HOLD        | Hold                                | Consolidation hold: Price ₹162.38 moving sideways between 50 DMA (₹166.84) and 200 DMA (₹154.23); conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                  | INTACT          |            3 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting     | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| NIPNIT     | IT                   | 0.4%     | +12.48%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +12.48%, position weight 0.4%; conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                                | INTACT          |            4 |
| TATPOW     | Power                | 0.4%     | +14.97%        | N/A             | SELL        | Exit all 8 sh (~₹2,608)             | Trend exit: month-end close ₹323.05 < 10-month average ₹375.19. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.3%     | +83.88%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,270)            | Trend exit: month-end close ₹229.15 < 10-month average ₹233.73. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +11.52%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +11.52%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹294.40 vs 200-day average ₹273.07 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Banking**: 20.5%
* **Oil & Gas**: 19.8%
* **Commodities**: 8.4%
* **Power**: 8.0%
* **IT**: 6.8%
* **Consumption**: 5.4%
* **Broad Market**: 5.2%
* **Defense**: 5.2%
* **Insurance**: 5.1%
* **Financial Services**: 4.1%
* **Consumer Electronics**: 3.6%
* **Telecom**: 2.6%
* **Auto**: 2.4%
* **Pharma**: 1.6%
* **Infrastructure**: 1.2%
* **Financials (combined)**: 29.7%
### Risk Factor Groups Concentration

Portfolio exposure across macro risk buckets (Risk Cap: **25.0%**):

| Risk Group        | Exposure   | Cap   | Status    | Top Constituents                                                                        |
|:------------------|:-----------|:------|:----------|:----------------------------------------------------------------------------------------|
| Financials        | 29.7%      | 25.0% | ⚠️ BREACH | FEDBAN (2.5%), HDFBAN (17.6%), KOTAKBKETF (0.3%), JIOFIN (1.7%), TATCAP (2.4%), +1 more |
| Energy & Power    | 27.8%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.7%), SJVLIM (0.6%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.6%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.8%), HINPET (0.9%), PETLNG (0.7%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.4%       | 25.0% | OK        | ICIGOL (4.1%), ICIPSE (4.3%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.6%           | 18.17%             | +0.44% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 14.7%           | 15.02%             | +0.33% via ICINIF                        |
| WIPRO    | 6.4%            | 6.38%              | Direct only                              |
| TATGLO   | 5.4%            | 5.40%              | Direct only                              |
| BHAELE   | 5.2%            | 5.21%              | Direct only                              |
| LIC      | 5.1%            | 5.08%              | Direct only                              |
| ICIPSE   | 4.3%            | 4.35%              | Direct only                              |
| JSWENE   | 4.2%            | 4.15%              | Direct only                              |
| ICIGOL   | 4.1%            | 4.09%              | Direct only                              |
| ICINIF   | 3.9%            | 3.85%              | Direct only                              |
| LGELEC   | 3.6%            | 3.57%              | Direct only                              |
| IDECEL   | 2.6%            | 2.57%              | Direct only                              |
| FEDBAN   | 2.5%            | 2.54%              | +0.01% via KOTAKBKETF                    |
| TATCAP   | 2.4%            | 2.41%              | Direct only                              |
| ASHLEY   | 2.4%            | 2.41%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.2%** (Target: 50.0%, Gap: +44.8%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.8%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.9%     | ₹25,013 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,538  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,363  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 17.6%    | ₹114,595 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 14.7%    | ₹95,456  | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.3%     | ₹8,290   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,837   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.4%     | ₹41,474  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 5.1%     | ₹32,976  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.6%     | ₹23,172  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.5%     | ₹16,459  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.4%     | ₹15,686  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.4%     | ₹15,646  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.8%     | ₹11,553  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,514   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.7%     | ₹4,718   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,766   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,608   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹1,993   | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.4%     | ₹35,091  | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.2%     | ₹33,840  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.3%     | ₹28,249  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.2%     | ₹26,978  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.7%     | ₹11,142  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹10,909  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.9%     | ₹5,546   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.7%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.7%     | ₹4,231   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.6%     | ₹3,587   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,248   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.1%     | ₹26,552  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.6%     | ₹16,665  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.3%     | ₹2,270   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹1,993)  |
| SEQSCI     | Pharma         | 0.3%     |            2 | Exit all 10 sh (~₹2,270)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,608)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,766)  |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,248)  |
| SJVLIM     | Power          | 0.6%     |            3 | Exit all 67 sh (~₹3,587)  |
| NHPC       | Power          | 0.7%     |            3 | Exit all 55 sh (~₹4,231)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,363)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,538) |
| PETLNG     | Oil & Gas      | 0.7%     |            4 | Exit all 14 sh (~₹4,718)  |
| ENGIND     | Infrastructure | 0.7%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.9%     |            3 | Exit all 14 sh (~₹5,546)  |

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
| Total Unrealised LTCG (> 365 days)    | ₹47,217.63  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹47,217.63  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹7,058.96   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹144,294**, Tax savings potential: **₹20,380**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹881.50  | ₹1455.47   | ₹31,568             | LTCG      | ₹3,946                |
| RELIND   |       62 | ₹1256.00 | ₹1707.69   | ₹28,005             | LTCG/STCG | ₹3,615                |
| LIC      |       45 | ₹412.20  | ₹895.05    | ₹21,728             | LTCG      | ₹2,716                |
| ICIPSE   |      193 | ₹146.37  | ₹250.36    | ₹20,069             | STCG      | ₹4,014                |
| WIPRO    |      170 | ₹188.52  | ₹304.31    | ₹19,685             | LTCG/STCG | ₹2,569                |
| ICIGOL   |      250 | ₹106.21  | ₹138.24    | ₹8,008              | STCG      | ₹1,602                |
| JSWENE   |       28 | ₹499.60  | ₹668.00    | ₹4,715              | LTCG      | ₹589                  |
| JIOFIN   |       28 | ₹210.23  | ₹344.38    | ₹3,756              | LTCG      | ₹470                  |
| ASHLEY   |       41 | ₹147.60  | ₹215.55    | ₹2,786              | LTCG      | ₹348                  |
| SJVLIM   |       67 | ₹53.53   | ₹86.95     | ₹2,239              | LTCG      | ₹280                  |

*Showing top 10 of 17 loss-harvest candidates.*


