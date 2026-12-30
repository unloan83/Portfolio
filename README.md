# Orchestrated Multi-Agent Portfolio Audit - 2026-12-30

### Portfolio Performance vs Benchmark

* **First Recorded Trade**: 2021-04-16
* **Valuation Date**: 2026-12-30
* **Portfolio XIRR**: **-6.50%** (Current Traded Positions Value: ₹479,899)
* **Benchmark XIRR**: **6.91%** (Simulated Benchmark Value: ₹669,833)
* *Benchmark: Nifty 50 (^NSEI; Nifty 50 TRI is not available on Yahoo Finance)*

#### Holding-Level XIRR (From Trade Cash Flows)

| Symbol     |   Held Qty |   Traded Qty | Current Value   | XIRR    | History              |
|:-----------|-----------:|-------------:|:----------------|:--------|:---------------------|
| FEDBAN     |         48 |           48 | ₹16,560         | 29.99%  | Full                 |
| KOTAKBKETF |         30 |           30 | ₹1,952          | 25.42%  | Full                 |
| NIPNIT     |         76 |           76 | ₹2,706          | 18.75%  | Full                 |
| IDECEL     |       1500 |         1500 | ₹14,955         | 15.64%  | Full                 |
| ENGIND     |         21 |           21 | ₹4,866          | 14.65%  | Full                 |
| GUJPPL     |         20 |           20 | ₹3,152          | 14.63%  | Full                 |
| BHAELE     |         80 |           48 | ₹19,258         | 14.10%  | Partial (48/80 sh)   |
| SEQSCI     |         10 |           10 | ₹2,196          | 13.61%  | Full                 |
| GAIL       |         61 |           61 | ₹10,912         | 12.00%  | Full                 |
| NHPC       |         55 |           55 | ₹4,319          | 10.42%  | Full                 |
| ICINIF     |         86 |           86 | ₹24,584         | 10.42%  | Full                 |
| DRREDD     |          6 |            6 | ₹7,949          | 6.47%   | Full                 |
| TATGLO     |         30 |           30 | ₹31,716         | 5.80%   | Full                 |
| TATPOW     |          8 |            8 | ₹2,608          | 4.95%   | Full                 |
| NTPC       |         12 |           12 | ₹3,748          | 4.26%   | Full                 |
| HINPET     |         14 |           14 | ₹5,529          | 3.53%   | Full                 |
| PETLNG     |         14 |           14 | ₹4,691          | 3.53%   | Full                 |
| HDF250     |         24 |           24 | ₹4,240          | 0.62%   | Full                 |
| JSWENE     |         54 |           54 | ₹25,801         | -1.77%  | Full                 |
| MIR150     |        194 |          194 | ₹4,396          | -4.41%  | Full                 |
| ONGC       |         39 |           39 | ₹8,562          | -6.88%  | Full                 |
| GUJGA      |          7 |            7 | ₹2,808          | -7.15%  | Full                 |
| HDFBAN     |        130 |           75 | ₹62,385         | -9.78%  | Partial (75/130 sh)  |
| RELIND     |         76 |           74 | ₹90,332         | -9.98%  | Partial (74/76 sh)   |
| SJVLIM     |         67 |           67 | ₹3,880          | -12.39% | Full                 |
| ASHLEY     |        106 |           53 | ₹6,938          | -12.80% | Partial (53/106 sh)  |
| WIPRO      |        220 |          170 | ₹31,950         | -18.42% | Partial (170/220 sh) |
| JIOFIN     |         53 |           28 | ₹5,526          | -19.93% | Partial (28/53 sh)   |
| ICIGOL     |        250 |          250 | ₹26,208         | -28.66% | Full                 |
| ICIPSE     |        193 |          193 | ₹27,692         | -49.12% | Full                 |
| LIC        |         80 |           45 | ₹17,482         | -49.39% | Partial (45/80 sh)   |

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
| HDFBAN     | Banking              | 17.3%    | +13.01%        | N/A             | TRIM        | Trim 71 sh (~₹59,058) → 7.9% weight | Position cap breach: Weight 17.3% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| RELIND     | Oil & Gas            | 14.9%    | +5.35%         | N/A             | TRIM        | Trim 36 sh (~₹43,945) → 7.8% weight | Position cap breach: Weight 14.9% exceeds max position limit (8.0%); trim required.                                                                                                                                                                            | INTACT          |            5 |
| WIPRO      | IT                   | 6.6%     | -20.50%        | N/A             | SELL        | Exit all 220 sh (~₹41,347)          | Thesis invalidated: Price ₹187.94 <= invalidation price ₹208.04.                                                                                                                                                                                               | INVALIDATED     |            4 |
| BHAELE     | Defense              | 5.1%     | +154.20%       | ₹330.97         | HOLD        | Hold                                | Pullback hold: Price ₹401.20 < 200 DMA (₹410.33) with return +154.20%; thesis remains INTACT above invalidation (₹145.20).                                                                                                                                     | INTACT          |            3 |
| TATGLO     | Consumption          | 5.1%     | +32.05%        | N/A             | HOLD        | Hold                                | Pullback hold: Price ₹1057.20 < 200 DMA (₹1085.26) with return +32.05%; thesis remains INTACT above invalidation (₹736.57).                                                                                                                                    | INTACT          |            3 |
| LIC        | Insurance            | 5.0%     | -56.74%        | N/A             | SELL        | Exit all 80 sh (~₹31,080)           | Thesis invalidated: Price ₹388.50 <= invalidation price ₹790.25.                                                                                                                                                                                               | INVALIDATED     |            4 |
| ICIPSE     | Commodities          | 4.4%     | -42.90%        | N/A             | SELL        | Exit all 193 sh (~₹27,692)          | Thesis invalidated: Price ₹143.48 <= invalidation price ₹231.16.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ICIGOL     | Commodities          | 4.2%     | -24.44%        | N/A             | SELL        | Exit all 250 sh (~₹26,208)          | Thesis invalidated: Price ₹104.83 <= invalidation price ₹131.80.                                                                                                                                                                                               | INVALIDATED     |            2 |
| JSWENE     | Power                | 4.1%     | -6.07%         | N/A             | SELL        | Exit all 54 sh (~₹25,801)           | Trend exit: month-end close ₹478.20 < 10-month average ₹523.98. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            3 |
| ICINIF     | Broad Market         | 3.9%     | +5.45%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +5.45%, position weight 3.9%; conviction (4/5) thesis INTACT above invalidation (₹238.55).                                                                                                                | INTACT          |            4 |
| LGELEC     | Consumer Electronics | 3.4%     | +44.81%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1650.80 moving sideways between 50 DMA (₹1718.11) and 200 DMA (₹1616.88); conviction (4/5) thesis INTACT above invalidation (₹1003.20).                                                                                             | INTACT          |            4 |
| FEDBAN     | Banking              | 2.7%     | +130.17%       | ₹264.63         | HOLD        | Hold                                | Consolidation hold: Price ₹345.00 moving sideways between 50 DMA (₹349.95) and 200 DMA (₹324.09); conviction (4/5) thesis INTACT above invalidation (₹131.90).                                                                                                 | INTACT          |            4 |
| TATCAP     | Financial Services   | 2.5%     | +4.91%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹342.00 moving sideways between 50 DMA (₹336.28) and 200 DMA (₹337.32); conviction (4/5) thesis INTACT above invalidation (₹286.88).                                                                                                 | INTACT          |            4 |
| IDECEL     | Telecom              | 2.4%     | +34.91%        | N/A             | SELL        | Exit all 1500 sh (~₹14,955)         | Trend exit: month-end close ₹11.64 < 10-month average ₹12.16. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                      | INTACT          |            2 |
| ASHLEY     | Auto                 | 2.2%     | +32.25%        | N/A             | SELL        | Exit all 106 sh (~₹13,875)          | Trend exit: month-end close ₹152.22 < 10-month average ₹161.32. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| GAIL       | Oil & Gas            | 1.7%     | +15.00%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹178.88 moving sideways between 50 DMA (₹179.77) and 200 DMA (₹166.08); conviction (4/5) thesis INTACT above invalidation (₹136.88).                                                                                                 | INTACT          |            4 |
| NTPGRE     | Power                | 1.7%     | -29.16%        | N/A             | SELL        | Exit all 138 sh (~₹10,558)          | Thesis invalidated: Price ₹76.51 <= invalidation price ₹99.36.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| JIOFIN     | Financial Services   | 1.7%     | -15.00%        | N/A             | SELL        | Exit all 53 sh (~₹10,460)           | Thesis invalidated: Price ₹197.36 <= invalidation price ₹213.61.                                                                                                                                                                                               | INVALIDATED     |            3 |
| ONGC       | Oil & Gas            | 1.4%     | -9.85%         | N/A             | SELL        | Exit all 39 sh (~₹8,562)            | Trend exit: month-end close ₹223.40 < 10-month average ₹242.76. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| DRREDD     | Pharma               | 1.3%     | +11.56%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹1324.90 moving sideways between 50 DMA (₹1359.70) and 200 DMA (₹1268.63); conviction (5/5) thesis INTACT above invalidation (₹1009.47).                                                                                             | INTACT          |            5 |
| HINPET     | Oil & Gas            | 0.9%     | +6.17%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +6.17%, position weight 0.9%; conviction (3/5) thesis INTACT above invalidation (₹342.25).                                                                                                                | INTACT          |            3 |
| ENGIND     | Infrastructure       | 0.8%     | +29.80%        | N/A             | VERIFY DATA | Verify price data before acting     | Unreliable price data: As-of (2026-09-26) price ₹314.08 differs from broker price ₹231.70 by +35.6% (limit ±25%); check ticker or corporate action.; evaluation incomplete.                                                                                    | INTACT          |            3 |
| PETLNG     | Oil & Gas            | 0.8%     | +6.18%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +6.18%, position weight 0.8%; conviction (4/5) thesis INTACT above invalidation (₹277.73).                                                                                                                | INTACT          |            4 |
| MIR150     | Broad Market         | 0.7%     | -2.29%         | N/A             | HOLD        | Hold                                | Pullback hold: Price ₹22.66 < 200 DMA (₹22.79) with return -2.29%; thesis remains INTACT above invalidation (₹20.41).                                                                                                                                          | INTACT          |            4 |
| NHPC       | Power                | 0.7%     | +34.42%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹78.53 moving sideways between 50 DMA (₹76.55) and 200 DMA (₹77.04); conviction (3/5) thesis INTACT above invalidation (₹53.75).                                                                                                     | INTACT          |            3 |
| HDF250     | Broad Market         | 0.7%     | +0.32%         | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹176.65 moving sideways between 50 DMA (₹177.74) and 200 DMA (₹174.57); conviction (4/5) thesis INTACT above invalidation (₹154.96).                                                                                                 | INTACT          |            4 |
| SJVLIM     | Power                | 0.6%     | -33.89%        | N/A             | SELL        | Exit all 67 sh (~₹3,880)            | Thesis invalidated: Price ₹57.91 <= invalidation price ₹80.58.                                                                                                                                                                                                 | INVALIDATED     |            3 |
| NTPC       | Power                | 0.6%     | +12.65%        | N/A             | SELL        | Exit all 12 sh (~₹3,748)            | Trend exit: month-end close ₹335.35 < 10-month average ₹348.66. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            5 |
| GUJPPL     | Infrastructure       | 0.5%     | +84.56%        | ₹133.52         | HOLD        | Hold                                | Consolidation hold: Price ₹157.58 moving sideways between 50 DMA (₹165.64) and 200 DMA (₹154.08); conviction (3/5) thesis INTACT above invalidation (₹78.55).                                                                                                  | INTACT          |            3 |
| GUJGA      | Oil & Gas            | 0.5%     | -14.32%        | N/A             | VERIFY DATA | Verify price data before acting     | invalidation breached on broker price (₹401.15 <= ₹430.75); live price unreliable — verify before acting. Unreliable price data: As-of (2026-09-26) price ₹236.02 differs from broker price ₹401.15 by -41.2% (limit ±25%); check ticker or corporate action.. | INVALIDATED     |            3 |
| NIPNIT     | IT                   | 0.4%     | +10.01%        | N/A             | HOLD        | Hold                                | Consolidation hold: Price ₹35.60 moving sideways between 50 DMA (₹36.15) and 200 DMA (₹33.44); conviction (4/5) thesis INTACT above invalidation (₹28.48).                                                                                                     | INTACT          |            4 |
| TATPOW     | Power                | 0.4%     | +14.97%        | N/A             | SELL        | Exit all 8 sh (~₹2,608)             | Trend exit: month-end close ₹323.05 < 10-month average ₹375.19. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            4 |
| SEQSCI     | Pharma               | 0.4%     | +77.86%        | ₹208.60         | SELL        | Exit all 10 sh (~₹2,196)            | Trend exit: month-end close ₹229.15 < 10-month average ₹233.73. Sell and hold cash; re-entry is signalled when a month-end close is back above the average.                                                                                                    | INTACT          |            2 |
| KOTAKBKETF | Banking              | 0.3%     | +9.25%         | N/A             | HOLD        | Hold                                | Position hold: Technical trend BULLISH, total return +9.25%, position weight 0.3%; conviction (4/5) thesis INTACT above invalidation (₹52.42).                                                                                                                 | INTACT          |            4 |

