# 3. Data Preprocessing and Feature Engineering

Machine learning models are only as good as the data fed into them. A common industry saying is "Garbage In, Garbage Out." Data Preprocessing and Feature Engineering are the critical steps taken to transform raw, messy data into a clean, structured format that algorithms can understand and learn from.

## 3.1 Data Preprocessing: Cleaning the Data
Real-world data is notoriously messy. It contains missing values, extreme outliers, and inconsistent formatting.

### 3.1.1 Handling Missing Data (Imputation)
Algorithms generally cannot handle missing (Null or NaN) values. 
*   **Deletion:** 
    *   *Listwise deletion:* Dropping entire rows with any missing values. (Only acceptable if a tiny fraction of data is missing).
    *   *Dropping Columns:* If a feature is 90% missing, it's often best to drop the entire column.
*   **Basic Imputation:**
    *   Replacing missing numerical values with the **Mean** or **Median** of that column.
    *   Replacing missing categorical values with the **Mode** (most frequent value).
*   **Advanced Imputation:**
    *   *Predictive Imputation (e.g., KNN Imputer):* Using other features to predict and fill in the missing values.

### 3.1.2 Handling Outliers
Outliers are extreme values that deviate significantly from the rest of the data. They can heavily skew models like Linear Regression.
*   **Detection:** Using Z-scores (values > 3 standard deviations from the mean) or the IQR method (Interquartile Range, spotting data outside $Q1 - 1.5*IQR$ and $Q3 + 1.5*IQR$).
*   **Treatment:**
    *   *Removal:* If they are anomalies or data entry errors.
    *   *Capping/Clipping:* Replacing extreme values with a maximum/minimum threshold.
    *   *Transformation:* Applying a logarithmic transformation can reduce the impact of extreme positive skew.

## 3.2 Data Transformation: Scaling and Normalization
Many algorithms (like KNN, SVM, and Neural Networks) use distance calculations (like Euclidean distance). If one feature is measured in thousands (e.g., Salary) and another in single digits (e.g., Years of Experience), the larger feature will mathematically dominate the distance calculation, destroying the model.

*   **Standardization (Z-score scaling):** Transforms data to have a mean of 0 and a standard deviation of 1. Preserves outliers but centers the data.
    *   Formula: $z = \frac{x - \mu}{\sigma}$
*   **Normalization (Min-Max Scaling):** Squeezes all data into a fixed range, usually between 0 and 1. Highly sensitive to outliers.
    *   Formula: $x_{norm} = \frac{x - min(x)}{max(x) - min(x)}$
*   **Robust Scaler:** Scales features using statistics that are robust to outliers (uses median and IQR instead of mean and standard deviation).

## 3.3 Encoding Categorical Data
Machine learning models require numerical input. They cannot perform math on strings like "Red", "Green", or "Blue". 

*   **Label Encoding:** Assigns a unique integer to each category (e.g., Red=0, Green=1, Blue=2). 
    *   *Danger:* Algorithms may misinterpret these integers as having mathematical weight (thinking Blue is "greater than" Red). Only use for **Ordinal** data (data with a natural order, like "Small", "Medium", "Large").
*   **One-Hot Encoding:** Creates a new binary column (0 or 1) for every unique category. 
    *   If color is Red, the "Is_Red" column is 1, and "Is_Green"/"Is_Blue" are 0.
    *   *Danger:* Can cause the "Curse of Dimensionality" if a column has hundreds of unique categories (e.g., Zip Codes).
*   **Target Encoding:** Replaces a categorical value with the mean of the target variable for that category. Powerful, but prone to data leakage if not done carefully inside cross-validation.

## 3.4 Feature Engineering
Feature Engineering is the art and science of creating *new* features from existing ones to help the model learn better representations of the underlying problem.

*   **Polynomial Features:** Creating non-linear combinations of features (e.g., multiplying Feature A by Feature B, or squaring Feature A).
*   **Binning/Discretization:** Converting continuous numerical variables into categorical "bins" (e.g., converting "Age" into "Age Groups: 18-25, 26-40, 41+").
*   **Date/Time Extraction:** Breaking a single timestamp ("2023-10-31 15:30:00") into highly useful individual features (Year, Month, Day of Week, Is_Weekend, Hour).

## 3.5 Dimensionality Reduction
When you have too many features, models take longer to train and are more prone to overfitting (the Curse of Dimensionality).

*   **Feature Selection:** Keeping only the most relevant features.
    *   *Filter Methods:* Using statistical tests (correlation, Chi-Square) to select features independently of the model.
    *   *Wrapper Methods:* Training models on different subsets of features to find the best combination (e.g., Recursive Feature Elimination).
*   **Feature Extraction (PCA):** Principal Component Analysis (PCA) mathematically compresses the original features into a smaller set of entirely new, uncorrelated features (Principal Components) that retain as much variance (information) from the original data as possible.
*   **t-SNE & UMAP:** Non-linear dimensionality reduction techniques primarily used to reduce high-dimensional data down to 2D or 3D for visualization.
