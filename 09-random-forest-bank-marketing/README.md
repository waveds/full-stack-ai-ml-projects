# Project 9: Choose Whom to Call with a Random Forest

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/waveds/full-stack-ai-ml-projects/blob/main/09-random-forest-bank-marketing/Solution_Bank_Marketing.ipynb)

**Files:** [dataset](data/bank_marketing.csv) · [solution notebook](Solution_Bank_Marketing.ipynb) · [lecture recordings and notes, L12 and L16](https://drive.google.com/drive/folders/1jLpFHf8PPabgtfNFOnTjDQ--Qn5aWTiF)

## Background

A bank sells term deposits by telephone. Only about 11% of calls succeed, so most calls cost money and annoy customers.

The marketing team can call only part of the list. It wants the customers sorted from most to least likely to say yes, and it wants to know if the model will still work **next month**.

## Problem statement

Build a random forest that ranks customers by their probability of opening a term deposit. Measure how many buyers the bank reaches with fewer calls, and test the model on **later** customers. This is **supervised learning, binary classification with imbalanced classes**.

**Questions to answer**

1. Which column cannot be known before the call?
2. How does a forest compare with a single tree as the depth grows?
3. If the bank calls only the top 20%, what share of the buyers does it reach?
4. Does the model still work on customers from a later period?

## Dataset

41,188 rows, 21 columns, in time order from May 2008 to November 2010. There are no empty cells, but some values are the word `unknown`.

| Column | Meaning |
|---|---|
| `age`, `job`, `marital`, `education` | Customer details |
| `default`, `housing`, `loan` | Has credit in default, a housing loan or a personal loan |
| `contact`, `month`, `day_of_week` | How and when the customer was last called |
| `duration` | Length of the call in seconds. **Think carefully before you use it** |
| `campaign` | Number of calls to this customer in this campaign |
| `pdays` | Days since the last call of an earlier campaign. 999 = never called before |
| `previous`, `poutcome` | Number of earlier calls, and the earlier result |
| `emp_var_rate`, `cons_price_idx`, `cons_conf_idx`, `euribor3m`, `nr_employed` | Economic indicators at that time |
| `subscribed` | **Target.** yes = opened a term deposit |

**Source:** S. Moro, P. Rita and P. Cortez, *Bank Marketing*, UCI Machine Learning Repository, [doi.org/10.24432/C5K306](https://doi.org/10.24432/C5K306). Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Column names were changed slightly. The customers are real but anonymous.

## Your tasks

1. **Inspect.** Find the leaking column, the hidden missing values and the special code 999.
2. **Explore** the success rate by job, contact type and earlier result.
3. **Compare** one tree and a forest at different depths. Explain the chart with bias and variance.
4. **Tune** the forest with the OOB score.
5. **Rank** the test customers and draw a gain chart.
6. **Measure** permutation importance. Which features describe the customer, and which describe the month?
7. **Test on the future:** train on the first 80% of the rows and test on the last 20%.
8. **Recommend** how the bank should use the model.

## What a good solution looks like

ROC-AUC of at least 0.78 on a random split without `duration`, a gain chart, and an honest comparison with the future test.

## What to submit

- A Colab notebook that runs from top to bottom without errors
- A short summary (five to ten lines) that a manager could understand: what you found, how good the model is, and what you recommend

## Hints

- A ROC-AUC above 0.90 means that you probably used `duration`.
- A random split mixes past and future.

## Reference result (spoiler)

<details><summary>Show the result of the solution notebook</summary>

ROC-AUC **0.82** on a random split. Calling the top 20% reaches about **66%** of the buyers. On later customers ROC-AUC falls to **0.73**, which is the more realistic number.

</details>