### Market Trend and Re-entry Watchlist
* 🟢 Market trend RISK-ON: Nifty ETF ₹285.99 vs 200-day average ₹273.20 (±2% band) — no market-wide action
* Sold stocks watched for re-entry: none

### Sector Concentration Metrics
* **Banking**: 20.3%
* **Oil & Gas**: 20.1%
* **Commodities**: 8.6%
* **Power**: 8.2%
* **IT**: 7.1%
* **Broad Market**: 5.3%
* **Defense**: 5.1%
* **Consumption**: 5.1%
* **Insurance**: 5.0%
* **Financial Services**: 4.2%
* **Consumer Electronics**: 3.4%
* **Telecom**: 2.4%
* **Auto**: 2.2%
* **Pharma**: 1.6%
* **Infrastructure**: 1.3%
* **Financials (combined)**: 29.5%
### Risk Factor Groups Concentration

Portfolio exposure across macro risk buckets (Risk Cap: **25.0%**):

| Risk Group        | Exposure   | Cap   | Status    | Top Constituents                                                                        |
|:------------------|:-----------|:------|:----------|:----------------------------------------------------------------------------------------|
| Financials        | 29.5%      | 25.0% | ⚠️ BREACH | FEDBAN (2.7%), HDFBAN (17.3%), KOTAKBKETF (0.3%), JIOFIN (1.7%), TATCAP (2.5%), +1 more |
| Energy & Power    | 28.3%      | 25.0% | ⚠️ BREACH | TATPOW (0.4%), NTPC (0.6%), NHPC (0.7%), SJVLIM (0.6%), NTPGRE (1.7%), +7 more          |
| State-owned (PSU) | 19.7%      | 25.0% | OK        | ONGC (1.4%), GAIL (1.7%), HINPET (0.9%), PETLNG (0.8%), NTPC (0.6%), +7 more            |
| Precious metals   | 8.6%       | 25.0% | OK        | ICIGOL (4.2%), ICIPSE (4.4%)                                                            |

