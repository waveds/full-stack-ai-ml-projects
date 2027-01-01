# Linear Regression: 50 Multiple-Choice Questions

Based on lectures L01–L03. Each question has **one** correct answer. The code in brackets is the lecture to revise if you get it wrong.

[Lecture recordings and notes](https://drive.google.com/drive/folders/1CM5sUn6ZABVAKzrk93icqP0vmRFDEW8K) · [All projects and quizzes](../README.md)

**Score guide:** 45–50 excellent · 35–44 good, revise the topics you missed · below 35 watch the lectures again

**1. What type of problem is predicting an insurance premium in rupees?** (L01)

- A. Binary classification
- B. Multi-class classification
- C. Clustering
- D. Regression

<details><summary>Show answer</summary>

**D.** Regression. The target is a number, so it is regression.

</details>

**2. Why is linear regression called supervised learning?** (L01)

- A. It groups similar rows together
- B. It needs no target column
- C. The training data includes the correct answers
- D. A teacher checks each prediction while the model is training

<details><summary>Show answer</summary>

**C.** The training data includes the correct answers. Supervised means that each training row has a known target.

</details>

**3. In y = w0 + w1x1 + w2x2, what is w0?** (L01)

- A. The learning rate
- B. The weight of x1
- C. The error
- D. The intercept

<details><summary>Show answer</summary>

**D.** The intercept. w0 is the prediction when all features are zero.

</details>

**4. A model is premium = 2000 + 300 × age. What does it predict for age 40?** (L01)

- A. 10,000
- B. 15,000
- C. 12,000
- D. 14,000

<details><summary>Show answer</summary>

**D.** 14,000. 2000 + 300 × 40 = 14,000.

</details>

**5. Which encoding suits an ordered category such as low, medium, high?** (L01)

- A. Random numbers
- B. Label (ordinal) encoding
- C. No encoding at all
- D. One-hot encoding only

<details><summary>Show answer</summary>

**B.** Label (ordinal) encoding. The numbers 0, 1, 2 keep the natural order.

</details>

**6. Which encoding suits `region` with four unordered values?** (L01)

- A. One-hot encoding
- B. Min-max scaling
- C. Standard scaling
- D. Ordinal encoding 0 to 3

<details><summary>Show answer</summary>

**A.** One-hot encoding. Numbering the regions would invent an order that does not exist.

</details>

**7. What does one-hot encoding do?** (L01)

- A. Replaces categories with their rank
- B. Removes rare categories
- C. Creates a 0/1 column for each category
- D. Scales values to between 0 and 1

<details><summary>Show answer</summary>

**C.** Creates a 0/1 column for each category. Each new column says whether the row belongs to that category.

</details>

**8. What is target encoding?** (L01)

- A. Giving each category a number in alphabetical order, starting from zero
- B. Scaling the target to mean 0
- C. Replacing a category with the average target value for it
- D. Dropping the target column

<details><summary>Show answer</summary>

**C.** Replacing a category with the average target value for it. It keeps one column even if there are many categories, but it can leak the target if done carelessly.

</details>

**9. Why can one-hot encoding be a problem for a column with 500 different cities?** (L01)

- A. It makes all values negative
- B. It adds hundreds of columns
- C. It removes the target
- D. It only works with two categories

<details><summary>Show answer</summary>

**B.** It adds hundreds of columns. Many columns make the model slower and easier to overfit.

</details>

**10. What does StandardScaler do to a feature?** (L01)

- A. Converts it to categories
- B. Removes its outliers
- C. Gives it mean 0 and standard deviation 1
- D. Gives it minimum 0 and maximum 1, whatever its original range

<details><summary>Show answer</summary>

**C.** Gives it mean 0 and standard deviation 1. It subtracts the mean and divides by the standard deviation.

</details>

**11. What range does min-max scaling normally produce on the training data?** (L01)

- A. 0 to 1
- B. Mean 0, no fixed range
- C. -1 to 1
- D. 0 to 100

<details><summary>Show answer</summary>

**A.** 0 to 1. The smallest value becomes 0 and the largest becomes 1.

</details>

**12. A feature has mean 50 and standard deviation 10. What is the standardised value of 70?** (L01)

- A. 7
- B. 20
- C. 0.7
- D. 2

<details><summary>Show answer</summary>

**D.** 2. (70 − 50) / 10 = 2.

</details>

**13. Why do we scale features before comparing the size of coefficients?** (L01)

- A. So that they are on the same scale
- B. To make all coefficients positive
- C. To remove the intercept
- D. To increase the number of rows

<details><summary>Show answer</summary>

**A.** So that they are on the same scale. Otherwise a coefficient depends on the unit, such as metres or kilometres.

</details>

**14. What is the correct order?** (L01)

- A. Scale only the test set
- B. Split the data, then fit the scaler on train only
- C. Fit the scaler on all data, then split
- D. Fit one scaler on train and another on test

<details><summary>Show answer</summary>

**B.** Split the data, then fit the scaler on train only. Fitting on all data leaks information from the test set.

</details>

**15. How should the test set be scaled?** (L01)

- A. With the mean and standard deviation calculated from the test set
- B. It should never be scaled
- C. With the mean and standard deviation of the training set
- D. With the mean of the target

<details><summary>Show answer</summary>

**C.** With the mean and standard deviation of the training set. The test set must go through exactly the same transformation as the training set.

</details>

**16. In 5-fold cross-validation, how many times is the model trained?** (L01)

- A. 4
- B. 1
- C. 5
- D. 25

<details><summary>Show answer</summary>

**C.** 5. Each fold is used once for validation, so there are five trainings.

</details>

**17. In 5-fold cross-validation, what share of the training data is used for validation each time?** (L01)

- A. 50%
- B. 80%
- C. 20%
- D. 5%

<details><summary>Show answer</summary>

**C.** 20%. One fold in five is 20%.

</details>

**18. What is the main purpose of the validation set?** (L01)

- A. To increase the training accuracy
- B. To compare models and settings before the final test
- C. To replace missing values
- D. To give the model additional rows to learn its weights from

<details><summary>Show answer</summary>

**B.** To compare models and settings before the final test. The test set is kept for the final check only.

</details>

**19. K-fold scores are 0.91, 0.60, 0.89, 0.62 and 0.90. What does this suggest?** (L01)

- A. The model is stable and ready to be used in production now
- B. The data needs no cleaning
- C. The performance depends strongly on which rows are used
- D. The test set has leaked

<details><summary>Show answer</summary>

**C.** The performance depends strongly on which rows are used. A large spread between folds means that the result is not stable.

</details>

**20. What does a Pearson correlation of -0.9 mean?** (L01)

- A. A strong negative linear relationship
- B. That one variable causes the other
- C. A weak positive relationship
- D. No relationship

<details><summary>Show answer</summary>

**A.** A strong negative linear relationship. The sign gives the direction and the size gives the strength. It does not prove a cause.

</details>

**21. With Q1 = 20 and Q3 = 40, which value is an outlier by the 1.5 × IQR rule?** (L01)

- A. 45
- B. 10
- C. 75
- D. 65

<details><summary>Show answer</summary>

**C.** 75. The IQR is 20, so the upper limit is 40 + 30 = 70 and the lower limit is −10.

</details>

**22. Which value is usually safest for filling gaps in a strongly skewed numeric column such as income?** (L01)

- A. The mean
- B. The maximum
- C. The median
- D. Zero

<details><summary>Show answer</summary>

**C.** The median. The median is not pulled by a few very large values.

</details>

**23. Which of these is an assumption of linear regression?** (L02)

- A. The errors have constant spread
- B. All features are categorical
- C. The features are all independent of the target
- D. The target has only two values

<details><summary>Show answer</summary>

**A.** The errors have constant spread. This assumption is called homoscedasticity.

</details>

**24. What does a funnel shape in a residual plot show?** (L02)

- A. There is no multicollinearity
- B. The spread of the errors is not constant
- C. The model has explained all the variation in the target
- D. The target is categorical

<details><summary>Show answer</summary>

**B.** The spread of the errors is not constant. This is heteroscedasticity: errors grow or shrink with the prediction.

</details>

**25. A residual plot shows a clear U shape. What is the likely problem?** (L02)

- A. There are too few outliers
- B. The features are scaled
- C. The relationship is not linear
- D. The test set is too large

<details><summary>Show answer</summary>

**C.** The relationship is not linear. A pattern in the residuals means that the model has missed some structure.

</details>

**26. What is a residual?** (L02)

- A. Predicted value minus the mean
- B. The weight of a feature
- C. The square of R²
- D. Actual value minus predicted value

<details><summary>Show answer</summary>

**D.** Actual value minus predicted value. It is the error for one row.

</details>

**27. The actual value is 1,200 and the prediction is 1,500. What is the residual?** (L02)

- A. 300
- B. 0.8
- C. -300
- D. 2,700

<details><summary>Show answer</summary>

**C.** -300. 1,200 − 1,500 = −300, so the model predicted too much.

</details>

**28. What does a Q-Q plot check?** (L02)

- A. Whether the two target classes are equally common
- B. Whether the data has duplicates
- C. Whether features are scaled
- D. Whether the residuals are roughly normal

<details><summary>Show answer</summary>

**D.** Whether the residuals are roughly normal. Points close to the straight line suggest a normal distribution.

</details>

**29. What is multicollinearity?** (L02)

- A. Features that are strongly related to the target column
- B. Features that are strongly related to each other
- C. A model with many rows
- D. Errors that follow a normal curve

<details><summary>Show answer</summary>

**B.** Features that are strongly related to each other. It makes individual coefficients unstable and hard to interpret.

</details>

**30. What does VIF measure?** (L02)

- A. How well all the features together explain the target column
- B. How well one feature is explained by the other features
- C. The number of outliers
- D. The learning speed

<details><summary>Show answer</summary>

**B.** How well one feature is explained by the other features. VIF = 1 / (1 − R²), where R² comes from predicting that feature from the others.

</details>

**31. Predicting feature X1 from the other features gives R² = 0.9. What is its VIF?** (L02)

- A. 0.9
- B. 1.9
- C. 90
- D. 10

<details><summary>Show answer</summary>

**D.** 10. 1 / (1 − 0.9) = 10.

</details>

**32. What is the smallest possible VIF?** (L02)

- A. 1
- B. 10
- C. -1
- D. 0

<details><summary>Show answer</summary>

**A.** 1. If the other features explain nothing, R² = 0 and VIF = 1 / 1 = 1.

</details>

**33. When does VIF become infinite?** (L02)

- A. When the data is scaled
- B. When a feature is an exact combination of the others
- C. When the target is constant
- D. When a feature has no relationship at all with the others

<details><summary>Show answer</summary>

**B.** When a feature is an exact combination of the others. Then R² = 1 and the formula divides by zero.

</details>

**34. Which rule did we use in class for VIF?** (L02)

- A. Drop a feature when VIF is below 1
- B. Drop all features with VIF above 1
- C. Keep only the features whose VIF is higher than 10
- D. Consider dropping a feature when VIF is 10 or more

<details><summary>Show answer</summary>

**D.** Consider dropping a feature when VIF is 10 or more. 10 is a common limit. Above 5 is often treated as a warning.

</details>

**35. Several features have a high VIF. What is the best way to drop them?** (L02)

- A. Only the target
- B. One at a time, recalculating VIF each time
- C. All of them at once, without recalculating anything
- D. Alphabetically

<details><summary>Show answer</summary>

**B.** One at a time, recalculating VIF each time. Removing one feature changes the VIF of the others.

</details>

**36. Why do we use `drop_first=True` in one-hot encoding for linear regression?** (L02)

- A. To delete the first row
- B. To avoid the dummy variable trap
- C. To make the model non-linear
- D. To remove missing values

<details><summary>Show answer</summary>

**B.** To avoid the dummy variable trap. All the dummy columns together always add up to 1, which is perfect multicollinearity.

</details>

**37. What does a p-value below 0.05 for a coefficient suggest?** (L02)

- A. The feature explains exactly 5% of the target
- B. The feature is useless
- C. The model is overfitting
- D. The effect is unlikely to be just chance

<details><summary>Show answer</summary>

**D.** The effect is unlikely to be just chance. It is evidence against "the true coefficient is zero". It does not measure how big the effect is.

</details>

**38. Why might you use `statsmodels` as well as scikit-learn?** (L02)

- A. It reports p-values and confidence intervals
- B. It removes outliers automatically
- C. It always gives more accurate predictions
- D. It needs no data

<details><summary>Show answer</summary>

**A.** It reports p-values and confidence intervals. scikit-learn focuses on prediction. statsmodels also gives a statistical summary.

</details>

**39. Train R² is 0.95 and test R² is 0.55. What is this?** (L03)

- A. Perfect calibration
- B. Underfitting
- C. A good fit
- D. Overfitting

<details><summary>Show answer</summary>

**D.** Overfitting. The model learned the training data but does not generalise.

</details>

**40. Train R² is 0.30 and test R² is 0.29. What is this?** (L03)

- A. Underfitting
- B. Overfitting
- C. A good fit
- D. Data leakage

<details><summary>Show answer</summary>

**A.** Underfitting. Both scores are low, so the model is too simple or lacks useful features.

</details>

**41. Which method can set some coefficients to exactly zero?** (L03)

- A. Ridge (L2)
- B. Ordinary least squares
- C. StandardScaler
- D. Lasso (L1)

<details><summary>Show answer</summary>

**D.** Lasso (L1). This is why Lasso is also used for feature selection.

</details>

**42. What does Ridge (L2) do?** (L03)

- A. Removes rows with large errors
- B. Shrinks coefficients towards zero, usually without reaching it
- C. Increases all coefficients
- D. Sets the less important coefficients to exactly zero every time

<details><summary>Show answer</summary>

**B.** Shrinks coefficients towards zero, usually without reaching it. It adds a penalty on the squared coefficients.

</details>

**43. What is Elastic Net?** (L03)

- A. A model that averages many trees
- B. A mix of the L1 and L2 penalties
- C. A type of neural network
- D. A way to scale features

<details><summary>Show answer</summary>

**B.** A mix of the L1 and L2 penalties. `l1_ratio` controls how much of each penalty is used.

</details>

**44. What happens when `alpha` in Ridge becomes very large?** (L03)

- A. The coefficients become very small and the model may underfit
- B. The model always overfits
- C. The penalty disappears and it becomes ordinary linear regression
- D. The number of features grows

<details><summary>Show answer</summary>

**A.** The coefficients become very small and the model may underfit. A strong penalty makes the model too simple. With alpha = 0 it would be ordinary linear regression.

</details>

**45. A plain linear model has train R² 0.88 and test R² 0.88. What will Ridge probably do?** (L03)

- A. Double the R²
- B. Give almost the same result
- C. Remove all features
- D. Cause severe overfitting

<details><summary>Show answer</summary>

**B.** Give almost the same result. Regularisation cures overfitting, and here there is none.

</details>

**46. What does R² = 0.82 mean?** (L03)

- A. The model explains 82% of the variation in the target
- B. The average error is 18%
- C. 82% of the predictions are exactly equal to the actual value
- D. The correlation is 0.82

<details><summary>Show answer</summary>

**A.** The model explains 82% of the variation in the target. R² compares the model's errors with those of always predicting the mean.

</details>

**47. The residual sum of squares is 20 and the total sum of squares is 100. What is R²?** (L03)

- A. 0.8
- B. 0.2
- C. 0.5
- D. 5

<details><summary>Show answer</summary>

**A.** 0.8. 1 − 20 / 100 = 0.8.

</details>

**48. Can R² be negative on a test set?** (L03)

- A. No, because R² is the square of a correlation value
- B. Only with Lasso
- C. Only if the target is negative
- D. Yes, if the model is worse than predicting the mean

<details><summary>Show answer</summary>

**D.** Yes, if the model is worse than predicting the mean. Despite its name, R² is 1 minus a ratio, and that ratio can be greater than 1.

</details>

**49. What happens to the training R² when you add a completely random feature?** (L03)

- A. It stays the same or rises slightly
- B. It always falls, because noise hurts the fit
- C. It becomes zero
- D. It becomes negative

<details><summary>Show answer</summary>

**A.** It stays the same or rises slightly. Ordinary least squares can always ignore the feature, so the training R² never falls. That is why adjusted R² is useful.

</details>

**50. With R² = 0.80, n = 101 rows and p = 20 features, what is adjusted R²?** (L03)

- A. 0.75
- B. 0.84
- C. 0.80
- D. 0.60

<details><summary>Show answer</summary>

**A.** 0.75. 1 − (1 − 0.80) × 100 / 80 = 0.75.

</details>

