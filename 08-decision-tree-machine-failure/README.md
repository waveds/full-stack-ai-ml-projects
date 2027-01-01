# Project 8: Predict Machine Failure with a Decision Tree

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/waveds/full-stack-ai-ml-projects/blob/main/08-decision-tree-machine-failure/Solution_Machine_Failure.ipynb)

**Files:** [dataset](data/machine_failure.csv) · [solution notebook](Solution_Machine_Failure.ipynb) · [lecture recordings and notes, L07–L11](https://drive.google.com/drive/folders/1RUbt_qQdMCw4QiCyD_vBq5RJ7tPvEipR)

## Background

A factory runs milling machines day and night. An unexpected breakdown stops the line, and repairing in a hurry is expensive. Replacing parts too early is wasteful too.

The factory already records temperature, speed, torque and tool wear. The maintenance team wants **simple rules** that they can put on the control screen and check with their own experience.

## Problem statement

Build a decision tree that predicts `machine_failure` from the sensor readings and turn it into alarm rules. This is **supervised learning, binary classification with very imbalanced classes** (3.4% failures).

**Questions to answer**

1. Which columns must **not** be used, and why?
2. Can engineering knowledge create better features than the raw sensors?
3. How deep should the tree be?
4. Which three rules would you put on the control screen?

## Dataset

10,000 rows, 14 columns, no missing values. **Warning: some columns give the answer away.**

| Column | Meaning |
|---|---|
| `udi`, `product_id` | Identifiers. Do not use them as features |
| `type` | Product quality: L = low, M = medium, H = high |
| `air_temp_k`, `process_temp_k` | Air and process temperature in kelvin |
| `speed_rpm` | Rotational speed in revolutions per minute |
| `torque_nm` | Torque in newton metres |
| `tool_wear_min` | Minutes that the tool has been in use |
| `machine_failure` | **Target.** 1 = failure |
| `TWF`, `HDF`, `PWF`, `OSF`, `RNF` | Type of failure: tool wear, heat dissipation, power, overstrain, random |

**Source:** AI4I 2020 dataset by S. Matzka, *AI4I 2020 Predictive Maintenance Dataset*, UCI Machine Learning Repository, [doi.org/10.24432/C5HS5C](https://doi.org/10.24432/C5HS5C). Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Column names were changed to make them readable. The data is **synthetic**: it imitates a real milling machine.

## Your tasks

1. **Inspect** every column and decide which ones cause data leakage.
2. **Explore** where the failures lie on a plot of torque and speed.
3. **Create features:** power, temperature gap and strain (torque × tool wear).
4. **Calculate** the information gain of each feature for the first split.
5. **Split** with `stratify`.
6. **Plot** train and validation F1 for different depths.
7. **Tune** the tree with cross-validation, scored by F1.
8. **Compare** the tree with and without your new features.
9. **Explain.** Draw the tree and write the alarm rules in plain English.

## What a good solution looks like

Precision and recall both at least 0.75 on the test set, without using any leaking column, and rules that an engineer would accept.

## What to submit

- A Colab notebook that runs from top to bottom without errors
- A short summary (five to ten lines) that a manager could understand: what you found, how good the model is, and what you recommend

## Hints

- If your first model is almost perfect, look for leakage.
- Power in watts = torque × speed in rpm × 2π / 60.

## Reference result (spoiler)

<details><summary>Show the result of the solution notebook</summary>

Precision **0.95**, recall **0.84** and F1 **0.89** with only 10 leaves. Without the new features, F1 is 0.78 with 50 leaves. Main alarms: power too high or too low, poor cooling at low speed, and a worn tool under high torque.

</details>
