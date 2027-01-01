# Project 2: Predict Customer Churn with Logistic Regression

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/waveds/full-stack-ai-ml-projects/blob/main/02-logistic-regression-customer-churn/Solution_Customer_Churn.ipynb)

**Files:** [dataset](data/telecom_churn.csv) · [solution notebook](Solution_Customer_Churn.ipynb) · [lecture recordings and notes, L04–L06](https://drive.google.com/drive/folders/1N6IPr2fJoz5no4dQELvOuYzj2zc_kEmw)

## Background

A telecom company is losing customers to competitors. Winning a new customer usually costs more than keeping an existing one, and the retention team can only call a limited number of people each week.

The company wants a list of the customers most likely to leave, and the reasons, so that it can act in time.

## Problem statement

Build a logistic regression model that estimates the **probability** that a customer will churn, choose a sensible decision threshold, and explain the main warning signs. This is **supervised learning, binary classification**.

**Questions to answer**

1. Which behaviours are warning signs?
2. Why is accuracy a misleading score for this problem?
3. Which is worse for the business: a missed churner or a false alarm?
4. If the team can call only 50 people, whom should it call?

## Dataset

5,700 rows, 20 columns, no missing values. **Warning: check carefully for duplicate rows before you split.**

| Column | Meaning |
|---|---|
| `Churn` | **Target.** 1 = left, 0 = stayed |
| `Account Length` | How long the account has existed |
| `Intl Plan` | 1 = has an international plan |
| `VMail Plan` | 1 = has a voicemail plan |
| `VMail Message` | Number of voicemail messages |
| `Day Mins` | Daytime minutes. `Day Calls` and `Day Charge` are the number of calls and the cost |
| `Eve Mins` | Evening minutes, with `Eve Calls` and `Eve Charge` |
| `Night Mins` | Night minutes, with `Night Calls` and `Night Charge` |
| `Intl Mins` | International minutes, with `Intl Calls` and `Intl Charge` |
| `CustServ Calls` | Calls to customer service |
| `State` | US state code |
| `Area Code` | A label, not a quantity |

**Source:** A widely used public teaching dataset on telecom churn, in the version used in class. The `Phone` column has been removed because it is an identifier and is not needed.

## Your tasks

1. **Clean.** Look for duplicates. In which class are they? What would happen if copies landed in both train and test?
2. **Explore** the churn rate by service calls, international plan and day minutes.
3. **Select features.** Find columns that carry the same information and keep one of each pair.
4. **Split** with `stratify`, then scale.
5. **Train** logistic regression, with and without `class_weight="balanced"`, and compare with a model that always says "stays".
6. **Evaluate** with a confusion matrix, precision, recall, F1 and ROC-AUC.
7. **Choose a threshold** using cross-validation on the training data, not the test set.
8. **Explain** the model with odds ratios.
9. **Deliver** a ranked list of the riskiest customers.

## What a good solution looks like

ROC-AUC of at least 0.80 and recall of at least 0.70 on a clean test set, with a threshold you can justify.

## What to submit

- A Colab notebook that runs from top to bottom without errors
- A short summary (five to ten lines) that a manager could understand: what you found, how good the model is, and what you recommend

## Hints

- Plot the churn rate for each number of service calls. Is the change gradual or sudden?
- A feature you create yourself may help a linear model.

## Reference result (spoiler)

<details><summary>Show the result of the solution notebook</summary>

ROC-AUC **0.86**, recall **0.81** and precision **0.53** on the de-duplicated data. Main warning signs: four or more service calls, an international plan and heavy daytime use.

</details>
