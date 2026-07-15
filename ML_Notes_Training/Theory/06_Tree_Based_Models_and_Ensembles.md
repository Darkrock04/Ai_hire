# 6. Tree-Based Models and Ensembles

Tree-based algorithms are among the most powerful and popular techniques in applied machine learning, especially for structured, tabular data. They are known for high accuracy, handling non-linear relationships well, and requiring less data preprocessing than linear models.

## 6.1 Decision Trees
A Decision Tree is a flowchart-like structure where each internal node represents a "test" on a feature (e.g., "Is Age > 30?"), each branch represents the outcome of the test, and each leaf node represents a class label (in classification) or a continuous value (in regression).

### 6.1.1 How Trees Split (Information Gain)
The tree builds itself by splitting the dataset into smaller and smaller subsets. But how does it choose which feature to split on at the very top? It looks for the feature that perfectly separates the classes the best.

*   **Gini Impurity:** Measures the probability of a randomly chosen element being incorrectly classified if it was randomly labeled according to the distribution of labels in the node. A perfectly pure node has a Gini of 0.
*   **Entropy & Information Gain:** Entropy is a measure of chaos or disorder in a set. Information Gain is the reduction in Entropy after a dataset is split on an attribute. The tree chooses the split that maximizes Information Gain.

### 6.1.2 Pros and Cons of a Single Tree
*   **Pros:** Highly interpretable (you can visualize the tree and explain exactly *why* it made a decision). Requires no feature scaling. Can handle both numerical and categorical data natively.
*   **Cons:** A single Decision Tree is incredibly prone to **overfitting**. If left unconstrained, it will grow until every leaf node contains exactly one data point, memorizing the training data but failing on new data. 

## 6.2 Ensemble Learning
Ensemble learning is the concept of combining multiple weak machine learning models (often decision trees) to create one powerful, highly accurate "super model." There are two main strategies: Bagging and Boosting.

## 6.3 Bagging: Random Forest
**Bagging (Bootstrap Aggregating)** involves training multiple independent models in parallel on random subsets of the data, and then aggregating their predictions.

### 6.3.1 The Random Forest Algorithm
A Random Forest is an ensemble of hundreds or thousands of Decision Trees.
1.  **Bootstrapping:** It randomly samples the training dataset *with replacement* to create hundreds of slightly different mini-datasets.
2.  **Random Subspaces:** When building each tree, at every single split, it is only allowed to look at a random subset of the features (e.g., only 3 out of 10 features). This forces the trees to be diverse and uncorrelated.
3.  **Aggregation:** For classification, all trees vote on the final prediction (majority rules). For regression, their predictions are averaged.

*   **Why it works:** By averaging hundreds of slightly overfitted, uncorrelated trees, the Random Forest drastically reduces variance, resulting in a highly robust model that rarely overfits.

## 6.4 Boosting: Gradient Boosting Machines (GBM)
**Boosting** is a sequential ensemble method. Instead of training independent trees in parallel, it trains trees sequentially. Each new tree specifically tries to correct the errors made by the previous trees.

### 6.4.1 Gradient Boosting
1.  It starts with a simple "dummy" prediction (e.g., the average of the target variable).
2.  It calculates the **Residuals** (the error: Actual - Predicted).
3.  It trains a new, shallow Decision Tree (a "weak learner") to predict the *Residuals*, not the actual target.
4.  It adds this new tree's predictions to the running total (scaled by a Learning Rate) to update the model.
5.  It repeats steps 2-4 hundreds of times.

### 6.4.2 State-of-the-Art Implementations
Standard GBM is slow because trees must be built one after the other. Modern libraries have revolutionized this algorithm to make it incredibly fast and accurate.
*   **XGBoost (eXtreme Gradient Boosting):** Uses advanced mathematics (second-order gradients), hardware optimization, and extreme regularization to build trees faster and prevent overfitting. It dominated Kaggle competitions for years.
*   **LightGBM:** Developed by Microsoft. Instead of growing trees level-by-level (depth-wise), it grows trees leaf-by-leaf (best-first). It is dramatically faster than XGBoost on massive datasets and uses less memory.
*   **CatBoost:** Developed by Yandex. Specifically optimized to handle categorical variables automatically without the need for One-Hot Encoding, often achieving better accuracy out-of-the-box.
