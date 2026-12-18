# Diabetes Risk Analytics

An exploratory Power BI and machine-learning project on survey-based diabetes indicators.

**Portfolio by [Hussain Ali](https://github.com/itshussainsprojects)**

## Project walkthrough

The project uses survey indicators to compare observed outcome rates, then checks whether different models rank cases similarly. It keeps the results exploratory and does not treat a risk score as a diagnosis. The figure below is an original notebook output, not a Power BI screenshot.

![Notebook chart: survey-based diabetes indicators by group](images/notebook-analysis-01.png)

## What it covers

- Explore outcomes across age groups and self-reported health indicators.
- Review model risk distributions and feature importance in aggregate.
- This is a retrospective portfolio exercise, not a diagnostic or clinical decision tool.

**Models compared:** Logistic regression, random forest and gradient boosting.

## What the analysis found

**Problem.** Survey indicators need to be compared before assuming any one variable can distinguish cases reliably.

**Approach.** Explore health and lifestyle indicators in an analysis sample, compare Logistic Regression, Random Forest and Gradient Boosting on a stratified 80/20 split, and summarize those aggregate patterns in Power BI.

**Evidence.** The stored run reports **0.831 ROC-AUC** for Gradient Boosting versus **0.827** for Logistic Regression. That small difference is a useful model-selection tradeoff, not evidence of a clinically better screening system. The data are observational and self-reported; no clinical validation was performed.

## Power BI report pages

- Overview
- ML Risk Analysis
- Lifestyle Factors

## Notebook analysis previews

The images below are exported analysis plots, not screenshots of Power BI.

![Notebook analysis output 1](images/notebook-analysis-01.png)

![Notebook analysis output 2](images/notebook-analysis-02.png)

## Repository contents

- [Analysis notebook](analysis/analysis.ipynb): Python data preparation, exploration, modelling and visualization. Saved notebook outputs were cleared from the source file.
- [Power BI report definitions](powerbi-report-source/definition): page and visual layouts exported from the original report. These are for inspection; the semantic model and data must be supplied separately to recreate a working report.

## Data and reproducibility

[Diabetes Health Indicators dataset](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset), derived from CDC BRFSS 2015.

No row-level datasets, cached Power BI model, saved credentials or local connection files are included. To rerun the notebook, supply the source data it expects and adjust data paths for your environment.
