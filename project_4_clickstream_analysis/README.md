# Project 4 — Online Shopping Clickstream & Customer Behaviour Analysis

Exploratory Data Analysis of e-commerce website clickstream logs (April–August 2008) using Python, Pandas, NumPy, Matplotlib, and Seaborn.

## Dataset
- **Name:** UCI Clickstream Data for Online Shopping (`e-shop clothing 2008.csv`)
- **Source:** https://archive.ics.uci.edu/dataset/553/clickstream+data+for+online+shopping
- **Local File:** `data/e-shop clothing 2008.csv` (165,474 rows, 14 columns)

## Questions Investigated
- Most popular product categories, clothing models, and colours
- Price differences across categories and website pages
- Top countries by click activity
- Effect of screen photo location and model photography style
- Session length (browsing depth) and outlier patterns
- Daily and monthly click volume trends

*(Note: This dataset logs clicks only and does not include a checkout/purchase flag, so conversion rate cannot be directly measured.)*

## Files
- `eda.ipynb` — Complete executed EDA notebook with cleaning, 17 visualisations, insights, recommendations, and limitations.
- `report.pdf` — Concise 5-page EDA findings report.
- `presentation.pptx` — 7-slide summary presentation.
- `data/e-shop clothing 2008.csv` — Dataset file.
- `data/e-shop clothing 2008 data description.txt` — Official code mappings.

## How to Run
```bash
jupyter notebook eda.ipynb
```