### ETF Look-Through Effective Exposure

Combined direct stock holdings plus indirect exposure via Nifty 50 (`ICINIF`) and Nifty Bank (`KOTAKBKETF`) index ETFs:

| Symbol   | Direct Weight   | Effective Weight   | Indirect Source                          |
|:---------|:----------------|:-------------------|:-----------------------------------------|
| HDFBAN   | 17.3%           | 17.89%             | +0.45% via ICINIF, +0.09% via KOTAKBKETF |
| RELIND   | 14.9%           | 15.21%             | +0.34% via ICINIF                        |
| WIPRO    | 6.6%            | 6.63%              | Direct only                              |
| BHAELE   | 5.1%            | 5.15%              | Direct only                              |
| TATGLO   | 5.1%            | 5.09%              | Direct only                              |
| LIC      | 5.0%            | 4.98%              | Direct only                              |
| ICIPSE   | 4.4%            | 4.44%              | Direct only                              |
| ICIGOL   | 4.2%            | 4.20%              | Direct only                              |
| JSWENE   | 4.1%            | 4.14%              | Direct only                              |
| ICINIF   | 3.9%            | 3.94%              | Direct only                              |
| LGELEC   | 3.4%            | 3.44%              | Direct only                              |
| FEDBAN   | 2.7%            | 2.66%              | +0.01% via KOTAKBKETF                    |
| TATCAP   | 2.5%            | 2.52%              | Direct only                              |
| IDECEL   | 2.4%            | 2.40%              | Direct only                              |
| ASHLEY   | 2.2%            | 2.23%              | Direct only                              |

