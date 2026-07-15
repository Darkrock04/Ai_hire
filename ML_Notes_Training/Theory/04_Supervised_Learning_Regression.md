# 4. Supervised Learning: Regression

Regression is a subcategory of supervised machine learning where the goal is to predict a **continuous numerical output** (a real number) based on one or more input features. For example, predicting the price of a house, the temperature tomorrow, or the salary of an employee.

## 4.1 Linear Regression
Linear Regression is the fundamental starting point of predictive modeling. It assumes a linear relationship between the input variables (X) and the single output variable (y).

### 4.1.1 Simple Linear Regression
When there is only one input feature.
*   **Hypothesis Function:** $y = \theta_0 + \theta_1 x$
    *   $y$ is the predicted value.
    *   $x$ is the input feature.
    *   $\theta_0$ is the y-intercept (bias).
    *   $\theta_1$ is the slope (weight of the feature).
*   **Goal:** Find the best values for $\theta_0$ and $\theta_1$ that draw the "line of best fit" through the data points, minimizing the distance between the line and the actual data points.

### 4.1.2 Multiple Linear Regression
When there are multiple input features.
*   **Hypothesis Function:** $y = \theta_0 + \theta_1 x_1 + \theta_2 x_2 + ... + \theta_n x_n$
*   Instead of fitting a line in 2D space, the model fits a hyperplane in n-dimensional space.

### 4.1.3 Cost Function (Mean Squared Error - MSE)
To figure out how "wrong" a specific line of best fit is, we use a Cost Function. For linear regression, the most common is MSE.
*   $MSE = \frac{1}{n} \sum_{i=1}^n (y_i - \hat{y}_i)^2$
*   It measures the average squared difference between the actual values ($y_i$) and the predicted values ($\hat{y}_i$). Squaring ensures negative errors don't cancel out positive errors and heavily penalizes large errors.

### 4.1.4 Optimization (Finding the minimum MSE)
*   **Normal Equation:** A closed-form mathematical solution that solves for the optimal $\theta$ in one step using matrix inversion. Fast for small datasets, but computationally impossible for datasets with millions of features.
*   **Gradient Descent:** An iterative optimization algorithm. It starts with random weights, calculates the gradient of the MSE, and takes small steps down the error curve until it reaches the global minimum.

## 4.2 Polynomial Regression
What if the data isn't a straight line? What if it's a curve? 
Polynomial Regression is still considered a "linear" model mathematically (because it is linear with respect to its weights), but it transforms the original features by raising them to a power.
*   **Equation:** $y = \theta_0 + \theta_1 x + \theta_2 x^2 + \theta_3 x^3$
*   **Danger:** High-degree polynomials are incredibly prone to **overfitting**. They will twist and turn to pass through every single training point, but will completely fail to generalize to new data.

## 4.3 Regularized Regression
When a model has too many features, or when features are highly correlated, linear regression can overfit, resulting in massive weight values ($\theta$). Regularization is the process of deliberately adding a penalty to the Cost Function to restrict the size of the weights, forcing the model to be simpler.

### 4.3.1 Ridge Regression (L2 Regularization)
*   Adds a penalty equal to the **square of the magnitude** of coefficients.
*   $Cost = MSE + \lambda \sum \theta_i^2$
*   **Effect:** It shrinks all weights towards zero, but never exactly to zero. It is excellent at handling multicollinearity (highly correlated features).

### 4.3.2 Lasso Regression (L1 Regularization)
*   Adds a penalty equal to the **absolute value of the magnitude** of coefficients.
*   $Cost = MSE + \lambda \sum |\theta_i|$
*   **Effect:** Lasso can shrink weights *exactly to zero*. Therefore, Lasso acts as an automatic **Feature Selector**, completely removing useless features from the model.

### 4.3.3 Elastic Net
*   A hybrid combining both L1 and L2 penalties.
*   It inherits the feature selection property of Lasso while maintaining the stability of Ridge. It is controlled by an additional parameter that determines the ratio between L1 and L2.
