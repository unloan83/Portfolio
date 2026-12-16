# Orchestrated Multi-Agent Portfolio Audit - 2026-12-16

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-12-16
* **Portfolio XIRR**: **-4.96%** (Current Traded Positions Value: ₹499,245)
* **Benchmark XIRR**: **8.12%** (Simulated Benchmark Value: ₹688,668)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| KOTAKBKETF |         30 |           30 | ₹1,981          | 33.94%  | Full                 |
| FEDBAN     |         48 |           48 | ₹16,718         | 30.76%  | Full                 |
| NIPNIT     |         76 |           76 | ₹2,803          | 28.74%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹17,040         | 25.30%  | Full                 |
| ICINIF     |         86 |           86 | ₹25,235         | 17.25%  | Full                 |
| BHAELE     |         80 |           48 | ₹20,482         | 16.42%  | Partial (48/80 sh)   |
| GAIL       |         61 |           61 | ₹11,359         | 16.00%  | Full                 |
| GUJPPL     |         20 |           20 | ₹3,247          | 15.53%  | Full                 |
| ENGIND     |         21 |           21 | ₹4,866          | 14.96%  | Full                 |
| SEQSCI     |         10 |           10 | ₹2,302          | 14.92%  | Full                 |
| NHPC       |         55 |           55 | ₹4,197          | 9.52%   | Full                 |
| DRREDD     |          6 |            6 | ₹8,241          | 8.73%   | Full                 |
| TATGLO     |         30 |           30 | ₹34,449         | 7.61%   | Full                 |
| HDF250     |         24 |           24 | ₹4,351          | 6.28%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,606          | 4.99%   | Full                 |
| NTPC       |         12 |           12 | ₹3,815          | 4.93%   | Full                 |
| HINPET     |         14 |           14 | ₹5,502          | 3.34%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,640          | 3.01%   | Full                 |
| MIR150     |        194 |          194 | ₹4,520          | 0.96%   | Full                 |
| JSWENE     |         54 |           54 | ₹26,733         | -0.61%  | Full                 |
| GUJGA      |          7 |            7 | ₹2,808          | -7.29%  | Full                 |
| ONGC       |         39 |           39 | ₹8,496          | -7.61%  | Full                 |
| ASHLEY     |        106 |           53 | ₹7,957          | -8.71%  | Partial (53/106 sh)  |
| HDFBAN     |        130 |           75 | ₹65,505         | -8.75%  | Partial (75/130 sh)  |
| RELIND     |         76 |           74 | ₹93,410         | -8.92%  | Partial (74/76 sh)   |
| SJVLIM     |         67 |           67 | ₹3,617          | -14.53% | Full                 |
| JIOFIN     |         53 |           28 | ₹5,951          | -17.77% | Partial (28/53 sh)   |
| WIPRO      |        220 |          170 | ₹32,638         | -17.87% | Partial (170/220 sh) |
| ICIGOL     |        250 |          250 | ₹26,745         | -27.98% | Full                 |
| LIC        |         80 |           45 | ₹18,702         | -47.59% | Partial (45/80 sh)   |
| ICIPSE     |        193 |          193 | ₹28,327         | -49.33% | Full                 |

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
| HDFBAN     | Banking              | 17.5%    | +18.67%        | N/A             | TRIM        | Trim 71 sh (~₹62,011) → 7.9% weight | Position cap breach: Weight 17.5% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 14.8%    | +8.94%         | N/A             | TRIM        | Trim 35 sh (~₹44,181) → 8.0% weight | Position cap breach: Weight 14.8% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| WIPRO      | IT                   | 6.5%     | -18.79%        | N/A             | SELL        | Exit all 220 sh (~₹42,238)          | Thesis invalidated: Price ₹191.99 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| TATGLO     | Consumption          | 5.3%     | +43.43%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1148.30 moving sideways between 50 DMA (₹1061.33) and 200 DMA (₹1085.38); conviction (3/5) thesis INTACT above invalidation (₹736.57).                                                                                              | INTACT          |            3 |
| BHAELE     | Defense              | 5.2%     | +170.35%       | ₹330.97         | HOLD        | Hold                                | Consolidation hold: Price ₹426.70 moving sideways between 50 DMA (₹394.10) and 200 DMA (₹411.70); conviction (3/5) thesis INTACT above invalidation (₹145.20).                                                                                                 | INTACT          |            3 |
| LIC        | Insurance            | 5.1%     | -53.72%        | N/A             | SELL        | Exit all 80 sh (~₹33,248)           | Thesis invalidated: Price ₹415.60 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| ICIPSE     | Commodities          | 4.4%     | -41.59%        | N/A             | SELL        | Exit all 193 sh (~₹28,327)          | Thesis invalidated: Price ₹146.77 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ICIGOL     | Commodities          | 4.1%     | -22.89%        | N/A             | SELL        | Exit all 250 sh (~₹26,745)          | Thesis invalidated: Price ₹106.98 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| JSWENE     | Power                | 4.1%     | -2.68%         | N/A             | SELL        | Exit all 54 sh (~₹26,733)           | Trend exit: month-end close ₹478.20 < 10-month average ₹523.98. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICINIF     | Broad Market         | 3.9%     | +8.24%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.5%     | +54.65%        | ₹1285.20        | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| IDECEL     | Telecom              | 2.6%     | +53.72%        | ₹11.05          | SELL        | Exit all 1500 sh (~₹17,040)         | Trend exit: month-end close ₹11.64 < 10-month average ₹12.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| FEDBAN     | Banking              | 2.6%     | +132.37%       | ₹264.63         | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +132.37%, position weight 2.6%; conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                              | INTACT          |            4 |
| ASHLEY     | Auto                 | 2.4%     | +51.69%        | ₹147.37         | SELL        | Exit all 106 sh (~₹15,915)          | Trend exit: month-end close ₹152.22 < 10-month average ₹161.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| TATCAP     | Financial Services   | 2.4%     | +2.91%         | N/A             | HOLD        | Hold                                | Pullback hold: Price ₹335.50 < 200 DMA (₹336.85) with return +2.91%; thesis remains INTACT above invalidation (₹286.88).                                                                                                                                       | INTACT          |            4 |
| GAIL       | Oil & Gas            | 1.7%     | +19.72%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +19.72%, position weight 1.7%; conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                               | INTACT          |            4 |
| JIOFIN     | Financial Services   | 1.7%     | -8.45%         | N/A             | SELL        | Exit all 53 sh (~₹11,265)           | Thesis invalidated: Price ₹212.55 <= invalidation price ₹213.61.                                                                                                                                                                                               | INVALIDATED     |            3 |
| NTPGRE     | Power                | 1.7%     | -25.74%        | N/A             | SELL        | Exit all 138 sh (~₹11,068)          | Thesis invalidated: Price ₹80.20 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.3%     | -10.54%        | N/A             | SELL        | Exit all 39 sh (~₹8,496)            | Trend exit: month-end close ₹223.40 < 10-month average ₹242.76. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.3%     | +15.65%        | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.8%     | +5.64%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +5.64%, position weight 0.8%; conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                                | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.7%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting     | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.7%     | +5.01%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +5.01%, position weight 0.7%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | +0.47%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹23.30 moving sideways between 50 DMA (₹22.63) and 200 DMA (₹22.75); conviction (4/5) thesis INTACT above invalidation (₹20.41).                                                                                                     | INTACT          |            4 |
| HDF250     | Broad Market         | 0.7%     | +2.95%         | N/A             | ACCUMULATE  | ACCUMULATE (next monthly review)    | Accumulation channel intact; scheduled for next monthly review.                                                                                                                                                                                                | INTACT          |            4 |
| NHPC       | Power                | 0.6%     | +30.62%        | N/A             | HOLD        | Hold                                | Pullback hold: Price ₹76.31 < 200 DMA (₹76.92) with return +30.62%; thesis remains INTACT above invalidation (₹53.75).                                                                                                                                         | INTACT          |            3 |
| NTPC       | Power                | 0.6%     | +14.69%        | N/A             | SELL        | Exit all 12 sh (~₹3,815)            | Trend exit: month-end close ₹335.35 < 10-month average ₹348.66. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| SJVLIM     | Power                | 0.6%     | -38.36%        | N/A             | SELL        | Exit all 67 sh (~₹3,617)            | Thesis invalidated: Price ₹53.99 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| GUJPPL     | Infrastructure       | 0.5%     | +90.14%        | ₹133.52         | HOLD        | Hold                                | Consolidation hold: Price ₹162.34 moving sideways between 50 DMA (₹166.94) and 200 DMA (₹154.29); conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                  | INTACT          |            3 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting     | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| NIPNIT     | IT                   | 0.4%     | +13.97%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +13.97%, position weight 0.4%; conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                                | INTACT          |            4 |
| TATPOW     | Power                | 0.4%     | +14.90%        | N/A             | SELL        | Exit all 8 sh (~₹2,606)             | Trend exit: month-end close ₹323.05 < 10-month average ₹375.19. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.4%     | +86.50%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,302)            | Trend exit: month-end close ₹229.15 < 10-month average ₹233.73. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +10.84%        | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +10.84%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹294.16 vs 200-day average ₹273.00 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Banking**: 20.3%
* **Oil & Gas**: 19.8%
* **Commodities**: 8.5%
* **Power**: 8.0%
* **IT**: 6.9%
* **Consumption**: 5.3%
* **Defense**: 5.2%
* **Broad Market**: 5.2%
* **Insurance**: 5.1%
* **Financial Services**: 4.1%
* **Consumer Electronics**: 3.5%
* **Telecom**: 2.6%
* **Auto**: 2.4%
* **Pharma**: 1.6%
* **Infrastructure**: 1.2%
* **Financials (combined)**: 29.6%
### Risk Factor Groups Concentration

