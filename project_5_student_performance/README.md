# Project 5 — Student Performance & Academic Analytics

Exploratory Data Analysis of secondary school student grades in Mathematics and Portuguese using Python, Pandas, NumPy, Matplotlib, and Seaborn.

## Dataset
- **Name:** UCI Student Performance Dataset (`student-mat.csv` & `student-por.csv`)
- **Source:** https://archive.ics.uci.edu/dataset/320/student+performance
- **Local Files:** `data/student-mat.csv` (395 rows) and `data/student-por.csv` (649 rows)

## Questions Investigated
- Final grade (`G3`) distributions across Math and Portuguese
- Relationship between study time, past failures, absences, and final grades
- Impact of parental education (`Medu`, `Fedu`) and home internet access
- Grade differences by gender and extracurricular activities
- Grade progression (`G1` → `G2` → `G3`) and early prediction strength
- Outliers in school absences

## Files
- `eda.ipynb` — Complete executed EDA notebook with cleaning, 17 visualisations, insights, recommendations, and limitations.
- `report.pdf` — Concise 5-page EDA findings report.
- `presentation.pptx` — 7-slide summary presentation.
- `data/student-mat.csv`, `data/student-por.csv` — Dataset files.

## How to Run
```bash
jupyter notebook eda.ipynb
```
