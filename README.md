# Credit Risk Analysis: What Drives Loan Default
[README.md](https://github.com/user-attachments/files/35944597/README.md)
# Credit Risk Analysis — Exploratory Data Analysis

**Presenter:** Om Barde  
**Status:** Review of saved notebook results; independent reproduction pending.

## Overview

This project examines payment difficulty in consumer loan applications using Python-based exploratory data analysis (EDA), historical application summaries, correlation analysis and statistical hypothesis testing. The objective is to identify candidate risk signals and generate responsible lending recommendations for further validation, not to deploy an automated credit decision system.

## Data

The supplied notebook references three files:

| File | Purpose |
|---|---|
| `credit_risk_applicants.csv` | 307,511 current applications and 122 original columns |
| `credit_risk_previous_loans.csv` | 1,670,214 earlier applications; customer ID and contract status loaded |
| `credit_risk_metadata.csv` | Data dictionary for interpreting fields |

`TARGET = 1` denotes recorded payment difficulty; `TARGET = 0` denotes no recorded payment difficulty. This is the notebook's outcome definition, not necessarily a regulatory definition of default. Monetary values are reported in dataset units; the currency has not been independently verified.

## Workflow

1. Inspect dimensions, data types, class balance and metadata.
2. Clean missing values and unusual records: drop 48 sparse columns, retain external scores without imputation, fill missing occupations with `Unknown`, use selected median/mode imputations, flag the 365243 employment sentinel, remove four `XNA` gender records and cap income at the 99th percentile (472,500).
3. Engineer age, employment tenure, credit-to-income and annuity-to-income ratios, score averages and categorical bands.
4. Aggregate historical applications by `SK_ID_CURR` and left-join the summary to current applicants. Create `PREV_APPS`, `PREV_APPROVED`, `PREV_REFUSED`, `PREV_CANCELED`, `EVER_REFUSED` and `REFUSAL_RATE`.
5. Explore univariate distributions, group-level default rates, joint-segment heatmaps and Pearson correlations.
6. Perform six hypothesis tests and rank risk factors using eligible group-rate ratios.
7. Formulate candidate business actions and identify validation requirements.

The saved cleaned table has **307,507 rows × 79 columns**, and the historical join produces **307,507 × 85** before additional analysis features.

## Findings

| Metric | Saved result |
|---|---:|
| Payment-difficulty rate | 8.07% (24,825 / 307,507 cleaned rows) |
| Very low vs high external score | 28.24% vs 2.93% |
| Prior refusal vs no recorded refusal | 10.32% vs 6.98% |
| 10+ previous applications vs none | 9.93% vs 5.96% |
| Employment tenure 1–2 vs 10+ years | 11.42% vs 5.19% |
| Income 1.5–2L and credit 5–7.5L | 10.2% |
| Age 20–30 and low-skill laborers | 19.1% |

The external score has the largest eligible group risk gap (9.7×), followed by occupation (3.6×), age (2.3×) and tenure (2.2×). The gap is the highest group default rate divided by the lowest group default rate, considering groups with at least 1,000 records. It is not predictive-model feature importance.

### Correlation

The strongest negative correlations with `TARGET` are `EXT_SOURCE_3` (−0.18), `EXT_SOURCE_1` (−0.16), and `EXT_SOURCE_2` (−0.16). Age (−0.08) and tenure (−0.07) follow. Income (−0.02) has weak linear association. Credit and goods price are highly correlated (0.99); review redundancy before modeling.

### Hypothesis testing

Significance threshold: α = 0.05. The table transcribes saved notebook outputs.

| Hypothesis question | Method | Statistic | p-value | Decision |
|---|---|---:|---:|---|
| Do customers with payment difficulty earn less? | One-sided Welch t-test | −13.95 | 2.28e−44 | Reject H₀ |
| Does payment difficulty differ by gender? | Chi-square | 920.01 | 4.39e−202 | Reject H₀ |
| Is education associated with payment difficulty? | Chi-square | 1019.20 | 2.46e−219 | Reject H₀ |
| Does past refusal correspond to higher risk? | Two-proportion z-test | 31.85 | 6.58e−223 | Reject H₀ |
| Is the observed rate greater than an assumed 8.2% benchmark? | One-sided one-sample proportion z-test | −2.59 | 0.9951 | Fail to reject H₀ |
| Do external scores differ across eight occupations? | ANOVA; Kruskal–Wallis | F = 471.82; H = 3141.51 | 0.0 (numerical underflow) | Reject H₀ |

Levene's test detects unequal variances for income and occupation-score comparisons. Welch's test handles unequal variance; the Kruskal–Wallis result corroborates differences in score distributions across occupations. A failure to reject the benchmark hypothesis does not establish equivalence. The 8.2% benchmark is an assumption recorded in the notebook and has not been independently verified.

## Technologies

Python, Jupyter Notebook, pandas, NumPy, Matplotlib, seaborn, SciPy, statsmodels.

## Reproduce locally

Suggested repository structure (place the original files in these locations; the CSVs are not included with this README):

```text
credit-risk-eda/
├── README.md
├── data/
│   ├── credit_risk_applicants.csv
│   ├── credit_risk_previous_loans.csv
│   └── credit_risk_metadata.csv
├── notebooks/
│   └── credit_risk_eda(1).ipynb
└── reports/
    └── Credit_Risk_EDA_Om_Barde.pptx
```

From the repository root:

```bash
python -m pip install pandas numpy matplotlib seaborn scipy statsmodels jupyter
mkdir -p reports
cd notebooks
jupyter notebook
```

On Windows, create the `reports` folder manually or use `mkdir reports` from the repository root. Open the notebook and choose **Restart Kernel and Run All Cells**. The notebook uses relative `../data/` and `../reports/` paths; keep its working directory in `notebooks/`. Check all outputs and reconcile any changed results before presenting. Package versions were not pinned by the supplied notebook.

## Business recommendations

- Validate external score bands and affordability indicators on a held-out population before considering decision thresholds.
- Review previous refusals and verify existing obligations rather than automatically rejecting applicants.
- Evaluate model calibration, expected loss, false approvals and false rejections before policy deployment.
- Perform fairness and compliance checks; do not rely on gender or unvalidated demographic proxies for approval decisions.

## Limitations and next steps

- The raw CSVs were not supplied in this turn, so figures are transcribed from stored notebook outputs rather than independently rerun.
- Observational associations do not establish causation. Group comparisons may be confounded; small heatmap cells need count and uncertainty checks.
- The score mean uses available external scores, so missingness and comparability deserve additional review.
- Ratio features were calculated before income capping; decide whether to recompute them using capped income and document the choice.
- Check the previous-application bin boundaries and ensure labels accurately reflect included values.
- The 8.2% benchmark and monetary currency require source verification. Avoid claims about industry equivalence or regulatory compliance without it.
- Build and evaluate a predictive model only after validation and data leakage checks. No predictive performance or deployment results are claimed here.

## Sources and attribution

- Analysis: supplied `credit_risk_eda(1).ipynb`, including its saved code, outputs and charts. Notebook authorship has not been established.
- Reference presentation: supplied `presentation.pptx`, which credits Yuvraj Bidarkote.
- Om Barde is listed as presenter of the analysis review, not as the verified original author of the underlying notebook. Retain accurate contributor credits when publishing or submitting this work.
