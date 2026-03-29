# Project Write-Up: Trading Behavior Analysis — Fear & Greed Index

---

## Methodology

This project analyzes whether crypto market sentiment — measured by the Fear & Greed Index — influences trader performance and behavior on Hyperliquid, a perpetual futures exchange.

**Datasets used:**
- **Fear & Greed Index** (2,644 daily records, Feb 2018 – May 2025): provides a daily sentiment score (0–100) classified into 5 zones — Extreme Fear, Fear, Neutral, Greed, Extreme Greed
- **Hyperliquid Trades** (211,224 rows, 32 unique traders): provides trade-level data including account, coin, side (buy/sell), size in USD, closed PnL, and timestamp

**Preparation steps:**
1. Converted all timestamps to `datetime` and normalized to daily level
2. Merged both datasets on `date` — 479 overlapping dates, 6 unmatched rows dropped
3. Computed key metrics: daily PnL per trader, win rate, average trade size, trades per day, long/short ratio, and a leverage proxy (Size USD / Start Position, capped at 99th percentile to remove outliers)
4. Built a trader profile table (one row per account) for segmentation

---

## Insights

### Insight 1 — Fear Days Are High Risk, High Reward
Extreme Fear days produce the highest average daily PnL ($5,328) across all sentiment zones, yet carry the lowest win rate (37.06%) and the largest average losing trade (-$257). This means traders make fewer correct calls on fear days but profit substantially when they do. Greed days, by contrast, yield lower PnL ($3,318) with similarly low win rates — offering neither the upside nor the volatility of fear periods.

### Insight 2 — Traders Panic-Trade During Fear, Short During Greed
Trade frequency spikes dramatically during Extreme Fear — averaging 1,528 trades per day versus just 260 on Greed days. This 6x surge suggests emotional overactivity rather than strategic positioning. Conversely, during Extreme Greed, traders shift to a 55% short bias and drop to their lowest median leverage (0.096), indicating that experienced participants actively fade peak euphoria rather than chasing the rally.

### Insight 3 — Low Leverage and High Frequency Define the Best Performers
Segmenting 32 traders by leverage and activity reveals a clear pattern: low leverage traders earn nearly 2x more ($409k vs $231k avg PnL) with a 10-point higher win rate (45% vs 35%). Frequent traders (above median trade count) earn 3.4x more than infrequent ones. Only 3 of 32 traders maintain a win rate above 50%, yet inconsistent traders paradoxically show higher average PnL — driven by rare but outsized winning trades.

---

## Strategy Recommendations

### Strategy 1 — The Fear Opportunity Rule
**Trigger:** Fear & Greed score < 25 (Extreme Fear)

**Action:** Low-leverage traders should increase trade frequency but reduce individual position sizes below their usual average.

**Rationale:** Fear days offer the highest return potential in the dataset. However, the low win rate (37%) makes large individual bets dangerous. The optimal approach is more small-sized trades to capture the elevated opportunity without catastrophic downside on any single loss. High-leverage traders should avoid this — their 35% win rate combined with high leverage is the riskiest combination in the data.

**Target segment:** Low leverage traders (median leverage < 0.311)

---

### Strategy 2 — The Greed Contrarian Rule
**Trigger:** Fear & Greed score > 80 (Extreme Greed)

**Action:** Bias positions toward shorts and reduce leverage to minimum.

**Rationale:** The data shows the market's most active traders already do this instinctively — 55% of trades on Extreme Greed days are short, and median leverage drops to its lowest point (0.096). This contrarian behavior produces the highest win rate in the dataset (46.49%) and strong average PnL ($5,161). Frequent traders are best positioned to execute this strategy given the quick timing required for contrarian entries.

**Target segment:** Frequent traders (total trades > 3,699)

---

*Analysis conducted using Python (pandas, matplotlib). Charts available in the `/charts` folder.*
