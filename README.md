# Orchestrated Multi-Agent Portfolio Audit - 2027-01-01

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2027-01-01
* **Portfolio XIRR**: **-6.21%** (Current Traded Positions Value: ₹483,126)
* **Benchmark XIRR**: **7.20%** (Simulated Benchmark Value: ₹675,091)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| FEDBAN     |         48 |           48 | ₹16,378         | 29.50%  | Full                 |
| KOTAKBKETF |         30 |           30 | ₹1,960          | 26.25%  | Full                 |
| NIPNIT     |         76 |           76 | ₹2,703          | 18.37%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹15,045         | 15.98%  | Full                 |
| GUJPPL     |         20 |           20 | ₹3,201          | 15.00%  | Full                 |
| ENGIND     |         21 |           21 | ₹4,866          | 14.61%  | Full                 |
| BHAELE     |         80 |           48 | ₹19,428         | 14.38%  | Partial (48/80 sh)   |
| SEQSCI     |         10 |           10 | ₹2,213          | 13.79%  | Full                 |
| GAIL       |         61 |           61 | ₹10,919         | 12.01%  | Full                 |
| ICINIF     |         86 |           86 | ₹24,662         | 10.95%  | Full                 |
| NHPC       |         55 |           55 | ₹4,220          | 9.57%   | Full                 |
| TATGLO     |         30 |           30 | ₹32,643         | 6.40%   | Full                 |
| DRREDD     |          6 |            6 | ₹7,883          | 5.97%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,598          | 4.81%   | Full                 |
| NTPC       |         12 |           12 | ₹3,791          | 4.64%   | Full                 |
| HINPET     |         14 |           14 | ₹5,418          | 2.46%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,588          | 2.35%   | Full                 |
| HDF250     |         24 |           24 | ₹4,269          | 1.96%   | Full                 |
| JSWENE     |         54 |           54 | ₹26,220         | -1.24%  | Full                 |
| MIR150     |        194 |          194 | ₹4,427          | -3.07%  | Full                 |
| GUJGA      |          7 |            7 | ₹2,808          | -7.13%  | Full                 |
| ONGC       |         39 |           39 | ₹8,449          | -7.75%  | Full                 |
| HDFBAN     |        130 |           75 | ₹63,188         | -9.48%  | Partial (75/130 sh)  |
| RELIND     |         76 |           74 | ₹91,072         | -9.67%  | Partial (74/76 sh)   |
| ASHLEY     |        106 |           53 | ₹7,127          | -11.96% | Partial (53/106 sh)  |
| SJVLIM     |         67 |           67 | ₹3,833          | -12.71% | Full                 |
| WIPRO      |        220 |          170 | ₹31,280         | -19.23% | Partial (170/220 sh) |
| JIOFIN     |         53 |           28 | ₹5,638          | -19.25% | Partial (28/53 sh)   |
| ICIGOL     |        250 |          250 | ₹26,380         | -27.93% | Full                 |
| ICIPSE     |        193 |          193 | ₹28,330         | -47.47% | Full                 |
| LIC        |         80 |           45 | ₹17,590         | -48.98% | Partial (45/80 sh)   |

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
| HDFBAN     | Banking              | 17.4%    | +14.47%        | N/A             | TRIM        | Trim 71 sh (~₹59,818) → 7.9% weight | Position cap breach: Weight 17.4% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 14.9%    | +6.21%         | N/A             | SELL        | Exit all 76 sh (~₹93,533)           | Trend exit: month-end close ₹1231.00 < 10-month average ₹1292.20. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                  | INTACT          |            5 |
| WIPRO      | IT                   | 6.4%     | -22.17%        | N/A             | SELL        | Exit all 220 sh (~₹40,480)          | Thesis invalidated: Price ₹184.00 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| TATGLO     | Consumption          | 5.2%     | +35.91%        | N/A             | REVIEW      | Review                              | 200-DMA breakdown hysteresis review: price > 3% below 200-DMA for 0 sessions                                                                                                                                                                                   | INTACT          |            3 |
| BHAELE     | Defense              | 5.2%     | +156.45%       | ₹330.97         | REVIEW      | Review                              | 200-DMA breakdown hysteresis review: price > 3% below 200-DMA for 0 sessions                                                                                                                                                                                   | INTACT          |            3 |
| LIC        | Insurance            | 5.0%     | -56.47%        | N/A             | SELL        | Exit all 80 sh (~₹31,272)           | Thesis invalidated: Price ₹390.90 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| ICIPSE     | Commodities          | 4.5%     | -41.58%        | N/A             | SELL        | Exit all 193 sh (~₹28,330)          | Thesis invalidated: Price ₹146.79 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ICIGOL     | Commodities          | 4.2%     | -23.94%        | N/A             | SELL        | Exit all 250 sh (~₹26,380)          | Thesis invalidated: Price ₹105.52 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| JSWENE     | Power                | 4.2%     | -4.55%         | N/A             | SELL        | Exit all 54 sh (~₹26,220)           | Trend exit: month-end close ₹487.60 < 10-month average ₹524.13. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICINIF     | Broad Market         | 3.9%     | +5.79%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +5.79%, position weight 3.9%; conviction (4/5) thesis INTACT above invalidation (₹238.55).                                                                                                                | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.4%     | +45.12%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1654.40 moving sideways between 50 DMA (₹1716.06) and 200 DMA (₹1617.96); conviction (4/5) thesis INTACT above invalidation (₹1003.20).                                                                                             | INTACT          |            4 |
| FEDBAN     | Banking              | 2.6%     | +127.63%       | ₹264.63         | HOLD        | Hold                                | Consolidation hold: Price ₹341.20 moving sideways between 50 DMA (₹349.90) and 200 DMA (₹324.78); conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                 | INTACT          |            4 |
| TATCAP     | Financial Services   | 2.5%     | +5.11%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹342.65 moving sideways between 50 DMA (₹337.27) and 200 DMA (₹337.59); conviction (4/5) thesis INTACT above invalidation (₹286.88).                                                                                                 | INTACT          |            4 |
| IDECEL     | Telecom              | 2.4%     | +35.72%        | N/A             | SELL        | Exit all 1500 sh (~₹15,045)         | Trend exit: month-end close ₹10.19 < 10-month average ₹12.11. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| ASHLEY     | Auto                 | 2.3%     | +35.86%        | N/A             | SELL        | Exit all 106 sh (~₹14,254)          | Trend exit: month-end close ₹133.44 < 10-month average ₹154.03. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| GAIL       | Oil & Gas            | 1.7%     | +15.08%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹179.00 moving sideways between 50 DMA (₹180.46) and 200 DMA (₹166.44); conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                 | INTACT          |            4 |
| NTPGRE     | Power                | 1.7%     | -27.76%        | N/A             | SELL        | Exit all 138 sh (~₹10,767)          | Thesis invalidated: Price ₹78.02 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| JIOFIN     | Financial Services   | 1.7%     | -13.28%        | N/A             | SELL        | Exit all 53 sh (~₹10,671)           | Thesis invalidated: Price ₹201.34 <= invalidation price ₹213.61.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.3%     | -11.04%        | N/A             | SELL        | Exit all 39 sh (~₹8,449)            | Trend exit: month-end close ₹217.33 < 10-month average ₹237.59. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.3%     | +10.63%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1313.80 moving sideways between 50 DMA (₹1362.76) and 200 DMA (₹1268.85); conviction (5/5) thesis INTACT above invalidation (₹1009.47).                                                                                             | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.9%     | +4.03%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +4.03%, position weight 0.9%; conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                                | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.8%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting     | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.7%     | +3.83%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +3.83%, position weight 0.7%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | -1.60%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹22.82 moving sideways between 50 DMA (₹22.80) and 200 DMA (₹22.80); conviction (4/5) thesis INTACT above invalidation (₹20.41).                                                                                                     | INTACT          |            4 |
| HDF250     | Broad Market         | 0.7%     | +1.02%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +1.02%, position weight 0.7%; conviction (4/5) thesis INTACT above invalidation (₹154.96).                                                                                                                | INTACT          |            4 |
| NHPC       | Power                | 0.7%     | +31.34%        | N/A             | SELL        | Exit all 55 sh (~₹4,220)            | Trend exit: month-end close ₹77.50 < 10-month average ₹77.90. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            3 |
| SJVLIM     | Power                | 0.6%     | -34.68%        | N/A             | SELL        | Exit all 67 sh (~₹3,833)            | Thesis invalidated: Price ₹57.21 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| NTPC       | Power                | 0.6%     | +13.95%        | N/A             | SELL        | Exit all 12 sh (~₹3,791)            | Trend exit: month-end close ₹316.00 < 10-month average ₹342.84. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| GUJPPL     | Infrastructure       | 0.5%     | +87.43%        | ₹133.52         | HOLD        | Hold                                | Consolidation hold: Price ₹160.03 moving sideways between 50 DMA (₹165.52) and 200 DMA (₹154.16); conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                  | INTACT          |            3 |
| GUJGA      | Oil & Gas            | 0.4%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting     | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| NIPNIT     | IT                   | 0.4%     | +9.92%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹35.57 moving sideways between 50 DMA (₹36.18) and 200 DMA (₹33.46); conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                     | INTACT          |            4 |
| TATPOW     | Power                | 0.4%     | +14.53%        | N/A             | SELL        | Exit all 8 sh (~₹2,598)             | Trend exit: month-end close ₹321.00 < 10-month average ₹369.77. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.4%     | +79.28%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,213)            | Trend exit: month-end close ₹221.76 < 10-month average ₹234.60. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +9.67%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +9.67%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                 | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹289.26 vs 200-day average ₹273.34 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Banking**: 20.4%
* **Oil & Gas**: 20.0%
* **Commodities**: 8.7%
* **Power**: 8.2%
* **IT**: 6.9%
* **Broad Market**: 5.3%
* **Consumption**: 5.2%
* **Defense**: 5.2%
* **Insurance**: 5.0%
* **Financial Services**: 4.2%
* **Consumer Electronics**: 3.4%
* **Telecom**: 2.4%
* **Auto**: 2.3%
* **Pharma**: 1.6%
* **Infrastructure**: 1.3%
* **Financials (combined)**: 29.6%
### Risk Factor Groups Concentration

