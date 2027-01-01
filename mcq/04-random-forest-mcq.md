# Random Forest: 50 Multiple-Choice Questions

Based on lectures L12 and L16. Each question has **one** correct answer. The code in brackets is the lecture to revise if you get it wrong.

[Lecture recordings and notes](https://drive.google.com/drive/folders/1jLpFHf8PPabgtfNFOnTjDQ--Qn5aWTiF) · [All projects and quizzes](../README.md)

**Score guide:** 45–50 excellent · 35–44 good, revise the topics you missed · below 35 watch the lectures again

**1. What is an ensemble model?** (L12)

- A. A single model that is trained several times on the same data
- B. A model without training data
- C. A way to scale features
- D. A model that combines the answers of several models

<details><summary>Show answer</summary>

**D.** A model that combines the answers of several models. It works best when the combined models are different from each other.

</details>

**2. What are the base learners of a random forest?** (L12)

- A. Neural networks
- B. Clusters
- C. Linear regressions
- D. Decision trees

<details><summary>Show answer</summary>

**D.** Decision trees. A forest is made of many trees.

</details>

**3. Random forest is an example of which technique?** (L12)

- A. Bagging
- B. Stacking
- C. Boosting
- D. Regularisation

<details><summary>Show answer</summary>

**A.** Bagging. Its trees are trained independently and then combined.

</details>

**4. What does the word *bagging* stand for?** (L12)

- A. Balanced grouping
- B. Batch averaging graph
- C. Backward tagging
- D. Bootstrap aggregating

<details><summary>Show answer</summary>

**D.** Bootstrap aggregating. Draw bootstrap samples, train a model on each, then aggregate the answers.

</details>

**5. What is a bootstrap sample?** (L12)

- A. Rows drawn at random without replacement
- B. Only the rows of the rare class
- C. Rows drawn at random with replacement
- D. The first half of the rows

<details><summary>Show answer</summary>

**C.** Rows drawn at random with replacement. The same row can appear more than once.

</details>

**6. What does "with replacement" mean?** (L12)

- A. A wrong label is corrected
- B. Missing values are replaced
- C. A picked row is removed and cannot be picked again
- D. A picked row goes back and can be picked again

<details><summary>Show answer</summary>

**D.** A picked row goes back and can be picked again. That is why some rows repeat and others are left out.

</details>

**7. Where does the "random" in random forest come from?** (L12)

- A. Random predictions
- B. Random rows for each tree and random features at each split
- C. A random choice of the final answer
- D. Random labels for each row and a random final answer for each tree

<details><summary>Show answer</summary>

**B.** Random rows for each tree and random features at each split. Both kinds of randomness make the trees different.

</details>

**8. Why do we hide some features from each split?** (L12)

- A. To make the trees different from each other
- B. To make every tree deeper and more detailed
- C. Because some features are missing
- D. To save disk space

<details><summary>Show answer</summary>

**A.** To make the trees different from each other. Otherwise one strong feature would sit at the top of every tree.

</details>

**9. Five trees vote: leave, stay, leave, leave, stay. What does the majority vote say?** (L12)

- A. Both
- B. Leave
- C. Stay
- D. No answer

<details><summary>Show answer</summary>

**B.** Leave. There are three votes against two.

</details>

**10. Three regression trees predict 82, 90 and 78. What does the forest predict?** (L12)

- A. 250
- B. 90
- C. 82
- D. 83.33

<details><summary>Show answer</summary>

**D.** 83.33. For regression we average: 250 / 3 ≈ 83.33.

</details>

**11. How does scikit-learn's RandomForestClassifier combine its trees?** (L12)

- A. It picks a random tree
- B. It multiplies their depths
- C. It averages their predicted probabilities
- D. It uses only the tree with the best training score

<details><summary>Show answer</summary>

**C.** It averages their predicted probabilities. The idea is the same as a majority vote, but it also uses how confident each tree is.

</details>

**12. How does boosting differ from bagging?** (L12)

- A. Boosting uses only one model
- B. Boosting trains models one after another, each correcting earlier errors
- C. Boosting trains all the models at the same time on separate random samples
- D. Boosting needs no labels

<details><summary>Show answer</summary>

**B.** Boosting trains models one after another, each correcting earlier errors. Gradient boosted trees are an example of boosting.

</details>

**13. What does stacking do?** (L12)

- A. It puts trees on top of each other
- B. It removes weak features
- C. A final model learns how to combine the other models
- D. The same model is trained repeatedly on the same rows

<details><summary>Show answer</summary>

**C.** A final model learns how to combine the other models. The predictions of several models become the inputs of a last model.

</details>

**14. What is the main weakness of a single deep decision tree that a forest reduces?** (L12)

- A. High bias
- B. Lack of data
- C. High variance
- D. Need for scaling

<details><summary>Show answer</summary>

**C.** High variance. A small change in the data can produce a very different tree.

</details>

**15. In sampling with replacement, about what share of the rows is left out of each full-size sample?** (L12)

- A. 37%
- B. 50%
- C. 10%
- D. 63%

<details><summary>Show answer</summary>

**A.** 37%. The share is close to 1/e ≈ 0.368.

</details>

**16. About what share of *different* rows appears in a full-size bootstrap sample?** (L12)

- A. 25%
- B. 37%
- C. 63%
- D. 100%

<details><summary>Show answer</summary>

**C.** 63%. About 37% are left out, so about 63% are included at least once.

</details>

**17. The forest would be less useful if all its trees were identical. Why?** (L12)

- A. They could not vote
- B. They would all need a different number of features
- C. They would train too quickly
- D. They would all make the same mistakes

<details><summary>Show answer</summary>

**D.** They would all make the same mistakes. Averaging identical answers changes nothing.

</details>

**18. What does `n_estimators` control?** (L12)

- A. The depth of each tree
- B. The number of trees
- C. The number of features
- D. The number of classes

<details><summary>Show answer</summary>

**B.** The number of trees. `n_estimators=100` builds 100 trees.

</details>

**19. What normally happens to the test score as you add more trees?** (L12)

- A. It falls steadily because more trees overfit more
- B. It falls to zero
- C. It improves at first and then levels off
- D. It rises without limit

<details><summary>Show answer</summary>

**C.** It improves at first and then levels off. More trees cost time, but they do not normally cause overfitting.

</details>

**20. What does `max_features="sqrt"` mean with 16 features?** (L12)

- A. 4 random features are considered at each split
- B. All 16 features are considered at each split
- C. 8 features are considered
- D. Each tree has 4 levels

<details><summary>Show answer</summary>

**A.** 4 random features are considered at each split. The square root of 16 is 4.

</details>

**21. Does a random forest need feature scaling?** (L12)

- A. Only for regression
- B. No
- C. Only with more than 100 trees
- D. Yes, always

<details><summary>Show answer</summary>

**B.** No. Like a single tree, it only compares values with cut points.

</details>

**22. What do you lose when you move from one tree to a forest?** (L12)

- A. The ability to classify
- B. The ability to use numeric features
- C. Rules that are easy to read
- D. The training labels

<details><summary>Show answer</summary>

**C.** Rules that are easy to read. Nobody can read hundreds of trees one by one.

</details>

**23. Why are bootstrap samples given to the trees instead of the same full data?** (L12)

- A. To make the trees different
- B. To remove duplicates
- C. To use less memory
- D. To make the data balanced

<details><summary>Show answer</summary>

**A.** To make the trees different. If every tree saw the same data and features, they would be alike.

</details>

**24. Which task can a random forest do?** (L12)

- A. Classification with two classes, but not regression
- B. Only regression
- C. Only clustering
- D. Both classification and regression

<details><summary>Show answer</summary>

**D.** Both classification and regression. Use `RandomForestClassifier` or `RandomForestRegressor`.

</details>

**25. What does OOB stand for?** (L16)

- A. Only-one-branch
- B. Out-of-balance
- C. Out-of-bag
- D. Order-of-bias

<details><summary>Show answer</summary>

**C.** Out-of-bag. These are the rows that were not drawn for a particular tree.

</details>

**26. The data has patients P1, P2, P3 and P4. Bag 1 contains P1, P1, P2, P2. Which patients are out-of-bag for tree 1?** (L16)

- A. P3 and P4
- B. None
- C. Only P1
- D. P1 and P2

<details><summary>Show answer</summary>

**A.** P3 and P4. They were never drawn for this bag.

</details>

**27. Bag 2 contains P1, P2, P3 and P4. Which rows are out-of-bag for tree 2?** (L16)

- A. P1 only
- B. All four
- C. None
- D. P3 and P4

<details><summary>Show answer</summary>

**C.** None. Every row was drawn, so this tree has no OOB rows.

</details>

**28. Bag 3 contains P1, P3, P3, P3. Which patients are out-of-bag for tree 3?** (L16)

- A. P2 and P4
- B. P1 and P3
- C. P4 only
- D. P3 only

<details><summary>Show answer</summary>

**A.** P2 and P4. P2 and P4 do not appear in the bag.

</details>

**29. What are OOB rows used for?** (L16)

- A. Choosing the target
- B. Validating the forest
- C. Scaling the data
- D. Training the same tree

<details><summary>Show answer</summary>

**B.** Validating the forest. They act like unseen data for the trees that did not use them.

</details>

**30. Which trees are used to predict a row when the OOB score is calculated?** (L16)

- A. Only the trees that did not train on that row
- B. Only the first tree
- C. Only the trees that did train on that row
- D. Only the deepest tree

<details><summary>Show answer</summary>

**A.** Only the trees that did not train on that row. Otherwise the row would not be unseen.

</details>

**31. What is an advantage of the OOB score?** (L16)

- A. It removes the need for training
- B. It gives a validation score without a separate validation set
- C. It makes the trees deeper, so they learn more from the training rows
- D. It always equals 100%

<details><summary>Show answer</summary>

**B.** It gives a validation score without a separate validation set. All the training rows can still be used for training.

</details>

**32. Which setting makes scikit-learn calculate the OOB score?** (L16)

- A. oob_score=True
- B. criterion="oob"
- C. n_jobs=-1
- D. max_depth=None

<details><summary>Show answer</summary>

**A.** oob_score=True. The result is then stored in `rf.oob_score_`.

</details>

**33. Can you use the OOB score if `bootstrap=False`?** (L16)

- A. No, because no rows are left out
- B. Only with one tree
- C. Yes, it works the same way
- D. Yes, but only for regression

<details><summary>Show answer</summary>

**A.** No, because no rows are left out. Without bootstrap sampling, every tree sees every row.

</details>

**34. What does *high variance* mean for a model?** (L16)

- A. It is too simple
- B. Its predictions stay the same for every set of training data
- C. Its result changes a lot when the training data changes
- D. It has many classes

<details><summary>Show answer</summary>

**C.** Its result changes a lot when the training data changes. It is typical of overfitting.

</details>

**35. What does *high bias* mean for a model?** (L16)

- A. It has too many trees
- B. It memorises every row of the training data
- C. It is too simple to capture the pattern
- D. It has unbalanced classes

<details><summary>Show answer</summary>

**C.** It is too simple to capture the pattern. It is typical of underfitting.

</details>

**36. How would you describe a single, fully grown decision tree?** (L16)

- A. High bias and low variance
- B. Low bias and high variance
- C. High bias and high variance
- D. Low bias and low variance

<details><summary>Show answer</summary>

**B.** Low bias and high variance. It fits the training data closely but is unstable.

</details>

**37. What combination do we want in a good model?** (L16)

- A. High bias and low variance
- B. Low bias and low variance
- C. Low bias and high variance
- D. High bias and high variance

<details><summary>Show answer</summary>

**B.** Low bias and low variance. The model should be accurate and stable.

</details>

**38. How does a random forest reduce variance?** (L16)

- A. By using one very deep tree
- B. By averaging many different trees
- C. By making each tree identical
- D. By removing the target

<details><summary>Show answer</summary>

**B.** By averaging many different trees. The individual errors partly cancel out.

</details>

**39. Five trees have errors +4, -3, +2, -4 and +1. What is the average error?** (L16)

- A. 2.8
- B. 0
- C. 14
- D. 4

<details><summary>Show answer</summary>

**B.** 0. The positive and negative errors cancel: 0 / 5 = 0.

</details>

**40. Which formula describes the expected squared error?** (L16)

- A. Bias² + variance + irreducible noise
- B. Variance ÷ noise
- C. Bias² − variance + irreducible noise
- D. Bias × variance

<details><summary>Show answer</summary>

**A.** Bias² + variance + irreducible noise. This is the bias-variance decomposition.

</details>

**41. What is irreducible noise?** (L16)

- A. The error caused by a small max_depth
- B. The part of the error that no model can remove
- C. The error of the first tree
- D. The part of the error that disappears with more trees

<details><summary>Show answer</summary>

**B.** The part of the error that no model can remove. It comes from randomness in the data itself.

</details>

**42. You increase `max_depth` in a tree. What usually happens?** (L16)

- A. Neither changes
- B. Both fall
- C. Bias falls and variance rises
- D. Bias rises and variance falls

<details><summary>Show answer</summary>

**C.** Bias falls and variance rises. Deeper trees are more flexible but less stable.

</details>

**43. What is hyperparameter tuning?** (L16)

- A. Changing the labels of difficult rows to get a better training score
- B. Changing settings such as max_depth to get a better validation score
- C. Adding more rows
- D. Rounding the predictions

<details><summary>Show answer</summary>

**B.** Changing settings such as max_depth to get a better validation score. The settings are chosen before training. The model does not learn them.

</details>

**44. A full tree scores 100% on train and 77% on test. A forest scores 88% on train and 84% on validation. What does this show?** (L16)

- A. Both overfit equally
- B. The tree is better
- C. The forest underfits badly
- D. The forest overfits less

<details><summary>Show answer</summary>

**D.** The forest overfits less. The gap for the forest is much smaller.

</details>

**45. In the attrition data about 84% of employees stay. A model has 84% accuracy. Is it good?** (L16)

- A. No, accuracy must be 100%
- B. Yes, because the data is imbalanced
- C. Yes, because 84% is clearly better than a random guess of 50%
- D. Not necessarily, always saying "stay" gives the same accuracy

<details><summary>Show answer</summary>

**D.** Not necessarily, always saying "stay" gives the same accuracy. Compare with this baseline, and look at recall and precision.

</details>

**46. Overtime lowers the Gini impurity from 0.270 to 0.254. What does this tell you?** (L16)

- A. The model is overfitting
- B. The node is pure
- C. The split makes the groups more mixed
- D. The split makes the groups slightly purer

<details><summary>Show answer</summary>

**D.** The split makes the groups slightly purer. The decrease is 0.016.

</details>

**47. In which case does averaging help the *least*?** (L16)

- A. When all the trees make the same errors
- B. When the trees are deep
- C. When there are 100 trees
- D. When each tree makes different errors

<details><summary>Show answer</summary>

**A.** When all the trees make the same errors. Errors can only cancel if they are different.

</details>

**48. What does `feature_importances_` in a random forest show?** (L16)

- A. The number of missing values
- B. Whether each feature raises or lowers the prediction
- C. The cause of the target
- D. How much each feature reduced impurity, on average

<details><summary>Show answer</summary>

**D.** How much each feature reduced impurity, on average. It shows neither the direction nor the cause.

</details>

**49. Your forest still overfits. Which change is most likely to help?** (L16)

- A. Reduce max_depth or increase min_samples_leaf
- B. Set min_samples_leaf to 1
- C. Use the test set for training
- D. Remove the depth limit and use smaller leaves

<details><summary>Show answer</summary>

**A.** Reduce max_depth or increase min_samples_leaf. Simpler trees have less variance.

</details>

**50. Why is OOB validation usually cheaper than 5-fold cross-validation?** (L16)

- A. It skips the training step
- B. It needs no labels
- C. It tests only on the training rows of each tree
- D. One forest is trained instead of five

<details><summary>Show answer</summary>

**D.** One forest is trained instead of five. Cross-validation trains a new forest for every fold.

</details>

