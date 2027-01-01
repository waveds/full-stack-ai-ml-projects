# Project 3: Predict Employee Attrition with a Decision Tree

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/waveds/full-stack-ai-ml-projects/blob/main/03-decision-tree-employee-attrition/Solution_Attrition_Decision_Tree.ipynb)

**Files:** [dataset](data/hr_employee_attrition.csv) · [solution notebook](Solution_Attrition_Decision_Tree.ipynb) · [lecture recordings and notes, L07–L11](https://drive.google.com/drive/folders/1RUbt_qQdMCw4QiCyD_vBq5RJ7tPvEipR)

## Background

Replacing an employee is expensive: hiring, training, and months before the new person is fully productive. HR usually finds out only when the resignation letter arrives.

HR wants to know early who may leave. Managers will only trust the model if they can **read its rules**.

## Problem statement

Build a decision tree that predicts `Attrition` and turn it into a few simple rules that a manager can understand. Show that you can recognise and control overfitting. This is **supervised learning, binary classification with imbalanced classes**.

**Questions to answer**

1. Which questions separate leavers from stayers best?
2. What does the tree look like, and what does each branch say?
3. How do you know whether the tree is overfitting?
4. How stable is the tree if the data changes a little?

## Dataset

1,470 rows, 35 columns, no missing values. Only 16% of the employees left.

| Column | Meaning |
|---|---|
| `Attrition` | **Target.** Yes = the employee left |
| `Age`, `Gender`, `MaritalStatus` | Personal details |
| `Department`, `JobRole`, `JobLevel` | Where they work and how senior they are (1 to 5) |
| `MonthlyIncome`, `DailyRate`, `HourlyRate`, `MonthlyRate`, `PercentSalaryHike`, `StockOptionLevel` | Pay and benefits |
| `OverTime`, `BusinessTravel`, `DistanceFromHome` | Workload, travel and commute |
| `Education`, `EducationField` | Level (1 to 5) and subject |
| `EnvironmentSatisfaction`, `JobSatisfaction`, `RelationshipSatisfaction`, `WorkLifeBalance`, `JobInvolvement` | Survey ratings from 1 (low) to 4 (high) |
| `NumCompaniesWorked`, `TotalWorkingYears`, `TrainingTimesLastYear`, `PerformanceRating` | Career history and rating |
| `YearsAtCompany`, `YearsInCurrentRole`, `YearsSinceLastPromotion`, `YearsWithCurrManager` | Time in the company, role and team |
| `EmployeeNumber` | An ID. Do not use it as a feature |
| `EmployeeCount`, `Over18`, `StandardHours` | The same value in every row. Drop them |

**Source:** This is the widely used *IBM HR Analytics Employee Attrition* dataset. IBM created it as **fictional** data, so no real employees are described.

## Your tasks

1. **Inspect.** Find the constant columns and the ID column, and drop them.
2. **Explore** attrition by overtime, job level and marital status.
3. **Calculate by hand** the entropy, Gini and information gain of at least three possible first splits.
4. **Prepare.** One-hot encode the text columns. Why is scaling not needed?
5. **Train** a tree with no limits and compare train and test scores.
6. **Plot** the training and validation score for different depths.
7. **Tune** `max_depth`, `min_samples_leaf` and `ccp_alpha` with cross-validation.
8. **Evaluate** with precision, recall, F1 and ROC-AUC.
9. **Explain.** Draw the tree and write three rules in plain English.
10. **Test stability** by training on different samples.

## What a good solution looks like

Recall of at least 0.50, a much smaller gap between train and test than the unlimited tree, and rules that a non-technical person can follow.

## What to submit

- A Colab notebook that runs from top to bottom without errors
- A short summary (five to ten lines) that a manager could understand: what you found, how good the model is, and what you recommend

## Hints

- A model that always says "stays" is already 84% accurate.
- Score the search by ROC-AUC or recall, not accuracy.

## Reference result (spoiler)

<details><summary>Show the result of the solution notebook</summary>

ROC-AUC **0.71** and recall **0.53**, against 0.54 and 0.25 for the unlimited tree. Few working years, overtime and low income appear near the top of the tree.

</details>
