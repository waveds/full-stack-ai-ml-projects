# Project 4: Predict Employee Attrition with a Random Forest

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/waveds/full-stack-ai-ml-projects/blob/main/04-random-forest-employee-attrition/Solution_Attrition_Random_Forest.ipynb)

**Files:** [dataset](data/hr_employee_attrition.csv) · [solution notebook](Solution_Attrition_Random_Forest.ipynb) · [lecture recordings and notes, L12 and L16](https://drive.google.com/drive/folders/1jLpFHf8PPabgtfNFOnTjDQ--Qn5aWTiF)

## Background

In Project 3 the single tree gave readable rules, but it changed whenever the data changed a little. HR now wants **more reliable** risk scores for the same employees, even if the model is harder to read.

## Problem statement

Build a random forest on the same data and the same train/test split as Project 3. Show whether it is really better, and choose a threshold that finds more of the employees who will leave. This is **supervised learning, binary classification with imbalanced classes**.

**Questions to answer**

1. Why does averaging many weak trees give a better result than one tree?
2. Does adding more trees cause overfitting?
3. Which features matter most, and can you trust the importance chart?
4. What do you gain and lose compared with a single tree?

## Dataset

1,470 rows, 35 columns, no missing values. Only 16% of the employees left. It is the same file as in Project 3.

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

1. **Prepare** the data exactly as in Project 3, with the same split.
2. **Build bagging by hand:** train 25 trees on bootstrap samples and average them.
3. **Measure** the share of rows left out of each sample. Is it close to 37%?
4. **Train** `RandomForestClassifier` and read the OOB score.
5. **Plot** the score against the number of trees.
6. **Tune** `max_depth`, `min_samples_leaf` and `max_features` with randomized search.
7. **Handle the imbalance** with class weights, and explain the danger of using SMOTE before cross-validation.
8. **Choose a threshold** using cross-validation on the training data.
9. **Compare** built-in and permutation importance.
10. **Compare** the forest with the tree of Project 3 and recommend one.

## What a good solution looks like

A higher ROC-AUC than your Project 3 tree, recall of at least 0.40 at your chosen threshold, and a recommendation you can defend.

## What to submit

- A Colab notebook that runs from top to bottom without errors
- A short summary (five to ten lines) that a manager could understand: what you found, how good the model is, and what you recommend

## Hints

- Look at recall at the default threshold. Why is it so low?
- Tuning may not help much. If so, say so.

## Reference result (spoiler)

<details><summary>Show the result of the solution notebook</summary>

ROC-AUC **0.76**, against 0.71 for the tuned tree. At a threshold of 0.35, recall is **0.46** and precision **0.47**. Tuning did not beat the default forest's ROC-AUC (0.77); choosing the threshold mattered more.

</details>
