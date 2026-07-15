# 8. Model Evaluation and Selection

Training a model is only half the battle. Evaluating its performance properly is arguably more important. A model that looks perfectly accurate during training might fail spectacularly in the real world if evaluation is handled poorly.

## 8.1 The Bias-Variance Tradeoff
This is the central problem in supervised machine learning.
*   **Bias (Underfitting):** The model is too simple to capture the underlying patterns in the data. It makes strong, incorrect assumptions. (e.g., Trying to fit a straight line to a U-shaped curve). Both training error and test error are high.
*   **Variance (Overfitting):** The model is too complex. It doesn't just learn the underlying pattern; it memorizes the random noise in the training data. Training error is near zero, but test error is incredibly high.
*   **The Goal:** Find the "sweet spot" of complexity where both bias and variance are minimized.

## 8.2 Cross-Validation
Relying on a single Train/Test split is risky. What if all the "hard" examples accidentally ended up in the test set? Or all the "easy" ones?

### 8.2.1 K-Fold Cross-Validation
1.  The training data is randomly divided into $K$ equal-sized subsets (folds). Usually $K=5$ or $K=10$.
2.  The model is trained $K$ times.
3.  In each iteration, one fold is held out as the validation set, and the model is trained on the remaining $K-1$ folds.
4.  The final performance score is the average of the scores from all $K$ iterations.
*   **Benefit:** Provides a much more robust and reliable estimate of how the model will perform on unseen data.

## 8.3 Classification Metrics
Accuracy is often a terrible metric, especially for **imbalanced datasets**. If 99% of transactions are legitimate and 1% are fraud, a "dumb" model that just predicts "Legitimate" every single time will be 99% accurate, but utterly useless.

### 8.3.1 The Confusion Matrix
A table showing actual vs. predicted classifications.
*   **True Positives (TP):** Predicted Fraud, Actual Fraud.
*   **True Negatives (TN):** Predicted Legitimate, Actual Legitimate.
*   **False Positives (FP):** Predicted Fraud, Actual Legitimate (Type I Error).
*   **False Negatives (FN):** Predicted Legitimate, Actual Fraud (Type II Error).

### 8.3.2 Advanced Metrics
*   **Precision:** Out of all the instances the model *predicted* as Positive, how many were actually Positive?
    *   $Precision = \frac{TP}{TP + FP}$
    *   Important when False Positives are very costly (e.g., spam filter classifying an important email as spam).
*   **Recall (Sensitivity):** Out of all the *actual* Positives, how many did the model find?
    *   $Recall = \frac{TP}{TP + FN}$
    *   Important when False Negatives are fatal (e.g., cancer detection. You'd rather have a false alarm than miss a tumor).
*   **F1-Score:** The harmonic mean of Precision and Recall. Used when you need a balance between the two.
    *   $F1 = 2 \cdot \frac{Precision \cdot Recall}{Precision + Recall}$

### 8.3.3 ROC Curve and AUC
*   **ROC Curve (Receiver Operating Characteristic):** A graph showing the performance of a classification model at all classification thresholds. It plots the True Positive Rate (Recall) against the False Positive Rate.
*   **AUC (Area Under the Curve):** Represents the probability that the model ranks a random positive example more highly than a random negative example. An AUC of 1.0 is perfect; 0.5 is random guessing.

## 8.4 Regression Metrics
How do we evaluate models predicting continuous numbers?

*   **Mean Absolute Error (MAE):** The average of the absolute differences between predictions and actual values. Easy to interpret (it's in the same units as the target).
*   **Mean Squared Error (MSE):** The average of the squared differences. Heavily penalizes large errors/outliers.
*   **Root Mean Squared Error (RMSE):** The square root of MSE. It brings the error metric back into the original units of the target variable, making it easier to interpret while still penalizing outliers.
*   **R-Squared ($R^2$):** The proportion of the variance in the dependent variable that is predictable from the independent variables. A score of 1.0 is perfect; 0.0 means the model is no better than just predicting the average value every time.