*Showing top 15 of 47 holdings by effective weight.*

### Core / Satellite Portfolio Structure

* **Core Allocation (Index ETFs)**: **5.3%** (Target: 50.0%, Gap: +44.7%) across 3 index ETFs
* **Satellite Allocation (Stocks & Thematic ETFs)**: **94.7%** across **31 holdings** (Target: ≤15, Excess: +16)

#### Core Holdings (Passive Index Foundation)

| Symbol   | Category         | Weight   | Value   |   Conviction |
|:---------|:-----------------|:---------|:--------|-------------:|
| ICINIF   | Index ETF (Core) | 3.9%     | ₹24,584 |            4 |
| MIR150   | Index ETF (Core) | 0.7%     | ₹4,396  |            4 |
| HDF250   | Index ETF (Core) | 0.7%     | ₹4,240  |            4 |

#### Satellite Holdings (Ranked by Conviction & Weight)

| Symbol     | Sector               | Type          |   Conviction | Weight   | Value    | Status         |
|:-----------|:---------------------|:--------------|-------------:|:---------|:---------|:---------------|
| HDFBAN     | Banking              | Single Stock  |            5 | 17.3%    | ₹108,134 | Active         |
| RELIND     | Oil & Gas            | Single Stock  |            5 | 14.9%    | ₹92,773  | Active         |
| DRREDD     | Pharma               | Single Stock  |            5 | 1.3%     | ₹7,949   | Active         |
| NTPC       | Power                | Single Stock  |            5 | 0.6%     | ₹3,748   | Active         |
| WIPRO      | IT                   | Single Stock  |            4 | 6.6%     | ₹41,347  | Active         |
| LIC        | Insurance            | Single Stock  |            4 | 5.0%     | ₹31,080  | Active         |
| LGELEC     | Consumer Electronics | Single Stock  |            4 | 3.4%     | ₹21,460  | Active         |
| FEDBAN     | Banking              | Single Stock  |            4 | 2.7%     | ₹16,560  | Active         |
| TATCAP     | Financial Services   | Single Stock  |            4 | 2.5%     | ₹15,732  | Active         |
| ASHLEY     | Auto                 | Single Stock  |            4 | 2.2%     | ₹13,875  | Active         |
| GAIL       | Oil & Gas            | Single Stock  |            4 | 1.7%     | ₹10,912  | Active         |
| ONGC       | Oil & Gas            | Single Stock  |            4 | 1.4%     | ₹8,562   | Active         |
| PETLNG     | Oil & Gas            | Single Stock  |            4 | 0.8%     | ₹4,691   | ⚠️ Consolidate |
| NIPNIT     | IT                   | Thematic ETF  |            4 | 0.4%     | ₹2,706   | ⚠️ Consolidate |
| TATPOW     | Power                | Single Stock  |            4 | 0.4%     | ₹2,608   | ⚠️ Consolidate |
| KOTAKBKETF | Banking              | Thematic ETF  |            4 | 0.3%     | ₹1,952   | ⚠️ Consolidate |
| BHAELE     | Defense              | Single Stock  |            3 | 5.1%     | ₹32,096  | ⚠️ Consolidate |
| TATGLO     | Consumption          | Single Stock  |            3 | 5.1%     | ₹31,716  | ⚠️ Consolidate |
| ICIPSE     | Commodities          | Commodity ETF |            3 | 4.4%     | ₹27,692  | ⚠️ Consolidate |
| JSWENE     | Power                | Single Stock  |            3 | 4.1%     | ₹25,801  | ⚠️ Consolidate |
| NTPGRE     | Power                | Single Stock  |            3 | 1.7%     | ₹10,558  | ⚠️ Consolidate |
| JIOFIN     | Financial Services   | Single Stock  |            3 | 1.7%     | ₹10,460  | ⚠️ Consolidate |
| HINPET     | Oil & Gas            | Single Stock  |            3 | 0.9%     | ₹5,529   | ⚠️ Consolidate |
| ENGIND     | Infrastructure       | Single Stock  |            3 | 0.8%     | ₹4,866   | ⚠️ Consolidate |
| NHPC       | Power                | Single Stock  |            3 | 0.7%     | ₹4,319   | ⚠️ Consolidate |
| SJVLIM     | Power                | Single Stock  |            3 | 0.6%     | ₹3,880   | ⚠️ Consolidate |
| GUJPPL     | Infrastructure       | Single Stock  |            3 | 0.5%     | ₹3,152   | ⚠️ Consolidate |
| GUJGA      | Oil & Gas            | Single Stock  |            3 | 0.5%     | ₹2,808   | ⚠️ Consolidate |
| ICIGOL     | Commodities          | Commodity ETF |            2 | 4.2%     | ₹26,208  | ⚠️ Consolidate |
| IDECEL     | Telecom              | Single Stock  |            2 | 2.4%     | ₹14,955  | ⚠️ Consolidate |
| SEQSCI     | Pharma               | Single Stock  |            2 | 0.4%     | ₹2,196   | ⚠️ Consolidate |


