# Task 5: Exploratory Data Analysis (EDA)

**Dataset:** Wine Recognition dataset (`sklearn.datasets.load_wine`) — 178 wine samples, 3 cultivars, 13 chemical features.

## What's in this repo
- `Task5_EDA.ipynb` — full notebook: data loading, `.info()`/`.describe()`/`.value_counts()`, heatmap, pairplot, histograms, boxplots, scatterplot, written observations after each visual, and a summary of findings.
- `Task5_EDA_Report.pdf` — PDF report of findings with all charts and a summary section.
- `images/` — exported chart images used in the report.

## Steps followed
1. Loaded the dataset with pandas and checked structure with `.info()`, `.describe()`, `.value_counts()`.
2. Checked correlations with `sns.heatmap()` and relationships/class separation with `sns.pairplot()`.
3. Plotted histograms (univariate), boxplots and scatterplots (bivariate) to study distributions, skew, and outliers.
4. Wrote an observation after each visual, then compiled an overall summary of findings.

## Key findings
- No missing values; classes moderately imbalanced (59 / 71 / 48).
- `flavanoids`, `total_phenols`, and `od280/od315_of_diluted_wines` are highly correlated (multicollinearity risk).
- `flavanoids`, `proline`, and `color_intensity` best separate the wine classes.
- `malic_acid` and `proline` are right-skewed and would benefit from a log/Box-Cox transform.

## Tools
Python, Pandas, Matplotlib, Seaborn, scikit-learn (for the sample dataset), ReportLab (PDF generation).
