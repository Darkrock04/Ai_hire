# 5. Supervised Learning: Classification

Classification is a subcategory of supervised machine learning where the goal is to predict a **discrete categorical output** (a class label). For example, predicting if an email is "Spam" or "Not Spam" (Binary Classification), or recognizing if an image contains a "Cat", "Dog", or "Bird" (Multi-class Classification).

## 5.1 Logistic Regression
Despite its name, Logistic Regression is fundamentally a **classification** algorithm, not a regression algorithm. It is used primarily for binary classification.

### 5.1.1 The Sigmoid Function
Linear regression predicts values from $-\infty$ to $+\infty$. To predict probabilities (which must be between 0 and 1), Logistic Regression passes the linear output through a Sigmoid (Logistic) function.
*   **Formula:** $\sigma(z) = \frac{1}{1 + e^{-z}}$
*   The output is a probability. If $P(y=1) \ge 0.5$, the model predicts Class 1; otherwise, Class 0.

### 5.1.2 Log Loss (Binary Cross-Entropy)
MSE doesn't work well for Logistic Regression because the Sigmoid function creates a non-convex error curve with many local minimums. Instead, we use Log Loss.
*   It heavily penalizes confident but wrong predictions. If the true class is 1, and the model predicts 0.01 probability of being 1, the loss shoots toward infinity.

## 5.2 Support Vector Machines (SVM)
SVM is a powerful and versatile algorithm capable of both linear and non-linear classification. 

### 5.2.1 The Concept of the Margin
Imagine plotting data points of two classes on a graph. You can draw many lines to separate them. SVM tries to find the **optimal hyperplane** that separates the classes with the *maximum margin* (the widest possible street between the two classes).
*   **Support Vectors:** The data points that lie exactly on the edge of this margin. They "support" the construction of the margin. Removing all other data points wouldn't change the boundary.

### 5.2.2 Hard Margin vs. Soft Margin
*   **Hard Margin:** Strictly enforces that no data points are allowed inside the margin or on the wrong side. Very sensitive to outliers and only works if data is perfectly linearly separable.
*   **Soft Margin:** Allows some misclassifications (points crossing the boundary) in exchange for a wider, more robust margin. Controlled by the hyperparameter **C**. A low C allows more violations (more regularized); a high C strictly punishes violations (risk of overfitting).

### 5.2.3 The Kernel Trick
What if the data cannot be separated by a straight line? 
Instead of manually creating complex polynomial features, SVM uses the "Kernel Trick". It mathematically projects the data into a much higher dimensional space where a straight hyperplane *can* separate them, without actually computing the coordinates in that higher space (which saves immense computational power).
*   **Common Kernels:** Linear, Polynomial, RBF (Radial Basis Function).

## 5.3 Naive Bayes
Naive Bayes is a family of probabilistic classifiers based on applying **Bayes' Theorem** with the "naive" assumption of conditional independence between every pair of features.

*   **Bayes Theorem in ML:** $P(y | x) = \frac{P(x | y) \cdot P(y)}{P(x)}$
*   **The "Naive" Assumption:** It assumes that the presence of one feature is completely unrelated to the presence of any other feature. (e.g., If predicting a fruit is an Apple, it assumes the features "Red", "Round", and "3 inches in diameter" are completely independent of each other).
*   Despite this often-false assumption, Naive Bayes performs surprisingly well, especially for **Natural Language Processing (NLP)** tasks like document classification and spam filtering. It is incredibly fast to train and predict.

## 5.4 k-Nearest Neighbors (k-NN)
k-NN is a simple, instance-based "lazy learning" algorithm.

*   **How it works:** It does not actually "train" a model or calculate weights. It simply memorizes the entire training dataset. To predict the class of a new, unseen data point, it looks at the **k** closest data points in the training set (its "neighbors").
*   **Voting:** The new point is assigned the class that is most common among its k nearest neighbors (majority vote).
*   **Distance Metrics:** Usually Euclidean distance, but can be Manhattan or Minkowski.
*   **Choosing 'k':** 
    *   If k is too small (e.g., k=1), the model captures noise and overfits.
    *   If k is too large, the model becomes too generalized and underfits.
    *   Rule of thumb: Choose an odd number for k to prevent ties.
*   **Limitations:** k-NN becomes extremely slow and computationally expensive at inference time if the dataset is massive, because it has to calculate the distance to *every single point* in the dataset for every new prediction. It also suffers greatly from the Curse of Dimensionality.
