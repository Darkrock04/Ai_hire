# 2. Optimization and Backpropagation

How does a neural network actually learn? It's entirely powered by two phases: Forward Propagation (guessing) and Backward Propagation (learning).

## 2.1 Forward Propagation
1. Data flows from the input layer through the hidden layers.
2. At each neuron, inputs are multiplied by weights, summed, and passed through an activation function.
3. The network eventually outputs a prediction ($\hat{y}$).

## 2.2 Loss Functions
To learn, the network must know how wrong its prediction was. The Loss Function quantifies this error.
*   **MSE (Mean Squared Error):** Used for Regression. Averages the squared differences between predicted and actual values.
*   **Binary Cross-Entropy (Log Loss):** Used for Binary Classification. Penalizes confident but wrong predictions heavily.
*   **Categorical Cross-Entropy:** Used for Multi-class Classification in conjunction with a Softmax output layer.

## 2.3 Backpropagation (The Engine of Learning)
Backpropagation is the algorithm that calculates how much every single weight and bias in the network contributed to the overall error.

1.  It calculates the derivative of the Loss Function with respect to the output.
2.  It then uses the **Chain Rule of Calculus** to physically travel backwards through the network layer by layer.
3.  It calculates the gradient (the partial derivative) for every single weight. This gradient tells the network: "If I increase this specific weight by a tiny amount, will the total error go up or down, and by how much?"

## 2.4 Gradient Descent and Optimizers
Once the gradients are calculated via Backpropagation, an Optimizer uses those gradients to actually update the weights and improve the model.

### 2.4.1 Stochastic Gradient Descent (SGD)
*   Standard Gradient Descent updates the weights after looking at the *entire* dataset. This is too slow for Deep Learning.
*   **Stochastic GD** updates the weights after looking at a single data point. It is very fast but highly erratic and chaotic.
*   **Mini-Batch SGD:** The industry standard. Updates weights after looking at a small batch (e.g., 32, 64, or 128 data points). Balances speed and stability.

### 2.4.2 The Problem with SGD
SGD struggles with ravines (areas where the error surface curves much more steeply in one dimension than another). It tends to oscillate wildly across the slopes of the ravine while making slow progress towards the bottom.

### 2.4.3 Momentum
Momentum helps accelerate SGD in the relevant direction and dampens oscillations. It works exactly like physics: a ball rolling down a hill builds up momentum. It calculates the current update by taking a fraction of the *previous* update into account.

### 2.4.4 Adaptive Optimizers (RMSprop & Adam)
In standard SGD, every single weight uses the exact same Learning Rate ($\alpha$). But what if some weights need to change quickly, and others slowly?

*   **RMSprop (Root Mean Square Propagation):** Keeps a moving average of the squared gradients for each weight. It divides the learning rate by this average. 
    *   *Result:* Weights with historically massive gradients get their learning rate scaled down (to prevent exploding). Weights with tiny gradients get their learning rate scaled up (to accelerate learning).
*   **Adam (Adaptive Moment Estimation):** The undisputed king of optimizers. Adam combines the best parts of Momentum (keeping track of the average of past gradients) and RMSprop (keeping track of the average of past *squared* gradients). It is the default optimizer for 95% of Deep Learning tasks today because it requires very little tuning of the learning rate.
