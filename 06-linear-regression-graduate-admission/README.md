# Project 6: Predict the Chance of Graduate Admission with Linear Regression

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/waveds/full-stack-ai-ml-projects/blob/main/06-linear-regression-graduate-admission/Solution_Graduate_Admission.ipynb)

**Files:** [dataset](data/graduate_admission.csv) · [solution notebook](Solution_Graduate_Admission.ipynb) · [lecture recordings and notes, L01–L03](https://drive.google.com/drive/folders/1CM5sUn6ZABVAKzrk93icqP0vmRFDEW8K)

## Background

An education company helps students apply to universities abroad. Students always ask the same two questions: *What are my chances?* and *What should I work on?* Counsellors answer from experience, so two counsellors may give different answers.

The company wants a tool for its website that estimates the chance of admission and shows which parts of the profile matter most.

## Problem statement

Build a linear regression model that predicts `chance_of_admit` from a student's profile. Use statistics (p-values, VIF and residual checks) to decide which factors really matter. This is **supervised learning, regression**.

**Questions to answer**

1. Which factors have a clear effect, and which add nothing new?
2. Are GRE, TOEFL and CGPA so similar that they disturb each other?
3. Does this data meet the assumptions of linear regression?
4. What should a student with a CGPA of 8.3 and a GRE score of 312 improve first?

## Dataset

500 rows, 9 columns, no missing values.

| Column | Meaning |
|---|---|
| `serial_no` | Row number. Do not use it as a feature |
| `gre_score` | GRE score, up to 340 |
| `toefl_score` | TOEFL score, up to 120 |
| `university_rating` | Rating of the university, 1 to 5 |
| `sop` | Strength of the statement of purpose, 1 to 5 |
| `lor` | Strength of the recommendation letters, 1 to 5 |
| `cgpa` | Undergraduate grade average, out of 10 |
| `research` | 1 = has research experience, 0 = has none |
| `chance_of_admit` | **Target.** Estimated chance of admission, 0 to 1 |

**Source:** A widely used public teaching dataset on graduate admissions, published by M. S. Acharya, A. Armaan and A. S. Antony (2019). Column names were changed to make them readable.

## Your tasks

1. **Clean.** Check the data and drop the column that is not a real feature.
2. **Explore** the distributions and the correlations.
3. **Split** into 80% train and 20% test, then scale using the training data only.
4. **Check VIF.** Compare the result with and without a constant.
5. **Fit** an OLS model with `statsmodels` and explain the coefficients, p-values and confidence intervals.
6. **Simplify** by removing the weakest feature, one at a time.
7. **Compare** with Ridge and Lasso.
8. **Test the assumptions:** mean of residuals, normality, constant spread, linearity.
9. **Advise** one student with a what-if calculation.

## What a good solution looks like

Test R² of at least 0.80, a simplified model that is about as accurate as the full one, and an honest statement about which assumptions fail.

## What to submit

- A Colab notebook that runs from top to bottom without errors
- A short summary (five to ten lines) that a manager could understand: what you found, how good the model is, and what you recommend

## Hints

- A high p-value does not prove that a feature is useless.
- If an assumption fails, say what it affects: the predictions, or the p-values?

## Reference result (spoiler)

<details><summary>Show the result of the solution notebook</summary>

R² **0.82** and MAE **0.043** on the test set. CGPA matters most, then GRE and TOEFL. `sop` and `university_rating` can be dropped. The residuals are **not** normal and their spread is **not** constant, so p-values are approximate.

</details>
