# Trading Behavior Analysis: Fear & Greed Index vs Trader Performance

A data analysis project exploring how crypto market sentiment (Fear & Greed Index) influences trader performance and behavior using Hyperliquid perpetual futures trade data.

---

## 📁 Repository Structure

```
├── analysis.ipynb               # Main Jupyter Notebook (full analysis)
├── fear_greed_index.csv         # Fear & Greed Index dataset (2018–2025)
├── README.md                    # This file
├── WRITEUP.md                   # 1-page methodology + insights summary
└── charts/
    ├── q1_performance_by_sentiment.png
    ├── q2_behavior_by_sentiment.png
    ├── q3_trader_segments.png
    └── dashboard_summary.png
```

---

## 📦 Datasets

| Dataset | Source | Rows | Description |
|---|---|---|---|
| `fear_greed_index.csv` | Alternative.me / Kaggle | 2,644 | Daily Fear & Greed score (0–100) from Feb 2018 to May 2025 |
| Historical Trades | Kaggle (Hyperliquid) | 211,224 | Perpetual futures trades with PnL, side, size, account |

---

## ⚙️ Setup & How to Run

### Option A — Kaggle Notebook (Recommended)
1. Upload both datasets to a Kaggle dataset
2. Create a new Kaggle Notebook
3. Attach the dataset
4. Upload `analysis.ipynb` and run all cells top to bottom

### Option B — Local Jupyter
**Requirements:**
```
python >= 3.8
pandas
matplotlib
jupyter
```

**Install dependencies:**
```bash
pip install pandas matplotlib jupyter
```

**Run:**
```bash
jupyter notebook analysis.ipynb
```

**Make sure both CSV files are in the same directory as the notebook before running.**

---

## 🔬 Analysis Overview

The project is structured in 3 parts:

### Part A — Data Preparation
- Load and document both datasets (shape, missing values, duplicates)
- Convert timestamps and align to daily level
- Merge datasets on date
- Compute key metrics: daily PnL, win rate, trade frequency, leverage proxy, long/short ratio

### Part B — Analysis
- Performance comparison across sentiment zones (Fear vs Greed)
- Behavioral analysis: how traders change frequency, leverage, and direction based on sentiment
- Trader segmentation: high vs low leverage, frequent vs infrequent, consistent vs inconsistent winners

### Part C — Actionable Output
- 2 strategy recommendations grounded in the data findings

---

## 📊 Key Findings

1. **Fear days produce the highest average PnL ($5,328) but the lowest win rate (37%)** — high risk, high reward
2. **Traders execute 6x more trades on Extreme Fear days** (1,528/day) compared to Greed days (260/day)
3. **Low leverage traders earn 2x more** than high leverage traders ($409k vs $231k avg PnL)

---

## 📬 Contact

Feel free to open an issue or reach out if you have questions about the analysis.
