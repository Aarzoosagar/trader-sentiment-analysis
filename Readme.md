 Trader Performance vs Market Sentiment Analysis

 Overview
This project analyzes the relationship between **Bitcoin market sentiment (Fear vs Greed)** and **trader behavior and performance** on the Hyperliquid platform.  
The goal is to identify behavioral patterns and derive **actionable trading insights** based on sentiment regimes.

---

 Objective
- Understand how market sentiment impacts trader performance (PnL, volatility)
- Analyze changes in trader behavior across Fear and Greed periods
- Segment traders based on risk and activity
- Propose practical, data-backed strategy rules

---

 Datasets
1. Bitcoin Fear & Greed Index
   - Daily sentiment classification (Fear / Greed)
   - Columns include date, sentiment value, and classification

2. Hyperliquid Historical Trader Data
   - Trade-level data including account, trade size, direction, timestamps, and closed PnL

---

 Methodology
- Performed data cleaning and validation (missing values, duplicates)
- Converted and aligned timestamps at a **daily level**
- Merged sentiment data with trader data on date
- Computed key metrics:
  - Daily PnL per trader
  - Win rate
  - Trade frequency
  - Trade size (USD) as a risk proxy
  - Long/short bias
- Compared performance and behavior across sentiment regimes
- Segmented traders based on risk exposure

---

 Key Insights
- Fear periods exhibit higher volatility** in daily PnL compared to Greed periods
- Traders tend to increase activity during Greed regimes
- High-risk traders suffer larger drawdowns during Fear, while low-risk traders remain relatively stable

---

 Actionable Strategy Rules
1. **Risk Control During Fear**
   - Reduce position size or exposure for high-risk traders during Fear regimes

2. **Selective Aggression During Greed**
   - Allow higher trade frequency only for historically active traders during Greed periods

---

## Project Structure


---

## How to Run
pip install -r requirements.txt
jupyter notebook

