# AI Impact on the Job Market

Statistical analysis and machine learning project modelling AI's projected impact on employment, automation probability, and salary trends to 2030, using a ~3,000-record dataset.

## What's in the notebook

- Exploratory data analysis: job title distribution, salary distribution across automation-risk categories, AI exposure index vs. automation probability
- Data cleaning and null-value checks
- Classification models (Logistic Regression and Random Forest) predicting `Risk_Category` from job/salary/exposure features
- Model evaluation using accuracy, precision, recall, and confusion matrices

## Tech Stack

Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn

## ⚠️ Dataset note

This notebook expects a file at `data/AI_Impact_on_Jobs_2030.csv` with columns including `Job_Title`, `Risk_Category`, `Automation_Probability_2030`, `AI_Exposure_Index`, and `Average_Salary`.

The CSV bundled in `data/employee_stress_levels_dataset.csv` is a **different dataset** and will not work with this notebook as-is — it was included in the original submission folder but isn't the one the analysis actually uses. Locate the original `AI_Impact_on_Jobs_2030.csv` (e.g. from your university coursework files or Google Drive) and place it at `data/AI_Impact_on_Jobs_2030.csv` before running.

## Running It

1. Install dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter`
2. Place the correct dataset at `data/AI_Impact_on_Jobs_2030.csv` (see note above).
3. Launch with `jupyter notebook AI_impact_on_the_job_market.ipynb`.

(The original notebook was written in Google Colab with a Drive-mount step; this has been replaced with a local relative path so it runs anywhere.)

## Background

Built as an individual project for the AI & Machine Learning module of my BSc (Hons) Computer Science at Birmingham City University.
