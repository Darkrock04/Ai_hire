# 2. Mathematics for Machine Learning

Machine Learning is fundamentally applied mathematics. While modern libraries (like Scikit-Learn or PyTorch) abstract much of the math away into single lines of code, a deep understanding of the underlying mathematics is crucial for choosing the right algorithms, diagnosing errors, and inventing new architectures.

The three pillars of ML mathematics are Linear Algebra, Calculus, and Probability/Statistics.

## 2.1 Linear Algebra
Linear algebra is the mathematics of data. It provides the structures (vectors and matrices) used to hold data and the rules for manipulating them.

### 2.1.1 Vectors and Matrices
*   **Scalar:** A single number (e.g., 5). Represents a zero-dimensional tensor.
*   **Vector:** A 1D array of numbers. Represents a point in space. In ML, a single row of a dataset (one observation) is often represented as a feature vector $x = [x_1, x_2, ..., x_n]$.
*   **Matrix:** A 2D array of numbers (rows and columns). A dataset is typically represented as a matrix $X$, where rows are observations and columns are features.
*   **Tensor:** An n-dimensional array. A scalar is a 0D tensor, a vector is 1D, a matrix is 2D. A color image is a 3D tensor (Height, Width, Color Channels).

### 2.1.2 Key Operations
*   **Dot Product:** The sum of the products of the corresponding entries of two sequences of numbers. Crucial for calculating projections and neural network activations.
    *   $A \cdot B = \sum_{i=1}^n a_i b_i$
*   **Matrix Multiplication:** The cornerstone of ML computation. To multiply matrix $A$ and matrix $B$, the number of columns in $A$ must equal the number of rows in $B$.
*   **Transpose:** Flipping a matrix over its diagonal, switching the row and column indices. Denoted as $A^T$.
*   **Inverse:** A matrix $A^{-1}$ such that $A A^{-1} = I$ (Identity Matrix). Used in solving systems of linear equations (e.g., the Normal Equation for Linear Regression).

### 2.1.3 Eigenvalues and Eigenvectors
An eigenvector of a linear transformation is a non-zero vector that changes at most by a scalar factor (the eigenvalue) when that linear transformation is applied to it.
*   $A v = \lambda v$ (where $A$ is a square matrix, $v$ is the eigenvector, and $\lambda$ is the eigenvalue).
*   **Importance in ML:** They are the foundation of Principal Component Analysis (PCA) used for dimensionality reduction. They identify the axes of greatest variance in the data.

## 2.2 Calculus
Calculus, specifically differential calculus, is the mathematics of change. In ML, we use calculus to figure out how to change our model's internal parameters (weights) to minimize errors.

### 2.2.1 Derivatives and Gradients
*   **Derivative:** Represents the instantaneous rate of change of a function with respect to a single variable. It tells us the slope of a curve at a given point.
*   **Partial Derivative:** When a function has multiple variables (like an ML model with thousands of weights), the partial derivative measures how the function changes as *one* specific variable changes, while holding all others constant.
*   **Gradient:** A vector containing all the partial derivatives of a function. The gradient points in the direction of the *steepest ascent* of a function.

### 2.2.2 Optimization: Gradient Descent
To minimize the error (Loss Function) of a model, we want to find the lowest point on the loss curve.
1. We calculate the gradient of the loss function with respect to the model's weights.
2. Because the gradient points *up* the hill, we take a small step in the *opposite* direction of the gradient (steepest descent).
3. The size of the step is controlled by the **Learning Rate** ($\alpha$).
4. Update rule: $Weight_{new} = Weight_{old} - \alpha \times Gradient$

### 2.2.3 The Chain Rule
The chain rule is used to calculate the derivative of composite functions.
*   If $y = f(u)$ and $u = g(x)$, then $\frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx}$
*   **Importance in ML:** The Chain Rule is the mathematical engine behind **Backpropagation** in Neural Networks, allowing us to calculate gradients across multiple interconnected layers.

## 2.3 Probability and Statistics
Probability deals with predicting the likelihood of future events, while statistics involves the analysis of past data. ML lies exactly at this intersection.

### 2.3.1 Probability Distributions
*   **Normal (Gaussian) Distribution:** The famous "bell curve." Many ML algorithms assume data follows a normal distribution. It is defined by its Mean ($\mu$) and Standard Deviation ($\sigma$).
*   **Bernoulli/Binomial Distribution:** Used for discrete, binary outcomes (e.g., coin flips, spam vs. non-spam classification).

### 2.3.2 Bayes' Theorem
Describes the probability of an event based on prior knowledge of conditions that might be related to the event.
*   $P(A|B) = \frac{P(B|A) \cdot P(A)}{P(B)}$
*   **Importance in ML:** The foundation of Naive Bayes classifiers and Bayesian inference. It updates our beliefs (Prior) based on new evidence (Likelihood) to get a new belief (Posterior).

### 2.3.3 Statistical Concepts
*   **Mean, Median, Mode:** Measures of central tendency.
*   **Variance and Standard Deviation:** Measures of the spread or dispersion of data around the mean.
*   **Covariance and Correlation:** Measures of how two variables relate to each other.
    *   *Positive correlation:* As X goes up, Y goes up.
    *   *Negative correlation:* As X goes up, Y goes down.
    *   *Zero correlation:* No linear relationship.
*   **Hypothesis Testing & p-values:** Used in feature selection to determine if a feature has a statistically significant relationship with the target variable.
