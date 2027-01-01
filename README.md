# Full Stack AI: Machine Learning Projects

Four hands-on projects from the Full Stack AI course. Each one has a detailed problem statement, the dataset and a fully worked solution notebook.

## Projects

| # | Project | Question | Dataset | Solution |
|---|---|---|---|---|
| 1 | [Linear Regression](01-linear-regression-insurance-premium/) | What premium should this customer pay? | [CSV](01-linear-regression-insurance-premium/data/insurance_premium.csv) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/waveds/full-stack-ai-ml-projects/blob/main/01-linear-regression-insurance-premium/Solution_Insurance_Premium.ipynb) |
| 2 | [Logistic Regression](02-logistic-regression-customer-churn/) | Will this customer leave us? | [CSV](02-logistic-regression-customer-churn/data/telecom_churn.csv) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/waveds/full-stack-ai-ml-projects/blob/main/02-logistic-regression-customer-churn/Solution_Customer_Churn.ipynb) |
| 3 | [Decision Tree](03-decision-tree-employee-attrition/) | Who might resign, and what rules describe them? | [CSV](03-decision-tree-employee-attrition/data/hr_employee_attrition.csv) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/waveds/full-stack-ai-ml-projects/blob/main/03-decision-tree-employee-attrition/Solution_Attrition_Decision_Tree.ipynb) |
| 4 | [Random Forest](04-random-forest-employee-attrition/) | Can many trees do better than one? | [CSV](04-random-forest-employee-attrition/data/hr_employee_attrition.csv) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/waveds/full-stack-ai-ml-projects/blob/main/04-random-forest-employee-attrition/Solution_Attrition_Random_Forest.ipynb) |

Click a project name to read its problem statement. Projects 3 and 4 use the same data, so you can compare one tree with a whole forest.

## Lecture recordings and notes

Each folder has both the videos and the Colab notes.

| Topic | Lectures | Google Drive |
|---|---|---|
| Linear Regression | L01–L03 | [Open folder](https://drive.google.com/drive/folders/1CM5sUn6ZABVAKzrk93icqP0vmRFDEW8K) |
| Logistic Regression and Classification Metrics | L04–L06 | [Open folder](https://drive.google.com/drive/folders/1N6IPr2fJoz5no4dQELvOuYzj2zc_kEmw) |
| Decision Trees | L07–L11 | [Open folder](https://drive.google.com/drive/folders/1RUbt_qQdMCw4QiCyD_vBq5RJ7tPvEipR) |
| Ensemble Learning and Random Forest | L12 | [Open folder](https://drive.google.com/drive/folders/1jLpFHf8PPabgtfNFOnTjDQ--Qn5aWTiF) |
| Generative AI and LLM Foundations | L13–L15 | [Open folder](https://drive.google.com/drive/folders/1E2pxRAQIu_6xyRgzrTiLSHtO-FNz4yYk) |

Everything in one place: [full course folder](https://drive.google.com/drive/folders/1YNnXqxwdfUCtCn6MEYT7nGnmdVFlKfiW)

## How to use this

1. Watch the lectures for the topic.
2. Read the problem statement and try the tasks in your own notebook.
3. Open the solution in Colab, choose *Runtime → Run all*, and compare. The data loads by itself.
4. To keep your changes, choose *File → Save a copy in Drive*.

To run on your own computer: `pip install -r requirements.txt`, then open the notebook from inside its project folder.

## Concepts covered

- **Linear regression:** missing values, encoding, VIF, Ridge and Lasso, residuals, MAE, RMSE and R²
- **Logistic regression:** sigmoid, data leakage, class imbalance, confusion matrix, precision, recall, thresholds, odds ratios
- **Decision tree:** entropy, Gini, information gain, overfitting, pruning, tuning, reading a tree
- **Random forest:** bootstrap, bagging, out-of-bag score, feature sampling, tuning, permutation importance

## About the data

The datasets are for learning only. See the source note in each project. The predictions must not be used for real decisions about people.
