# Project 3 — Bank Marketing Campaign Analysis

Exploratory Data Analysis of direct phone marketing campaigns promoting bank term deposits using Python, Pandas, NumPy, Matplotlib, and Seaborn.

## Dataset
- **Name:** UCI Bank Marketing Dataset (`bank-full.csv`)
- **Source:** https://archive.ics.uci.edu/dataset/222/bank+marketing
- **Local File:** `data/bank-full.csv` (45,211 rows, 17 columns)

## Questions Investigated
- Overall term deposit subscription percentage (`y = yes`)
- Subscription rates by age, job type, education level, and marital status
- Account balance differences between subscribers and non-subscribers
- Impact of contact frequency (`campaign`), communication method, and previous outcome (`poutcome`)
- Monthly contact volume vs subscription rate trends
- Cross-tab segmentation (Job vs Education)

## Files
- `eda.ipynb` — Complete executed EDA notebook with cleaning, 17 visualisations, insights, recommendations, and limitations.
- `report.pdf` — Concise 5-page EDA findings report.
- `presentation.pptx` — 7-slide summary presentation.
- `data/bank-full.csv` — Dataset file.

## How to Run
```bash
jupyter notebook eda.ipynb
```
