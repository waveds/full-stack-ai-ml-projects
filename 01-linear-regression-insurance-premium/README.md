# Project 1: Predict Insurance Premiums with Linear Regression

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/waveds/full-stack-ai-ml-projects/blob/main/01-linear-regression-insurance-premium/Solution_Insurance_Premium.ipynb)

**Files:** [dataset](data/insurance_premium.csv) · [solution notebook](Solution_Insurance_Premium.ipynb) · [lecture recordings and notes, L01–L03](https://drive.google.com/drive/folders/1CM5sUn6ZABVAKzrk93icqP0vmRFDEW8K)

## Background

A health insurance company sets premiums by hand. Agents quote different prices for similar customers, which loses business when the price is too high and loses money when it is too low.

The company has records of 2,500 customers with the premium each one pays. It wants a model that gives a fair, consistent and **explainable** first quote.

## Problem statement

Build a linear regression model that predicts `annual_premium` from a customer's details, and explain which factors raise or lower it. This is **supervised learning, regression**: the target is a number.

**Questions to answer**

1. How much does smoking change the premium, if everything else stays the same?
2. Which health and lifestyle factors matter, and which hardly matter?
3. How far off is a typical prediction?
4. For which customers should a human check the quote?

## Dataset

2,500 rows, 12 columns. Six columns have missing values.

| Column | Meaning |
|---|---|
| `age` | Age in years |
| `sex` | male or female |
| `bmi` | Body mass index. Contains a few impossible values |
| `children` | Number of children |
| `smoker` | yes or no |
| `region` | northeast, northwest, southeast or southwest |
| `exercise_freq` | none, occasional or regular |
| `chronic_conditions` | Number of long-term conditions |
| `annual_income` | Yearly income |
| `blood_pressure` | Blood pressure reading |
| `cholesterol` | Cholesterol reading |
| `annual_premium` | **Target.** Premium paid per year |

**Source:** Course dataset. Its original source is not recorded, and the file gives no currency or units, so none are stated here.

## Your tasks

1. **Clean.** Count missing values and duplicates. Find the impossible BMI values and decide what to do with them.
2. **Explore.** Plot the premium. Compare smokers with non-smokers. Check correlations.
3. **Split** into 80% train and 20% test *before* filling gaps or scaling.
4. **Prepare.** Fill missing values, one-hot encode categories, scale numbers.
5. **Check multicollinearity** with VIF.
6. **Train** linear regression. Compare it with Ridge, Lasso and a model that always predicts the average.
7. **Evaluate** with MAE, RMSE and R², on train and test.
8. **Check assumptions** with residual plots and a Q-Q plot.
9. **Explain** the coefficients and price one new customer.

## What a good solution looks like

R² of at least 0.75 on the test set, train and test R² close together, and a clear explanation of the top three factors.

## What to submit

- A Colab notebook that runs from top to bottom without errors
- A short summary (five to ten lines) that a manager could understand: what you found, how good the model is, and what you recommend

## Hints

- Why might RMSE be much larger than MAE?
- If you scale a feature, its coefficient means "change per standard deviation".

## Reference result (spoiler)

<details><summary>Show the result of the solution notebook</summary>

R² **0.82** and MAE about **1,940** on the test set (always predicting the average: MAE about 6,030). Smoking is the largest driver, adding about 14,000 a year.

</details>
