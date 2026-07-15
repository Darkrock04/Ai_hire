# 1. Introduction to Machine Learning

Machine Learning (ML) is a subset of Artificial Intelligence (AI) that provides systems the ability to automatically learn and improve from experience without being explicitly programmed. While traditional programming relies on hardcoded rules to evaluate data and produce answers, machine learning uses data and answers to discover the underlying rules.

## 1.1 AI vs. ML vs. DL
To understand where ML sits in the broader landscape, it helps to visualize a nested hierarchy:

1. **Artificial Intelligence (AI):** The broadest concept. Any technique that enables computers to mimic human intelligence, using logic, if-then rules, decision trees, and machine learning.
2. **Machine Learning (ML):** A subset of AI that includes statistical techniques that enable machines to improve at tasks with experience. Includes algorithms like Support Vector Machines, Random Forests, and Linear Regression.
3. **Deep Learning (DL):** A specialized subset of ML composed of Artificial Neural Networks (ANNs) that adapt and learn from vast amounts of data, inspired by the human brain.

## 1.2 The Core Terminology
*   **Dataset:** A collection of data used to train, test, and validate a model.
*   **Features (X):** The independent variables or input variables in the dataset. These are the measurable properties of the phenomenon being observed.
*   **Labels/Target (y):** The dependent variable or output variable. This is what the model is trying to predict.
*   **Training:** The process of feeding data to an algorithm so it can learn the relationships between features and the target.
*   **Model:** The mathematical representation or "brain" generated as a result of training an algorithm on a dataset.
*   **Inference/Prediction:** Using the trained model to make predictions on new, unseen data.

## 1.3 Types of Machine Learning

Machine learning is generally categorized into three main paradigms based on how the algorithm is trained.

### 1.3.1 Supervised Learning
The most common type of ML. The algorithm is trained on a *labeled* dataset, meaning the data includes the correct answers (labels). The model learns the mapping function from the input to the output.

**Sub-categories:**
*   **Regression:** Predicting a continuous numerical value (e.g., predicting the price of a house based on its square footage).
*   **Classification:** Predicting a discrete class or category (e.g., classifying an email as "Spam" or "Not Spam").

### 1.3.2 Unsupervised Learning
The algorithm is trained on an *unlabeled* dataset. The model must figure out the hidden structures, patterns, or relationships within the data on its own without predefined correct answers.

**Common Tasks:**
*   **Clustering:** Grouping similar data points together (e.g., customer segmentation based on purchasing behavior).
*   **Dimensionality Reduction:** Reducing the number of random variables under consideration (features) while preserving as much variance as possible (e.g., Principal Component Analysis).
*   **Association:** Discovering rules that describe large portions of the data (e.g., "People who buy X also tend to buy Y").

### 1.3.3 Reinforcement Learning
An area of ML concerned with how software agents ought to take actions in an environment to maximize some notion of cumulative reward. It learns through a trial-and-error process.

**Key Components:**
*   **Agent:** The learner or decision-maker.
*   **Environment:** Everything the agent interacts with.
*   **State:** The current situation returned by the environment.
*   **Action:** What the agent chooses to do.
*   **Reward:** The feedback from the environment based on the action taken.

## 1.4 A Brief History and Evolution
*   **1950s:** Alan Turing publishes "Computing Machinery and Intelligence," introducing the Turing Test. Arthur Samuel writes the first computer learning program (playing checkers).
*   **1980s:** The rise of Expert Systems (rule-based AI) and the formalization of Backpropagation, which would later power Deep Learning.
*   **1990s:** A shift from knowledge-driven to data-driven approaches. Support Vector Machines (SVM) become highly popular.
*   **2000s:** The term "Deep Learning" gains traction.
*   **2010s:** The explosion of Deep Learning due to the availability of massive datasets (Big Data) and the computational power of GPUs (e.g., AlexNet winning the ImageNet competition in 2012).

## 1.5 Ethics and Bias in ML
As ML systems become more integrated into society, ethical considerations are paramount:
*   **Algorithmic Bias:** Models learn from historical data. If the historical data contains human biases (e.g., racial, gender), the model will learn and perpetuate those biases.
*   **Explainability (XAI):** Many powerful models (like Deep Neural Networks) act as "black boxes," making it difficult to understand *why* they made a specific decision.
*   **Data Privacy:** ML requires vast amounts of data, raising concerns about consent, anonymity, and data security.
