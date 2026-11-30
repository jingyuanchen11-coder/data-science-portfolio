# CHEN JINGYUAN

Data Science Portfolio

## Project at a glance

**Purpose:** Test which California block-group characteristics are associated
with median house value and how well a simple regression model predicts unseen
values.

**Main finding:** Median income has the strongest positive relationship with
house value in this dataset, and the baseline model reaches a test R-squared of
0.651.

**Key limitation:** The analysis is observational, and house values are capped
at $500,001, so it cannot establish causation or reliably predict the most
expensive areas.

## About me

I am a data science and machine learning learner at the University of Macau. I
enjoy transforming raw data into clear, reproducible evidence through data
cleaning, exploratory analysis, visualization, and baseline modelling. This
portfolio documents both the results and the reasoning behind them.

[View my GitHub profile](https://github.com/jingyuanchen11-coder)

## Technical skills

| Area | Tools and practices |
|---|---|
| Programming and analysis | Python, SQL, pandas, NumPy |
| Visualization | Matplotlib, seaborn |
| Modelling | Linear regression, exploratory analysis, holdout evaluation |
| Reproducibility | Git, GitHub, Jupyter Notebook, virtual environments |
| Communication | Research questions, explanatory charts, technical documentation |

## Project showcase

### California Housing Price Analysis

**Research question:** Which block-group characteristics are most strongly
associated with median California house values, and how effectively can a
baseline regression model predict values for unseen block groups?

![Median income and median house value](assets/income_vs_house_value.png)

**Finding:** Median income had the strongest positive association with median
house value among the numeric variables (Pearson r = 0.688). This is an
observational association, not evidence that income alone causes higher house
prices.

![Model predictions compared with actual house values](assets/model_predictions.png)

**Model result:** A multiple linear regression achieved a test R-squared of
0.651, with a mean absolute error of about $49,333. Its error was substantially
lower than a median-only baseline, but the $500,001 price cap and concentrated
errors near that cap show that this is a baseline rather than a production
pricing system.

- [View the project code and full documentation](https://github.com/jingyuanchen11-coder/data-science-project)
- **Project status:** Completed
- **Dataset:** Aggregated 1990 California census block-group data, with no
  directly identifying personal information

## Coursework showcase

### Assignment 01: Diabetes Risk Preliminary Proposal

**Research question:** Are higher BMI, higher blood glucose, and less healthy
lifestyle habits associated with a higher probability of diabetes among adult
survey respondents?

![BMI and fasting glucose among adult survey participants](assets/assignment01-diabetes-risk.png)

This individual preliminary proposal plans an observational comparison across
two public health datasets, with explicit warnings against causal or clinical
claims.

The original preliminary figure has an inconsistent diabetes-status colour key
and is included for proposal traceability, not as a final analytical result.

- [View Assignment 01 repository](https://github.com/jingyuanchen11-coder/cisc7204-assignment-01-diabetes-proposal)
- **Status:** Preliminary proposal and exploratory figure

### Assignment 02: Diabetes Risk Indicators in Two U.S. Health Surveys

**Research question:** How do BMI and fasting glucose differ across recorded
diabetes-status groups, and are related lifestyle patterns consistent across
two survey datasets?

![BMI and fasting glucose distributions by diabetes status](assets/assignment02-diabetes-status.png)

This revised group proposal compares 1,850 respondents with no diabetes, 48
with borderline diabetes or prediabetes, and 19 with diabetes in the primary
processed sample. The diabetes and borderline groups have higher median
fasting glucose and BMI, but the groups are small and highly imbalanced.

- [View Assignment 02 repository](https://github.com/jingyuanchen11-coder/cisc7204-assignment-02-diabetes-proposal)
- **Status:** Revised proposal with initial descriptive results
- **Contributors:** CHEN JINGYUAN (MC649129), HE JIAXIN (MC651892)

## What I am improving next

I plan to strengthen this project with feature selection, cross-validation,
and a comparison against tree-based models. I also want to make the findings
easier to scan and ask a classmate to verify that the project purpose, main
result, and limitation are clear.

[View the peer-review feedback and corresponding improvement commit](https://github.com/jingyuanchen11-coder/data-science-portfolio/blob/main/FEEDBACK.md)

---

*Last updated: 30 November 2026*
