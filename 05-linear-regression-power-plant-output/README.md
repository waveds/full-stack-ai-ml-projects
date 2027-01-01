# Project 5: Predict Power Plant Output with Linear Regression

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/waveds/full-stack-ai-ml-projects/blob/main/05-linear-regression-power-plant-output/Solution_Power_Plant_Output.ipynb)

**Files:** [dataset](data/power_plant_output.csv) · [solution notebook](Solution_Power_Plant_Output.ipynb) · [lecture recordings and notes, L01–L03](https://drive.google.com/drive/folders/1CM5sUn6ZABVAKzrk93icqP0vmRFDEW8K)

## Background

A combined cycle power plant sells electricity to the grid. Each day it must say in advance how much it can deliver. If it promises too much, it pays a penalty. If it promises too little, it loses income.

The output changes with the weather, because hot air is less dense and the gas turbine produces less power. The plant has hourly sensor readings from six years of full-load operation. The engineers want a model that they can check against their own knowledge.

## Problem statement

Build a linear regression model that predicts `power_output` in megawatts (MW) from four sensor readings, and explain what each reading does to the output. This is **supervised learning, regression**.

**Questions to answer**

1. How many MW does the plant lose for each extra degree of air temperature?
2. Which reading matters most when all are put on the same scale?
3. How large is a typical error, and what safety margin should the plant use?
4. Where does a straight line fit badly?

## Dataset

9,568 rows, 5 columns, no missing values. Look for duplicate rows.

| Column | Meaning |
|---|---|
| `ambient_temp` | Air temperature in °C |
| `exhaust_vacuum` | Vacuum in the steam condenser, in cm Hg |
| `ambient_pressure` | Air pressure in millibar |
| `humidity` | Relative humidity in % |
| `power_output` | **Target.** Net electrical output in MW |

**Source:** P. Tüfekci and H. Kaya, *Combined Cycle Power Plant*, UCI Machine Learning Repository, [doi.org/10.24432/C5002N](https://doi.org/10.24432/C5002N). Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Column names were changed to make them readable.

## Your tasks

1. **Clean.** Find and handle duplicate rows. Why do they matter for the test score?
2. **Explore.** Plot each reading against the output and describe the shape.
3. **Split** into 80% train and 20% test.
4. **Check multicollinearity** with VIF.
5. **Train** linear regression. Compare it with the average, with temperature alone, and with Ridge and Lasso.
6. **Interpret** the coefficients in real units.
7. **Compare R² and adjusted R²** after adding random columns.
8. **Check assumptions** with a residual plot and a Q-Q plot.
9. **Predict** the output for a cool, an average and a hot day.

## What a good solution looks like

Test R² of at least 0.90, train and test scores close together, and coefficients explained in MW per unit.

## What to submit

- A Colab notebook that runs from top to bottom without errors
- A short summary (five to ten lines) that a manager could understand: what you found, how good the model is, and what you recommend

## Hints

- Pressure has a strong correlation with output, but a small coefficient. Why?
- If Ridge and Lasso change nothing, ask what problem they are meant to solve.

## Reference result (spoiler)

<details><summary>Show the result of the solution notebook</summary>

R² **0.93**, MAE **3.6 MW** and RMSE **4.6 MW** on the test set. Each extra °C costs about **2 MW**. About 98% of predictions are within 10 MW.

</details>
