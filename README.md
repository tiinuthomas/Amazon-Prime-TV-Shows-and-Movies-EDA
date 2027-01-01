# Amazon Prime Video: TV Shows & Movies Analysis (EDA)

**Project type:** Exploratory Data Analysis &nbsp;|&nbsp; **Author:** Tinu Thomas

An end-to-end exploratory data analysis of the Amazon Prime Video catalogue available in the United
States: **9,868 titles** and about **124,000 cast and crew credits** sourced from JustWatch (with IMDb
and TMDb ratings). The goal is to understand content diversity, regional spread, trends over time and
ratings, and to turn these into content-strategy recommendations.

## Repository structure
```
Amazon-Prime-Video-EDA/
├── Amazon_Prime_Video_EDA.ipynb    # full analysis notebook (runs end to end, outputs included)
├── data/
│   ├── titles.csv                  # 9,871 titles x 15 columns
│   └── credits.csv                 # 124,235 credits x 5 columns
├── requirements.txt
└── README.md
```

## Approach
1. **Know the data** — shape, data types, duplicates, and a full missing-value check (with a heatmap).
2. **Data cleaning** — remove duplicates, turn the list-like `genres` / `production_countries` columns
   into real lists, handle missing values by meaning ("Not Rated", 0 seasons for movies, ratings left
   blank), flag runtime outliers (IQR), and add features (decade, primary genre/country, US flag, cast size).
3. **Visualisation (U-B-M)** — 15 charts across univariate, bivariate and multivariate analysis, each with
   a Why / Insights / Business Impact note.
4. **Hypothesis testing** — Mann-Whitney U and two Spearman correlations confirm the key findings.
5. **Solution and conclusion.**

## Key findings
- Movies make up 86% of the catalogue; shows just 14%.
- Drama and Comedy are the most common genres.
- About 60% of titles are from 2010 or later.
- The US leads production (54%), with India a strong second (10.9%).
- TV shows are rated far higher than movies (median IMDb 7.3 vs 5.9; statistically significant).
- Popularity and quality are largely independent.
- 66% of titles have no age certification.

## How to run
**Google Colab:** upload the notebook, upload `titles.csv` and `credits.csv`, then Runtime -> Run all.

**Locally:**
```bash
pip install -r requirements.txt
jupyter notebook Amazon_Prime_Video_EDA.ipynb
```

## Tools
Python · Pandas · NumPy · Matplotlib · Seaborn · SciPy · Google Colab
