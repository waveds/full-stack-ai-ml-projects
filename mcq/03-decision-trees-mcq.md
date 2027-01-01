# Decision Trees: 50 Multiple-Choice Questions

Based on lectures L07–L11. Each question has **one** correct answer. The code in brackets is the lecture to revise if you get it wrong.

[Lecture recordings and notes](https://drive.google.com/drive/folders/1RUbt_qQdMCw4QiCyD_vBq5RJ7tPvEipR) · [All projects and quizzes](../README.md)

**Score guide:** 45–50 excellent · 35–44 good, revise the topics you missed · below 35 watch the lectures again

**1. What is a decision tree in simple terms?** (L07)

- A. A straight line through the data
- B. A group of clusters
- C. A list of coefficients
- D. A set of nested if/else rules

<details><summary>Show answer</summary>

**D.** A set of nested if/else rules. Each node asks a question, and each leaf gives an answer.

</details>

**2. What is the first node of a tree called?** (L07)

- A. The base learner
- B. The pruned node
- C. The root node
- D. The leaf node

<details><summary>Show answer</summary>

**C.** The root node. All the training data passes through the root.

</details>

**3. What is a leaf node?** (L07)

- A. A node that asks a question and has two children
- B. An end node that gives the prediction
- C. The first question
- D. A feature that was removed

<details><summary>Show answer</summary>

**B.** An end node that gives the prediction. No further question is asked at a leaf.

</details>

**4. What shape are the cuts made by a standard decision tree?** (L07)

- A. Circles
- B. Diagonal lines at any angle
- C. Parallel to one of the axes
- D. S-shaped curves

<details><summary>Show answer</summary>

**C.** Parallel to one of the axes. Each split uses a single feature, such as age < 29.

</details>

**5. When is a decision tree a better choice than logistic regression?** (L07)

- A. When the classes cannot be separated by one straight line
- B. When there are no features
- C. When the relationship is linear and the boundary is one line
- D. When the target is always 0

<details><summary>Show answer</summary>

**A.** When the classes cannot be separated by one straight line. Several simple cuts together can form a non-linear boundary.

</details>

**6. Does a decision tree need feature scaling?** (L07)

- A. Yes, otherwise large numbers get a higher importance
- B. No, each split only compares a value with a cut point
- C. Only if there are more than 10 features
- D. Only for classification

<details><summary>Show answer</summary>

**B.** No, each split only compares a value with a cut point. Changing the unit changes the cut point, but not the groups.

</details>

**7. In the attrition project, what are we predicting?** (L07)

- A. The employee's age
- B. An employee's salary
- C. Whether an employee will leave
- D. The number of departments

<details><summary>Show answer</summary>

**C.** Whether an employee will leave. It is a binary classification problem.

</details>

**8. Why do managers often like a single decision tree?** (L07)

- A. It is always the most accurate model
- B. It needs no data
- C. They can read and check its rules
- D. It never overfits

<details><summary>Show answer</summary>

**C.** They can read and check its rules. Interpretability is its greatest strength.

</details>

**9. Rules: if age < 29, then overtime < 2.5 means STAY, otherwise LEAVE. What is predicted for age 25 with overtime 4?** (L07)

- A. No prediction
- B. Both
- C. STAY
- D. LEAVE

<details><summary>Show answer</summary>

**D.** LEAVE. 25 < 29 is true and 4 < 2.5 is false, so the answer is LEAVE.

</details>

**10. Can a decision tree be used for regression?** (L07)

- A. Only after scaling
- B. No, because a leaf can only store a class label
- C. Yes, each leaf then predicts an average value
- D. Only with two features

<details><summary>Show answer</summary>

**C.** Yes, each leaf then predicts an average value. scikit-learn offers `DecisionTreeRegressor`.

</details>

**11. What is a pure node?** (L08)

- A. A node where all rows belong to one class
- B. A node with an equal mix of classes
- C. A node with no rows
- D. The root node

<details><summary>Show answer</summary>

**A.** A node where all rows belong to one class. Nothing is left to separate in a pure node.

</details>

**12. What does entropy measure in a decision tree?** (L08)

- A. The number of features
- B. The training time
- C. How mixed the classes in a node are
- D. How many levels the tree has below a node

<details><summary>Show answer</summary>

**C.** How mixed the classes in a node are. A higher entropy means a more mixed node.

</details>

**13. What is the entropy of a pure node?** (L08)

- A. 1
- B. Infinity
- C. 0.5
- D. 0

<details><summary>Show answer</summary>

**D.** 0. There is no uncertainty.

</details>

**14. What is the maximum entropy for two classes?** (L08)

- A. 0
- B. 2
- C. 1
- D. 0.5

<details><summary>Show answer</summary>

**C.** 1. It occurs when the classes are split 50/50.

</details>

**15. A node has 50 employees who leave and 50 who stay. What is its entropy?** (L08)

- A. 0.25
- B. 1
- C. 0
- D. 0.5

<details><summary>Show answer</summary>

**B.** 1. −0.5 log2(0.5) − 0.5 log2(0.5) = 1.

</details>

**16. What is the entropy formula for classes with probabilities p_i?** (L08)

- A. 1 − Σ p_i
- B. Σ log2(p_i) / 2
- C. −Σ p_i log2(p_i)
- D. Σ p_i²

<details><summary>Show answer</summary>

**C.** −Σ p_i log2(p_i). The minus sign makes the result positive, because logs of numbers below 1 are negative.

</details>

**17. Node A has 90 stay and 10 leave. Node B has 60 stay and 40 leave. Which has lower entropy?** (L08)

- A. It cannot be calculated
- B. Both are equal
- C. Node A
- D. Node B

<details><summary>Show answer</summary>

**C.** Node A. Node A is closer to being pure.

</details>

**18. What does the tree try to do at each split?** (L08)

- A. Make the child nodes as pure as possible
- B. Make the child nodes equal in size
- C. Increase the entropy
- D. Use every feature once

<details><summary>Show answer</summary>

**A.** Make the child nodes as pure as possible. Purer groups give more reliable predictions.

</details>

**19. The classes are 80% and 20%. What is the entropy, to two decimals?** (L08)

- A. 0.50
- B. 0.72
- C. 1.00
- D. 0.32

<details><summary>Show answer</summary>

**B.** 0.72. −0.8 log2(0.8) − 0.2 log2(0.2) ≈ 0.72.

</details>

**20. Why do we add a tiny number such as 1e-9 inside the log in our code?** (L08)

- A. To balance the classes
- B. Because log(0) is not defined
- C. To speed up the loop
- D. To make the entropy larger

<details><summary>Show answer</summary>

**B.** Because log(0) is not defined. In a pure node one class has probability 0.

</details>

**21. Swapping the two classes (30/70 instead of 70/30) changes the entropy how?** (L08)

- A. It becomes negative
- B. It becomes 1
- C. It doubles
- D. Not at all

<details><summary>Show answer</summary>

**D.** Not at all. The formula only depends on the set of probabilities, not on which class has which.

</details>

**22. What is information gain?** (L09)

- A. The accuracy of the root node
- B. The weighted entropy of the children minus the number of leaves
- C. The sum of the children's entropies
- D. Parent entropy minus the weighted entropy of the children

<details><summary>Show answer</summary>

**D.** Parent entropy minus the weighted entropy of the children. It tells us how much uncertainty the split removes.

</details>

**23. Which feature is chosen for a split when entropy is used?** (L09)

- A. The one with the lowest information gain
- B. The first column
- C. A random column every time
- D. The one with the highest information gain

<details><summary>Show answer</summary>

**D.** The one with the highest information gain. The best split removes the most uncertainty.

</details>

**24. Why do we use a *weighted* entropy for the children?** (L09)

- A. To use fewer features
- B. To make the values negative
- C. Larger child nodes should count more
- D. Because small nodes are always wrong

<details><summary>Show answer</summary>

**C.** Larger child nodes should count more. Each child is weighted by its share of the rows.

</details>

**25. A split creates children with 80 and 20 rows and entropies 0.5 and 1.0. What is the weighted entropy?** (L09)

- A. 1.50
- B. 0.60
- C. 0.75
- D. 0.50

<details><summary>Show answer</summary>

**B.** 0.60. 0.8 × 0.5 + 0.2 × 1.0 = 0.60.

</details>

**26. The parent entropy is 0.97 and the weighted child entropy is 0.60. What is the information gain?** (L09)

- A. 0.37
- B. 0.58
- C. 1.57
- D. 0.60

<details><summary>Show answer</summary>

**A.** 0.37. 0.97 − 0.60 = 0.37.

</details>

**27. The parent entropy is 1 and both children are pure. What is the information gain?** (L09)

- A. 0.5
- B. 2
- C. 1
- D. 0

<details><summary>Show answer</summary>

**C.** 1. The weighted child entropy is 0, so the gain is 1 − 0.

</details>

**28. Feature A has a gain of 0.05 and feature B has a gain of 0.21. Which is used first?** (L09)

- A. Feature B
- B. Neither
- C. Both at once
- D. Feature A

<details><summary>Show answer</summary>

**A.** Feature B. A higher gain is better.

</details>

**29. What does an information gain of 0 tell you?** (L09)

- A. The node is the root
- B. The tree is overfitting
- C. The split separated the two classes perfectly
- D. The split did not make the groups any purer

<details><summary>Show answer</summary>

**D.** The split did not make the groups any purer. The children are as mixed as the parent.

</details>

**30. How does a tree split on a numeric feature such as age?** (L09)

- A. It tries many cut points and keeps the best
- B. It cannot use numeric features
- C. It always cuts at the average value of the feature
- D. It makes one branch per value

<details><summary>Show answer</summary>

**A.** It tries many cut points and keeps the best. For example, it compares age <= 29.5 with age <= 30.5.

</details>

**31. Can the same feature be used more than once in a tree?** (L09)

- A. No, each feature is removed after its first use
- B. Yes, with a different cut point further down
- C. Only in the root
- D. Only if it is categorical

<details><summary>Show answer</summary>

**B.** Yes, with a different cut point further down. For example, age < 29 near the top and age < 23 further down.

</details>

**32. What is the formula for Gini impurity?** (L10)

- A. 1 − Σ p_i²
- B. Σ p_i
- C. −Σ p_i log2(p_i)
- D. p × log(p)

<details><summary>Show answer</summary>

**A.** 1 − Σ p_i². It uses squares instead of logs.

</details>

**33. What is the maximum Gini impurity for two classes?** (L10)

- A. 0
- B. 0.5
- C. 0.25
- D. 1

<details><summary>Show answer</summary>

**B.** 0.5. For 50/50: 1 − (0.25 + 0.25) = 0.5.

</details>

**34. A node has 90% "stay" and 10% "leave". What is its Gini impurity?** (L10)

- A. 0.18
- B. 0.82
- C. 0.90
- D. 0.10

<details><summary>Show answer</summary>

**A.** 0.18. 1 − (0.81 + 0.01) = 0.18.

</details>

**35. What is the Gini impurity of a pure node?** (L10)

- A. 0
- B. 0.5
- C. 1
- D. -1

<details><summary>Show answer</summary>

**A.** 0. 1 − 1² = 0.

</details>

**36. Why is Gini often preferred to entropy?** (L10)

- A. It avoids logarithms, so it is faster to calculate
- B. It prevents all overfitting
- C. It works without labels
- D. It uses more decimal places, so it is more accurate

<details><summary>Show answer</summary>

**A.** It avoids logarithms, so it is faster to calculate. In practice both usually give very similar trees.

</details>

**37. What is the default `criterion` of `DecisionTreeClassifier` in scikit-learn?** (L10)

- A. log_loss
- B. accuracy
- C. entropy
- D. gini

<details><summary>Show answer</summary>

**D.** gini. You can change it with `criterion="entropy"`.

</details>

**38. A tree with no depth limit scores 100% on train and 79% on test. What is this?** (L10)

- A. Underfitting
- B. Overfitting
- C. A perfect model
- D. A scaling problem

<details><summary>Show answer</summary>

**B.** Overfitting. The tree has memorised the training data.

</details>

**39. Why can a very deep tree be unreliable?** (L10)

- A. It has too few leaves
- B. Its last decisions may be based on only 2 or 3 rows
- C. Its entropy becomes higher at every level of the tree
- D. It cannot use numeric features

<details><summary>Show answer</summary>

**B.** Its last decisions may be based on only 2 or 3 rows. Such small groups may be pure noise.

</details>

**40. When does a tree with default settings stop splitting a node?** (L10)

- A. When the accuracy reaches 80%
- B. When it has used every feature exactly one time
- C. After 10 leaves
- D. When the node is pure or cannot be split further

<details><summary>Show answer</summary>

**D.** When the node is pure or cannot be split further. The defaults set no depth limit, which is why an untuned tree usually overfits.

</details>

**41. Which setting directly limits how many levels a tree can have?** (L11)

- A. max_depth
- B. criterion
- C. class_weight
- D. random_state

<details><summary>Show answer</summary>

**A.** max_depth. A smaller value gives a simpler tree.

</details>

**42. What does `min_samples_leaf=20` mean?** (L11)

- A. 20 features are used
- B. Every leaf must hold at least 20 training rows
- C. The tree must have at least 20 leaves in total
- D. The depth is 20

<details><summary>Show answer</summary>

**B.** Every leaf must hold at least 20 training rows. It stops the tree from making rules for just a few rows.

</details>

**43. What usually happens if `max_depth` is set to 1 for a complex problem?** (L11)

- A. Overfitting
- B. Data leakage
- C. Perfect accuracy
- D. Underfitting

<details><summary>Show answer</summary>

**D.** Underfitting. One question is too simple for a complex pattern.

</details>

**44. Your tree overfits. Which change could help?** (L11)

- A. Increase max_depth
- B. Increase min_samples_leaf
- C. Remove the depth limit
- D. Set min_samples_split to 2

<details><summary>Show answer</summary>

**B.** Increase min_samples_leaf. Larger leaves make the tree simpler.

</details>

**45. What is a hyperparameter?** (L11)

- A. An error measure
- B. The target column
- C. A value learned from the data
- D. A setting chosen before training

<details><summary>Show answer</summary>

**D.** A setting chosen before training. `max_depth` is chosen by you. The cut points are learned.

</details>

**46. What does GridSearchCV do?** (L11)

- A. Tries every combination in a grid using cross-validation
- B. Tries one random setting and tests it on the test set
- C. Creates new rows
- D. Removes outliers

<details><summary>Show answer</summary>

**A.** Tries every combination in a grid using cross-validation. It then refits the best combination on all the training data.

</details>

**47. Why should you not tune with the test set?** (L11)

- A. Trees cannot predict on test data
- B. The tree would forget the rules it learned in training
- C. The test score would no longer be an honest estimate
- D. It makes training slower

<details><summary>Show answer</summary>

**C.** The test score would no longer be an honest estimate. Use cross-validation on the training data, and the test set once at the end.

</details>

**48. What does SMOTE do?** (L11)

- A. Creates artificial rows of the rare class between real neighbours
- B. Repeats exact copies of rare rows until the classes are equal
- C. Limits the depth
- D. Scales the features

<details><summary>Show answer</summary>

**A.** Creates artificial rows of the rare class between real neighbours. The name stands for Synthetic Minority Over-sampling Technique.

</details>

**49. When should SMOTE be applied?** (L11)

- A. Only to the test data
- B. To all the data, before splitting it into train and test
- C. After the final prediction
- D. Only to the training data, after splitting

<details><summary>Show answer</summary>

**D.** Only to the training data, after splitting. Otherwise, near-copies of test rows end up in training and the score looks too good.

</details>

**50. What does `class_weight={0: 1, 1: 5}` do?** (L11)

- A. Five trees are trained
- B. A mistake on class 1 counts five times as much
- C. The tree has five levels
- D. Class 1 gets five times as many rows in the test set

<details><summary>Show answer</summary>

**B.** A mistake on class 1 counts five times as much. It makes the tree pay more attention to the rare class without adding rows.

</details>

