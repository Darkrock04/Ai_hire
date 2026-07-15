# 1. Introduction and Foundations of Deep Learning

Deep Learning is a specialized sub-field of Machine Learning based on Artificial Neural Networks (ANNs) with multiple layers. The "deep" in Deep Learning refers to the number of hidden layers the network has. 

## 1.1 Biological Inspiration
Neural networks were loosely inspired by the human brain. 
*   **Biological Neuron:** Has dendrites (receives signals), a soma (cell body that processes signals), and an axon (passes the signal to the next neuron if a certain threshold is reached).
*   **Artificial Neuron (Perceptron):** Takes multiple numerical inputs ($x$), multiplies them by corresponding weights ($w$), sums them up, adds a bias ($b$), and passes the result through an Activation Function to determine the output.

## 1.2 The Multi-Layer Perceptron (MLP)
A single Perceptron is highly limited; it can only solve linearly separable problems. By stacking them together into layers, we create a Multi-Layer Perceptron, the most fundamental Deep Learning architecture.

*   **Input Layer:** Receives the raw data features. The number of neurons equals the number of features.
*   **Hidden Layers:** The layers between input and output. A network with more than one hidden layer is considered "deep". These layers learn hierarchical, non-linear representations of the data.
*   **Output Layer:** The final layer that makes the prediction. 
    *   1 neuron (Linear activation) for Regression.
    *   1 neuron (Sigmoid activation) for Binary Classification.
    *   $N$ neurons (Softmax activation) for Multi-class Classification.

## 1.3 Activation Functions
Without activation functions, a Neural Network, no matter how many layers deep, would just be a giant linear regression model. Activation functions introduce **non-linearity**, allowing the network to learn incredibly complex patterns and shapes.

### 1.3.1 Sigmoid
*   **Formula:** $\sigma(x) = \frac{1}{1 + e^{-x}}$
*   Squashes input values to a range between 0 and 1.
*   **Pros:** Perfect for outputting probabilities in binary classification.
*   **Cons:** Suffers severely from the **Vanishing Gradient Problem**. The derivative of Sigmoid maxes out at 0.25. If you multiply many small derivatives together during backpropagation in a deep network, the gradient becomes almost zero, and the earliest layers stop learning entirely.

### 1.3.2 Tanh (Hyperbolic Tangent)
*   **Formula:** $\tanh(x) = \frac{e^x - e^{-x}}{e^x + e^{-x}}$
*   Squashes values between -1 and 1. Zero-centered, which makes optimization easier than Sigmoid, but still suffers from vanishing gradients.

### 1.3.3 ReLU (Rectified Linear Unit)
*   **Formula:** $f(x) = \max(0, x)$
*   Returns the input directly if it's positive; returns zero if it's negative.
*   **Pros:** The standard default for hidden layers. It completely solves the vanishing gradient problem for positive values (derivative is always 1). It is computationally extremely cheap.
*   **Cons:** **The "Dying ReLU" Problem**. If a large weight update pushes a neuron's input into the negative range permanently, it will always output 0, its gradient will always be 0, and the neuron will effectively "die" and never learn again.

### 1.3.4 Leaky ReLU & GELU
*   **Leaky ReLU:** Fixes the Dying ReLU problem by allowing a small, non-zero gradient (e.g., 0.01) when the input is negative.
*   **GELU (Gaussian Error Linear Unit):** A smoother version of ReLU used in state-of-the-art models like Transformers (GPT, BERT).

### 1.3.5 Softmax
*   Used exclusively in the Output Layer for Multi-class classification.
*   It takes a vector of arbitrary real-valued scores (logits) and squashes them into a vector of values between 0 and 1 that sum exactly to 1.0, representing a probability distribution across the classes.
