# PrimeTrade.ai — Trader Performance vs Market Sentiment
### Data Science Intern Assignment | Hyperliquid x Bitcoin Fear/Greed Index

---

## Setup

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
```

Place the two CSV files in `data/` then run:

```bash
jupyter notebook notebooks/analysis.ipynb
# or: python notebooks/analysis.py
```

---

## Datasets

| Dataset | Rows | Date Range |
|---------|------|------------|
| Fear/Greed Index | 2,644 | Feb 2018 – May 2025 |
| Hyperliquid Trades | 211,224 | May 2023 – May 2025 |
| Merged overlap | 479 days | May 2023 – May 2025 |

32 unique traders, 246 coins, 0 missing values, 0 duplicates.

---

## Methodology

**Part A — Data Preparation**
- Parsed `Timestamp IST` (DD-MM-YYYY HH:MM) to UTC dates; aligned both datasets by date
- Consolidated 5 sentiment labels into Fear / Greed / Neutral groups
- Built daily aggregates: total PnL, win rate, trade count, avg size USD, long/short ratio
- Inner-joined on date → 479 matched trading days
- Profiled all 32 traders individually for segmentation analysis

**Part B — Analysis**
- Welch's t-test for PnL significance across sentiment regimes
- Compared 5 behavioral metrics across Fear vs Greed vs Neutral
- 3-dimension trader segmentation: frequency, consistency (win rate + cumPnL), position size
- 8 charts: distributions, time series, segments, coin-level, heatmap

**Bonus — Predictive Model**
- Target: next-day PnL direction (binary)
- Features: sentiment flag, trade count, win rate, avg size, L/S ratio, current PnL
- Logistic Regression, Random Forest, Gradient Boosting — 5-fold cross-validation

---

## Key Insights

**Insight 1 — Fear Days Generate 2.4x Higher PnL (p = 0.004)**
Fear days produce mean daily PnL of $39,012 vs $16,466 on Greed days (t=2.86, p=0.004). Despite a lower win rate (32.9% vs 37.5%), traders make 793 trades/day on Fear days vs 342 on Greed days. High volatility means winning trades win larger. Skilled traders actively exploit Fear conditions for outsized returns.

**Insight 2 — Persistent Long Bias Destroys Win Rate on Fear Days**
Traders maintain L/S ratio of 2.89x on Fear days and 2.05x on Greed days — perpetually long-biased regardless of macro conditions. On Fear days this fights the bearish trend, directly explaining the 32.9% win rate. Adjusting directional positioning on Fear days is the single highest-impact behavioral change available.

**Insight 3 — Consistent Winners Maintain Edge Through Discipline, Not Volume**
Segmentation shows consistent winners (win rate >=55%, cumPnL >0) dramatically outperform all other segments. They are not simply trading more — they maintain disciplined position sizing and directional flexibility. Infrequent traders show higher per-trade quality, confirming that fewer, better trades outperform high-frequency noise trading.

---

## Strategy Recommendations

**Strategy 1 — Fear Mode: Flip the Bias, Trim the Size**
Trigger: Fear & Greed Index < 40

- Cap L/S ratio at 1.2 (vs current 2.89x average on Fear days)
- Reduce per-trade position size 30-40%
- Increase trade frequency selectively — Fear days have 2.3x more market activity
- Focus on SHORT-side momentum and mean-reversion setups; max 1% risk per trade

Rationale: Fear days produce 2.4x more PnL through volume and volatility, not accuracy. The current long bias fights the macro trend. Flipping short-biased captures directional momentum AND the volatility premium.

**Strategy 2 — Greed Mode: Quality Over Quantity**
Trigger: Fear & Greed Index > 60

- Maintain moderate long bias (L/S ~ 1.5-2.0)
- Reduce trade frequency — high-conviction setups only
- Consistent Winners (win_rate >= 55%) may scale position size up 20%
- Do NOT increase frequency for traders with sub-50% win rate — it compounds losses
- Avoid FOMO chasing; Greed periods precede sharp mean reversions

Rationale: Greed days have higher win rates (37.5%) but lower total PnL because moves are smaller and calmer. Fewer, larger, well-timed trades maximise the trending environment for those with demonstrated edge.

---

## File Structure

```
primetrade_project/
├── README.md
├── data/
│   ├── fear_greed_index.csv
│   └── historical_data.csv
├── notebooks/
│   ├── analysis.ipynb
│   └── analysis.py
├── charts/          (8 charts generated on run)
└── outputs/         (4 CSV tables generated on run)
```