### Portfolio Consolidation
Portfolio holds 34 positions versus target maximum of 15 (`config.max_open_positions`). The following 13 holdings are under 1.0% portfolio weight with conviction below 5 and are candidates for consolidation/exit:

| Symbol     | Sector         | Weight   |   Conviction | Shares to Exit            |
|:-----------|:---------------|:---------|-------------:|:--------------------------|
| KOTAKBKETF | Banking        | 0.3%     |            4 | Exit all 30 sh (~₹1,952)  |
| SEQSCI     | Pharma         | 0.4%     |            2 | Exit all 10 sh (~₹2,196)  |
| TATPOW     | Power          | 0.4%     |            4 | Exit all 8 sh (~₹2,608)   |
| NIPNIT     | IT             | 0.4%     |            4 | Exit all 76 sh (~₹2,706)  |
| GUJGA      | Oil & Gas      | 0.5%     |            3 | Exit all 7 sh (~₹2,808)   |
| GUJPPL     | Infrastructure | 0.5%     |            3 | Exit all 20 sh (~₹3,152)  |
| SJVLIM     | Power          | 0.6%     |            3 | Exit all 67 sh (~₹3,880)  |
| HDF250     | Broad Market   | 0.7%     |            4 | Exit all 24 sh (~₹4,240)  |
| NHPC       | Power          | 0.7%     |            3 | Exit all 55 sh (~₹4,319)  |
| MIR150     | Broad Market   | 0.7%     |            4 | Exit all 194 sh (~₹4,396) |
| PETLNG     | Oil & Gas      | 0.8%     |            4 | Exit all 14 sh (~₹4,691)  |
| ENGIND     | Infrastructure | 0.8%     |            3 | Exit all 21 sh (~₹4,866)  |
| HINPET     | Oil & Gas      | 0.9%     |            3 | Exit all 14 sh (~₹5,529)  |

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
| Total Unrealised LTCG (> 365 days)    | ₹39,413.26  | 12.5%           | Open long-term profit inventory      |
| ⚡ Eligible Tax-Free LTCG to Harvest   | ₹39,413.26  | 0.0% (Zero Tax) | Can be booked tax-free before FY end |
| Total Unrealised STCG (≤ 365 days)    | ₹4,990.39   | 20.0%           | Short-term unrealised gains          |

