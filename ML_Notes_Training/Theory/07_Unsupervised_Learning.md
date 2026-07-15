# 7. Unsupervised Learning

Unsupervised learning involves training a machine learning algorithm on a dataset that has no labels or predefined answers. The algorithm must discover the hidden structure, patterns, or groupings within the data on its own.

## 7.1 Clustering Algorithms
Clustering is the most common unsupervised learning task. It involves dividing the data points into a number of groups (clusters) such that data points in the same groups are more similar to other data points in the same group than those in other groups.

### 7.1.1 K-Means Clustering
The goal of K-Means is to partition data into $K$ distinct, non-overlapping clusters.
1.  **Initialization:** The user defines the number of clusters ($K$). The algorithm randomly places $K$ centroids (the center points of the clusters) in the data space.
2.  **Assignment:** Every data point is assigned to its closest centroid (usually calculated via Euclidean distance).
3.  **Update:** The algorithm recalculates the exact center of all the points assigned to a cluster, and moves the centroid to that new center.
4.  **Repeat:** Steps 2 and 3 repeat until the centroids stop moving (convergence).

*   **Pros:** Fast, simple, and scales well to massive datasets.
*   **Cons:** You must manually choose $K$ beforehand. It assumes clusters are spherical and equal in size, failing on complex geometric shapes (like a "donut" shape). It is highly sensitive to outliers.

### 7.1.2 Hierarchical Clustering
Unlike K-Means, you do not need to specify the number of clusters upfront. It builds a hierarchy of clusters.
*   **Agglomerative (Bottom-Up):** 
    1. Starts with every single data point as its own cluster.
    2. Finds the two closest clusters and merges them into one.
    3. Repeats until all data points are merged into a single massive cluster.
*   **Dendrogram:** The history of these merges can be visualized in a tree-like diagram called a Dendrogram. By drawing a horizontal line across the dendrogram at a specific height, you can choose how many clusters you want.
*   **Cons:** Extremely computationally expensive. Not suitable for large datasets.

### 7.1.3 DBSCAN (Density-Based Spatial Clustering of Applications with Noise)
DBSCAN groups together points that are closely packed together (high density) and marks points that lie alone in low-density regions as outliers (noise).
*   **Parameters:** 
    *   $\epsilon$ (epsilon): The maximum distance between two points for them to be considered neighbors.
    *   *MinPts*: The minimum number of points required to form a dense region (a cluster).
*   **Pros:** Can discover clusters of completely arbitrary geometric shapes. It does not require specifying the number of clusters. It automatically identifies and isolates outliers.
*   **Cons:** Struggles if clusters have varying densities.

## 7.2 Association Rule Learning
Association rule learning is used to discover interesting relations between variables in large databases. It is famously used for "Market Basket Analysis".

### 7.2.1 Apriori Algorithm
The Apriori algorithm is designed to operate on databases containing transactions (e.g., collections of items bought by customers). It seeks to find rules like: "If a customer buys Diapers and Milk, they are 70% likely to also buy Beer."

*   **Support:** How frequently the itemset appears in the dataset. 
    *   $Support(A) = \frac{\text{Transactions containing A}}{\text{Total Transactions}}$
*   **Confidence:** How often the rule has been found to be true. 
    *   $Confidence(A \rightarrow B) = \frac{\text{Transactions containing both A and B}}{\text{Transactions containing A}}$
*   **Lift:** The ratio of the observed support to that expected if X and Y were independent. 
    *   $Lift > 1$ means A and B appear together more often than expected by chance.
    *   $Lift = \frac{Confidence(A \rightarrow B)}{Support(B)}$
