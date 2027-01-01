# Project 7: Predict Credit Card Default with Logistic Regression

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/waveds/full-stack-ai-ml-projects/blob/main/07-logistic-regression-credit-card-default/Solution_Credit_Card_Default.ipynb)

**Files:** [dataset](data/credit_card_default.csv) · [solution notebook](Solution_Credit_Card_Default.ipynb) · [lecture recordings and notes, L04–L06](https://drive.google.com/drive/folders/1N6IPr2fJoz5no4dQELvOuYzj2zc_kEmw)

## Background

A bank loses money when customers stop paying their credit card bills. If it can spot the risk one month early, it can send a reminder or offer a payment plan, which is better for the bank and for the customer.

The risk team needs a **probability**, not just a yes or no, and regulators expect that every decision can be explained.

## Problem statement

Build a logistic regression model that estimates the probability that a customer defaults next month. Choose the decision threshold from the **cost** of each mistake. This is **supervised learning, binary classification with imbalanced classes**.

**Questions to answer**

1. Which payment habits are the strongest warning signs?
2. When the model says 30%, do about 30% of those customers really default?
3. If a missed default costs five times as much as a false alarm, what is the best threshold?
4. Is it necessary to use sex, age or marital status?

## Dataset

30,000 rows, 25 columns, no missing values. About 22% of customers default. Some category codes are **not** explained by the source.

| Column | Meaning |
|---|---|
| `id` | An ID. Do not use it as a feature |
| `credit_limit` | Credit limit in New Taiwan dollars |
| `sex`, `education`, `marriage`, `age` | Personal details. Sex: 1 = male, 2 = female. Education: 1 = graduate school, 2 = university, 3 = high school, 4 = other. Marriage: 1 = married, 2 = single, 3 = other |
| `pay_status_sep` to `pay_status_apr` | Payment status in each month of 2005. 1 = one month late, 2 = two months late, and so on. 0 or below = not late |
| `bill_sep` to `bill_apr` | Bill amount in each month |
| `paid_sep` to `paid_apr` | Amount paid in each month |
| `default` | **Target.** 1 = missed the payment in the following month |

**Source:** I.-C. Yeh, *Default of Credit Card Clients*, UCI Machine Learning Repository, [doi.org/10.24432/C55S3H](https://doi.org/10.24432/C55S3H). Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Column names were changed to make them readable. The data describes real but anonymous customers in Taiwan in 2005.

## Your tasks

1. **Clean.** Check for duplicates *after* dropping the ID. Find the unexplained codes.
2. **Explore** the default rate by payment status and credit limit.
3. **Create features** that a risk team understands, such as the number of late months.
4. **Split** with `stratify` and scale inside a pipeline.
5. **Train** and compare raw columns, your own features, and your features plus personal details.
6. **Check calibration.** What does `class_weight="balanced"` do to the probabilities?
7. **Choose a threshold** by cost, using cross-validation on the training data.
8. **Explain** the model with odds ratios.
9. **Turn** the probabilities into low, medium and high risk bands with an action for each.

## What a good solution looks like

ROC-AUC of at least 0.75, a threshold justified by cost, and a clear explanation of why accuracy is the wrong measure.

## What to submit

- A Colab notebook that runs from top to bottom without errors
- A short summary (five to ten lines) that a manager could understand: what you found, how good the model is, and what you recommend

## Hints

- Six bill columns that are nearly copies do not help a linear model.
- The best threshold may make the accuracy go **down**.

## Reference result (spoiler)

<details><summary>Show the result of the solution notebook</summary>

ROC-AUC **0.76**. With a 5 to 1 cost ratio the best threshold is about **0.15**: recall rises from 0.34 to **0.72** and the cost per customer falls by about a quarter, while accuracy drops from 0.82 to 0.68.

</details>