Portfolio exposure across macro risk buckets (Risk Cap: **25.0%**):

| Risk Group        | Exposure   | Cap   | Status    | Top Constituents                                                                        |
|:------------------|:-----------|:------|:----------|:----------------------------------------------------------------------------------------|
| Financials        | 29.6%      | 25.0% | ⚠️ BREACH | FEDBAN (2.6%), HDFBAN (17.5%), KOTAKBKETF (0.3%), JIOFIN (1.7%), TATCAP (2.4%), +1 more |
| Energy & Power    | 27.8%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.6%), SJVLIM (0.6%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.6%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.7%), HINPET (0.8%), PETLNG (0.7%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.5%       | 25.0% | OK        | ICIGOL (4.1%), ICIPSE (4.4%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.5%           | 17.99%             | +0.45% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 14.8%           | 15.08%             | +0.33% via ICINIF                        |
| WIPRO    | 6.5%            | 6.50%              | Direct only                              |
| TATGLO   | 5.3%            | 5.30%              | Direct only                              |
| BHAELE   | 5.2%            | 5.25%              | Direct only                              |
| LIC      | 5.1%            | 5.11%              | Direct only                              |
| ICIPSE   | 4.4%            | 4.36%              | Direct only                              |
| ICIGOL   | 4.1%            | 4.11%              | Direct only                              |
| JSWENE   | 4.1%            | 4.11%              | Direct only                              |
| ICINIF   | 3.9%            | 3.88%              | Direct only                              |
| LGELEC   | 3.5%            | 3.52%              | Direct only                              |
| IDECEL   | 2.6%            | 2.62%              | Direct only                              |
| FEDBAN   | 2.6%            | 2.58%              | +0.01% via KOTAKBKETF                    |
| ASHLEY   | 2.4%            | 2.45%              | Direct only                              |
| TATCAP   | 2.4%            | 2.37%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.2%** (Target: 50.0%, Gap: +44.8%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.8%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.9%     | ₹25,235 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,520  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,351  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 17.5%    | ₹113,542 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 14.8%    | ₹95,935  | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.3%     | ₹8,241   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,815   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.5%     | ₹42,238  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 5.1%     | ₹33,248  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.5%     | ₹22,919  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.6%     | ₹16,718  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.4%     | ₹15,915  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.4%     | ₹15,433  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.7%     | ₹11,359  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,496   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.7%     | ₹4,640   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,803   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,606   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹1,981   | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.3%     | ₹34,449  | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.2%     | ₹34,136  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.4%     | ₹28,327  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.1%     | ₹26,733  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.7%     | ₹11,265  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹11,068  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.8%     | ₹5,502   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.7%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.6%     | ₹4,197   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.6%     | ₹3,617   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,247   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.1%     | ₹26,745  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.6%     | ₹17,040  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.4%     | ₹2,302   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹1,981)  |
| SEQSCI     | Pharma         | 0.4%     |            2 | Exit all 10 sh (~₹2,302)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,606)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,803)  |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,247)  |
| SJVLIM     | Power          | 0.6%     |            3 | Exit all 67 sh (~₹3,617)  |
| NHPC       | Power          | 0.6%     |            3 | Exit all 55 sh (~₹4,197)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,351)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,520) |
| PETLNG     | Oil & Gas      | 0.7%     |            4 | Exit all 14 sh (~₹4,640)  |
| ENGIND     | Infrastructure | 0.7%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.8%     |            3 | Exit all 14 sh (~₹5,502)  |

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
| Total Unrealised LTCG (> 365 days)    | ₹47,165.20  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹47,165.20  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹6,997.91   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹143,347**, Tax savings potential: **₹20,200**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹873.40  | ₹1455.47   | ₹32,014             | LTCG      | ₹4,002                |
| RELIND   |       62 | ₹1262.30 | ₹1707.69   | ₹27,614             | LTCG/STCG | ₹3,554                |
| LIC      |       45 | ₹415.60  | ₹895.05    | ₹21,575             | LTCG      | ₹2,697                |
| ICIPSE   |      193 | ₹146.77  | ₹250.36    | ₹19,992             | STCG      | ₹3,998                |
| WIPRO    |      170 | ₹191.99  | ₹304.31    | ₹19,095             | LTCG/STCG | ₹2,464                |
| ICIGOL   |      250 | ₹106.98  | ₹138.24    | ₹7,815              | STCG      | ₹1,563                |
| JSWENE   |       28 | ₹495.05  | ₹668.00    | ₹4,843              | LTCG      | ₹605                  |
| JIOFIN   |       28 | ₹212.55  | ₹344.38    | ₹3,691              | LTCG      | ₹461                  |
| ASHLEY   |       41 | ₹150.14  | ₹215.55    | ₹2,682              | LTCG      | ₹335                  |
| SJVLIM   |       67 | ₹53.99   | ₹86.95     | ₹2,208              | LTCG      | ₹276                  |

*Showing top 10 of 17 loss-harvest candidates.*