#### Loss-Harvest Candidates (Offset Value)

The following positions carry unrealised capital losses that can be booked to offset taxable STCG/LTCG (Total potential offset: **₹152,933**, Tax savings potential: **₹21,598**):

| Symbol   |   Shares | CMP      | Avg Cost   | Loss Offset Value   | Term      | Potential Tax Saved   |
|:---------|---------:|:---------|:-----------|:--------------------|:----------|:----------------------|
| HDFBAN   |       55 | ₹831.80  | ₹1455.47   | ₹34,302             | LTCG      | ₹4,288                |
| RELIND   |       67 | ₹1220.70 | ₹1671.95   | ₹30,234             | LTCG/STCG | ₹3,959                |
| LIC      |       45 | ₹388.50  | ₹895.05    | ₹22,795             | LTCG      | ₹2,849                |
| ICIPSE   |      193 | ₹143.48  | ₹250.36    | ₹20,627             | STCG      | ₹4,125                |
| WIPRO    |      170 | ₹187.94  | ₹304.31    | ₹19,783             | LTCG/STCG | ₹2,586                |
| ICIGOL   |      250 | ₹104.83  | ₹138.24    | ₹8,352              | STCG      | ₹1,670                |
| JSWENE   |       28 | ₹477.80  | ₹668.00    | ₹5,326              | LTCG      | ₹666                  |
| JIOFIN   |       28 | ₹197.36  | ₹344.38    | ₹4,117              | LTCG      | ₹515                  |
| ASHLEY   |       47 | ₹130.90  | ₹205.85    | ₹3,523              | LTCG      | ₹440                  |
| SJVLIM   |       67 | ₹57.91   | ₹86.95     | ₹1,946              | LTCG      | ₹243                  |

*Showing top 10 of 17 loss-harvest candidates.*


