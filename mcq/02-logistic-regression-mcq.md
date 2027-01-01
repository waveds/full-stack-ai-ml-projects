# Logistic Regression: 50 Multiple-Choice Questions

Based on lectures L04–L06. Each question has **one** correct answer. The code in brackets is the lecture to revise if you get it wrong.

[Lecture recordings and notes](https://drive.google.com/drive/folders/1N6IPr2fJoz5no4dQELvOuYzj2zc_kEmw) · [All projects and quizzes](../README.md)

**Score guide:** 45–50 excellent · 35–44 good, revise the topics you missed · below 35 watch the lectures again

**1. What kind of problem does logistic regression solve?** (L04)

- A. Clustering
- B. Dimensionality reduction
- C. Classification
- D. Regression of a continuous value

<details><summary>Show answer</summary>

**C.** Classification. Despite its name, it predicts a class through a probability.

</details>

**2. What is the target in the telecom churn project?** (L04)

- A. The customer's state
- B. Whether the customer leaves (1) or stays (0)
- C. The customer's monthly bill
- D. How many minutes the customer calls each day

<details><summary>Show answer</summary>

**B.** Whether the customer leaves (1) or stays (0). Two possible values make this binary classification.

</details>

**3. Why is a plain straight line unsuitable for predicting a probability?** (L04)

- A. It always gives 0.5
- B. Its output can be below 0 or above 1
- C. It cannot use more than one feature
- D. It needs categorical features

<details><summary>Show answer</summary>

**B.** Its output can be below 0 or above 1. A probability must stay between 0 and 1.

</details>

**4. What is the formula of the sigmoid function?** (L04)

- A. z / (1 + z)
- B. 1 / (1 - e^z)
- C. 1 / (1 + e^(-z))
- D. e^(-z)

<details><summary>Show answer</summary>

**C.** 1 / (1 + e^(-z)). It squashes any real number into the range 0 to 1.

</details>

**5. What is the sigmoid of 0?** (L04)

- A. -1
- B. 0.5
- C. 1
- D. 0

<details><summary>Show answer</summary>

**B.** 0.5. 1 / (1 + e^0) = 1 / 2.

</details>

**6. What does the sigmoid approach when z is a very large positive number?** (L04)

- A. Infinity
- B. 1
- C. 0.5
- D. 0

<details><summary>Show answer</summary>

**B.** 1. e^(-z) becomes almost 0, so the result is almost 1.

</details>

**7. What does the sigmoid approach when z is a very large negative number?** (L04)

- A. 0.5
- B. 1
- C. 0
- D. -1

<details><summary>Show answer</summary>

**C.** 0. e^(-z) becomes huge, so the fraction becomes almost 0.

</details>

**8. What is the correct order of steps in logistic regression?** (L04)

- A. Sigmoid, linear equation, class, threshold
- B. Threshold, sigmoid, class, linear equation
- C. Linear equation, sigmoid, threshold, class
- D. Class, threshold, sigmoid, linear equation

<details><summary>Show answer</summary>

**C.** Linear equation, sigmoid, threshold, class. The features give z, the sigmoid gives a probability, and the threshold gives a class.

</details>

**9. With a threshold of 0.5, which class is predicted for a probability of 0.73?** (L04)

- A. 1
- B. 0
- C. 0.73
- D. It cannot be decided

<details><summary>Show answer</summary>

**A.** 1. 0.73 is at or above 0.5.

</details>

**10. With a threshold of 0.8, which class is predicted for a probability of 0.73?** (L04)

- A. 0
- B. Both
- C. 0.8
- D. 1

<details><summary>Show answer</summary>

**A.** 0. 0.73 is below 0.8.

</details>

**11. Missing a customer who is about to leave is very expensive. What should you do to the threshold?** (L04)

- A. Remove the sigmoid
- B. Raise it to 0.99
- C. Keep it at 0.5 whatever happens
- D. Lower it

<details><summary>Show answer</summary>

**D.** Lower it. A lower threshold flags more customers, so fewer leavers are missed.

</details>

**12. A dataset has 9,800 normal and 200 fraud rows. What is it?** (L04)

- A. Balanced
- B. Imbalanced
- C. Continuous
- D. Unlabelled

<details><summary>Show answer</summary>

**B.** Imbalanced. One class dominates with 98% of the rows.

</details>

**13. Which pandas call quickly shows how many rows each class has?** (L04)

- A. `df["churn"].mean_squared()`
- B. `df["churn"].sigmoid()`
- C. `df.scale()`
- D. `df["churn"].value_counts()`

<details><summary>Show answer</summary>

**D.** `df["churn"].value_counts()`. It counts each distinct value.

</details>

**14. What does `predict_proba` return in scikit-learn?** (L04)

- A. The probability of each class
- B. The coefficients
- C. The accuracy
- D. The final class, 0 or 1, for each row only

<details><summary>Show answer</summary>

**A.** The probability of each class. `predict` returns the class, using 0.5 as the threshold for two classes.

</details>

**15. What is the decision boundary of logistic regression with two features?** (L05)

- A. A circle
- B. A straight line
- C. A single point
- D. An S-shaped curve

<details><summary>Show answer</summary>

**B.** A straight line. The probability curve is S-shaped, but the boundary itself is straight.

</details>

**16. What is the boundary called when there are more than three features?** (L05)

- A. A parabola
- B. A sphere
- C. A histogram
- D. A hyperplane

<details><summary>Show answer</summary>

**D.** A hyperplane. It is the same idea as a line or a plane, in more dimensions.

</details>

**17. At a threshold of 0.5, where is the decision boundary?** (L05)

- A. Where z = 0.5
- B. Where z = 0
- C. Where z is at its maximum
- D. Where z = 1

<details><summary>Show answer</summary>

**B.** Where z = 0. The sigmoid of 0 is 0.5.

</details>

**18. A point lies very close to the decision boundary. What does the model think?** (L05)

- A. It is certain, with a probability close to 1.0
- B. It is certain of class 0
- C. It is unsure, with a probability near 0.5
- D. The point is an error

<details><summary>Show answer</summary>

**C.** It is unsure, with a probability near 0.5. The further a point is from the boundary, the more confident the model.

</details>

**19. Which statement about the sigmoid is true?** (L05)

- A. It always increases as z increases
- B. It has a sharp corner at 0
- C. It can be greater than 1
- D. It rises up to z = 0 and falls afterwards

<details><summary>Show answer</summary>

**A.** It always increases as z increases. This property is called monotonic.

</details>

**20. Why does it matter that the sigmoid is differentiable everywhere?** (L05)

- A. It makes training unnecessary
- B. It makes the data balanced
- C. Gradient-based training can work
- D. It removes outliers

<details><summary>Show answer</summary>

**C.** Gradient-based training can work. Training needs the slope of the loss at every point.

</details>

**21. If P(y = 1) is 0.7, what is P(y = 0)?** (L05)

- A. 1.7
- B. 0.3
- C. -0.7
- D. 0.7

<details><summary>Show answer</summary>

**B.** 0.3. The two probabilities add up to 1.

</details>

**22. The true label is 1 and the model predicts p = 0.9. What is the likelihood of this point?** (L05)

- A. 1
- B. 0.09
- C. 0.1
- D. 0.9

<details><summary>Show answer</summary>

**D.** 0.9. For label 1 the likelihood is p.

</details>

**23. The true label is 0 and the model predicts p = 0.2. What is the likelihood of this point?** (L05)

- A. 0.02
- B. 0.2
- C. 0.8
- D. 0

<details><summary>Show answer</summary>

**C.** 0.8. For label 0 the likelihood is 1 − p.

</details>

**24. Three independent points have likelihoods 0.9, 0.8 and 0.5. What is the total likelihood?** (L05)

- A. 0.36
- B. 0.73
- C. 2.2
- D. 0.5

<details><summary>Show answer</summary>

**A.** 0.36. We multiply: 0.9 × 0.8 × 0.5 = 0.36.

</details>

**25. What does maximum likelihood estimation do?** (L05)

- A. Chooses the highest threshold
- B. Maximises the number of features
- C. Chooses the weights that make all the probabilities equal to 0.5
- D. Chooses the weights that make the observed data most probable

<details><summary>Show answer</summary>

**D.** Chooses the weights that make the observed data most probable. It asks which weights best explain what really happened.

</details>

**26. A coin gives 8 heads in 10 flips. What is the maximum likelihood estimate of P(heads)?** (L05)

- A. 1.0
- B. 0.5
- C. 0.2
- D. 0.8

<details><summary>Show answer</summary>

**D.** 0.8. The value that makes this result most likely is the observed share, 8 / 10.

</details>

**27. Why do we take the log of the likelihood?** (L05)

- A. It removes the need for labels
- B. It makes all values positive
- C. It changes which weights are best, so training is easier
- D. It turns a product of tiny numbers into a stable sum

<details><summary>Show answer</summary>

**D.** It turns a product of tiny numbers into a stable sum. The log always increases, so the best weights stay the same.

</details>

**28. How are log loss and likelihood related?** (L05)

- A. Log loss is the square of likelihood
- B. Minimising log loss is the same as minimising the likelihood
- C. Minimising log loss is the same as maximising likelihood
- D. They are unrelated

<details><summary>Show answer</summary>

**C.** Minimising log loss is the same as maximising likelihood. Log loss is the negative average log-likelihood.

</details>

**29. Which prediction has the highest log loss when the true label is 1?** (L05)

- A. 0.01
- B. 0.99
- C. 0.60
- D. 0.40

<details><summary>Show answer</summary>

**A.** 0.01. The model was confident and wrong, which is punished most.

</details>

**30. A coefficient is 0.7 and e^0.7 ≈ 2. What happens to the odds when this feature rises by 1?** (L05)

- A. They roughly double
- B. Nothing changes
- C. They rise by 0.7%
- D. They fall by half

<details><summary>Show answer</summary>

**A.** They roughly double. e raised to the coefficient is the odds ratio.

</details>

**31. What is a false negative in cancer screening?** (L06)

- A. A healthy person is told that they are sick
- B. A sick person is told that they are healthy
- C. A sick person is correctly found
- D. A healthy person is correctly cleared

<details><summary>Show answer</summary>

**B.** A sick person is told that they are healthy. The model said "negative", and that was false.

</details>

**32. What is a false positive in a spam filter?** (L06)

- A. A real email reaches the inbox
- B. A real email is sent to spam
- C. A spam email reaches the inbox
- D. A spam email is sent to spam

<details><summary>Show answer</summary>

**B.** A real email is sent to spam. The model said "spam" (positive), and that was false.

</details>

**33. TP = 16, FN = 4, FP = 8, TN = 72. What is the accuracy?** (L06)

- A. 0.88
- B. 0.12
- C. 0.80
- D. 0.67

<details><summary>Show answer</summary>

**A.** 0.88. (16 + 72) / 100 = 0.88.

</details>

**34. TP = 16, FN = 4, FP = 8, TN = 72. What is the recall?** (L06)

- A. 0.67
- B. 0.80
- C. 0.88
- D. 0.10

<details><summary>Show answer</summary>

**B.** 0.80. 16 / (16 + 4) = 0.80.

</details>

**35. TP = 16, FN = 4, FP = 8, TN = 72. What is the precision?** (L06)

- A. 0.90
- B. 0.67
- C. 0.88
- D. 0.80

<details><summary>Show answer</summary>

**B.** 0.67. 16 / (16 + 8) ≈ 0.67.

</details>

**36. TP = 16, FN = 4, FP = 8, TN = 72. What is the false positive rate?** (L06)

- A. 0.10
- B. 0.08
- C. 0.33
- D. 0.20

<details><summary>Show answer</summary>

**A.** 0.10. 8 / (8 + 72) = 0.10.

</details>

**37. Which question does recall answer?** (L06)

- A. How many healthy people were cleared?
- B. Of all the alarms we raised, how many were correct?
- C. Of all the real positives, how many did we find?
- D. How often is the model right overall?

<details><summary>Show answer</summary>

**C.** Of all the real positives, how many did we find? Recall = TP / (TP + FN).

</details>

**38. Which question does precision answer?** (L06)

- A. How often is the model wrong overall?
- B. When the model says "positive", how often is it right?
- C. How many rows are there?
- D. Of all the real positives, how many did the model find?

<details><summary>Show answer</summary>

**B.** When the model says "positive", how often is it right? Precision = TP / (TP + FP).

</details>

**39. Precision is 0.5 and recall is 1.0. What is F1?** (L06)

- A. 0.67
- B. 0.75
- C. 1.00
- D. 0.50

<details><summary>Show answer</summary>

**A.** 0.67. 2 × 0.5 × 1.0 / (0.5 + 1.0) ≈ 0.67.

</details>

**40. Why does F1 use the harmonic mean?** (L06)

- A. It stays low if either precision or recall is low
- B. It ignores false positives
- C. It is faster to compute
- D. It is always higher than the ordinary average of the two

<details><summary>Show answer</summary>

**A.** It stays low if either precision or recall is low. A very good value cannot hide a very poor one.

</details>

**41. Which metric matters most when missing a sick patient is the worst mistake?** (L06)

- A. Precision
- B. R²
- C. Specificity only
- D. Recall

<details><summary>Show answer</summary>

**D.** Recall. High recall means few false negatives.

</details>

**42. Only 1% of transactions are fraud. A model always says "normal". What is its accuracy?** (L06)

- A. 50%
- B. 1%
- C. 0%
- D. 99%

<details><summary>Show answer</summary>

**D.** 99%. It is right for every normal row, yet it finds no fraud.

</details>

**43. What is the recall for fraud of a model that always says "normal"?** (L06)

- A. 0.99
- B. 1
- C. 0.5
- D. 0

<details><summary>Show answer</summary>

**D.** 0. It finds none of the fraud cases, so TP = 0.

</details>

**44. You lower the threshold from 0.5 to 0.3. What happens to recall?** (L06)

- A. It becomes 0.3
- B. It always falls
- C. It stays the same or rises
- D. It becomes undefined

<details><summary>Show answer</summary>

**C.** It stays the same or rises. More rows are marked positive, so no positive found before is lost.

</details>

**45. What usually happens to precision when you lower the threshold?** (L06)

- A. It tends to fall
- B. It becomes equal to accuracy
- C. It becomes 1
- D. It always rises

<details><summary>Show answer</summary>

**A.** It tends to fall. More alarms usually means more false alarms.

</details>

**46. How is the error rate related to accuracy?** (L06)

- A. Error rate = precision − recall
- B. Error rate = accuracy²
- C. Error rate = 1 − accuracy
- D. They are always equal

<details><summary>Show answer</summary>

**C.** Error rate = 1 − accuracy. Every prediction is either right or wrong.

</details>

**47. By default, how does scikit-learn arrange a binary confusion matrix with labels 0 and 1?** (L06)

- A. [[TP, FN], [FP, TN]]
- B. [[FP, TN], [TP, FN]]
- C. [[TP, FP], [FN, TN]]
- D. [[TN, FP], [FN, TP]]

<details><summary>Show answer</summary>

**D.** [[TN, FP], [FN, TP]]. Labels are sorted, so class 0 comes first. Rows are actual and columns are predicted.

</details>

**48. How large is the confusion matrix for a problem with three classes?** (L06)

- A. 2 × 2
- B. 9 × 9
- C. 3 × 1
- D. 3 × 3

<details><summary>Show answer</summary>

**D.** 3 × 3. There is one row and one column for each class.

</details>

**49. What is the false negative rate if recall is 0.85?** (L06)

- A. 1.85
- B. 0.85
- C. 0.15
- D. 0.50

<details><summary>Show answer</summary>

**C.** 0.15. FNR = 1 − recall.

</details>

**50. A model flags 50 customers as leavers and 30 of them really leave. In total 60 customers leave. What are precision and recall?** (L06)

- A. Precision 0.60, recall 0.50
- B. Precision 0.83, recall 0.50
- C. Precision 0.50, recall 0.60
- D. Precision 0.60, recall 0.83

<details><summary>Show answer</summary>

**A.** Precision 0.60, recall 0.50. Precision = 30 / 50 and recall = 30 / 60.

</details>