Portfolio exposure across macro risk buckets (Risk Cap: **25.0%**):

| Risk Group        | Exposure   | Cap   | Status    | Top Constituents                                                                        |
|:------------------|:-----------|:------|:----------|:----------------------------------------------------------------------------------------|
| Financials        | 29.6%      | 25.0% | ⚠️ BREACH | FEDBAN (2.6%), HDFBAN (17.4%), KOTAKBKETF (0.3%), JIOFIN (1.7%), TATCAP (2.5%), +1 more |
| Energy & Power    | 28.2%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.7%), SJVLIM (0.6%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.6%      | 25.0% | OK        | ONGC (1.3%), GAIL (1.7%), HINPET (0.9%), PETLNG (0.7%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.7%       | 25.0% | OK        | ICIGOL (4.2%), ICIPSE (4.5%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.4%           | 17.98%             | +0.45% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 14.9%           | 15.23%             | +0.33% via ICINIF                        |
| WIPRO    | 6.4%            | 6.45%              | Direct only                              |
| TATGLO   | 5.2%            | 5.20%              | Direct only                              |
| BHAELE   | 5.2%            | 5.16%              | Direct only                              |
| LIC      | 5.0%            | 4.98%              | Direct only                              |
| ICIPSE   | 4.5%            | 4.51%              | Direct only                              |
| ICIGOL   | 4.2%            | 4.20%              | Direct only                              |
| JSWENE   | 4.2%            | 4.18%              | Direct only                              |
| ICINIF   | 3.9%            | 3.93%              | Direct only                              |
| LGELEC   | 3.4%            | 3.42%              | Direct only                              |
| FEDBAN   | 2.6%            | 2.62%              | +0.01% via KOTAKBKETF                    |
| TATCAP   | 2.5%            | 2.51%              | Direct only                              |
| IDECEL   | 2.4%            | 2.40%              | Direct only                              |
| ASHLEY   | 2.3%            | 2.27%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.3%** (Target: 50.0%, Gap: +44.7%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.7%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.9%     | ₹24,662 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,427  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,269  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 17.4%    | ₹109,525 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 14.9%    | ₹93,533  | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.3%     | ₹7,883   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,791   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.4%     | ₹40,480  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 5.0%     | ₹31,272  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.4%     | ₹21,507  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.6%     | ₹16,378  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.5%     | ₹15,762  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.3%     | ₹14,254  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.7%     | ₹10,919  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.3%     | ₹8,449   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.7%     | ₹4,588   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,703   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,598   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹1,960   | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.2%     | ₹32,643  | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.2%     | ₹32,380  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.5%     | ₹28,330  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.2%     | ₹26,220  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹10,767  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.7%     | ₹10,671  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.9%     | ₹5,418   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.8%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.7%     | ₹4,220   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.6%     | ₹3,833   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,201   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.4%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.2%     | ₹26,380  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.4%     | ₹15,045  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.4%     | ₹2,213   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹1,960)  |
| SEQSCI     | Pharma         | 0.4%     |            2 | Exit all 10 sh (~₹2,213)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,598)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,703)  |
| GUJGA      | Oil & Gas      | 0.4%     |            3 | Exit all 7 sh (~₹2,808)   |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,201)  |
| SJVLIM     | Power          | 0.6%     |            3 | Exit all 67 sh (~₹3,833)  |
| NHPC       | Power          | 0.7%     |            3 | Exit all 55 sh (~₹4,220)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,269)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,427) |
| PETLNG     | Oil & Gas      | 0.7%     |            4 | Exit all 14 sh (~₹4,588)  |
| ENGIND     | Infrastructure | 0.8%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.9%     |            3 | Exit all 14 sh (~₹5,418)  |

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
| Total Unrealised LTCG (> 365 days)    | ₹40,504.20  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹40,504.20  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹5,314.79   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹151,121**, Tax savings potential: **₹21,325**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹842.50  | ₹1455.47   | ₹33,714             | LTCG      | ₹4,214                |
| RELIND   |       62 | ₹1230.70 | ₹1707.69   | ₹29,573             | LTCG/STCG | ₹3,858                |
| LIC      |       45 | ₹390.90  | ₹895.05    | ₹22,687             | LTCG      | ₹2,836                |
| WIPRO    |      170 | ₹184.00  | ₹304.31    | ₹20,453             | LTCG/STCG | ₹2,706                |
| ICIPSE   |      193 | ₹146.79  | ₹250.36    | ₹19,988             | STCG      | ₹3,998                |
| ICIGOL   |      250 | ₹105.52  | ₹138.24    | ₹8,180              | STCG      | ₹1,636                |
| JSWENE   |       28 | ₹485.55  | ₹668.00    | ₹5,109              | LTCG      | ₹639                  |
| JIOFIN   |       28 | ₹201.34  | ₹344.38    | ₹4,005              | LTCG      | ₹501                  |
| ASHLEY   |       45 | ₹134.47  | ₹209.07    | ₹3,357              | LTCG      | ₹420                  |
| SJVLIM   |       67 | ₹57.21   | ₹86.95     | ₹1,993              | LTCG      | ₹249                  |

*Showing top 10 of 17 loss-harvest candidates.*


