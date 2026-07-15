# 6. Autoencoders and Representation Learning

Autoencoders are a specific type of neural network designed for **Unsupervised Learning** (specifically, self-supervised learning). Their goal is not to predict a label $y$ from features $X$, but rather to learn an efficient, compressed representation of the input data $X$ itself.

An Autoencoder tries to output an exact copy of its input. (Output = Input).

## 6.1 The Architecture
If you build a network where the output simply copies the input, the network learns nothing. To force the network to learn meaningful features, you create an intentional bottleneck.

An Autoencoder consists of two main parts:
1.  **Encoder:** A neural network that compresses the high-dimensional input data (e.g., a 784-pixel image) into a low-dimensional "Latent Space" representation (e.g., a 32-number vector).
2.  **Decoder:** A neural network that takes the compressed 32-number vector and tries to reconstruct the original 784-pixel image as accurately as possible.

*   **The Bottleneck (Latent Space):** Because the network *must* pass the data through this tiny bottleneck, it cannot simply memorize the data. It is forced to learn the most critical, fundamental features of the data to successfully reconstruct it.

## 6.2 Types of Autoencoders

### 6.2.1 Vanilla (Undercomplete) Autoencoders
The simplest form. The latent space dimension is strictly smaller than the input dimension. Used primarily for non-linear dimensionality reduction (a more powerful, neural-network version of PCA).

### 6.2.2 Sparse Autoencoders
Instead of using a physical bottleneck (fewer neurons), Sparse Autoencoders have a latent space that can be larger than the input. However, they add a severe L1 regularization penalty to the activations of the hidden layer.
*   **Result:** The network is forced to represent the data using only a tiny handful of active neurons at any one time (sparsity), forcing it to learn highly distinct, specialized features.

### 6.2.3 Denoising Autoencoders
A brilliant technique for feature extraction. 
1.  You take a clean image and intentionally corrupt it by adding random noise (static).
2.  You feed the *noisy* image into the Encoder.
3.  You calculate the Loss Function by comparing the Decoder's output to the original, *clean* image.
*   **Result:** The Autoencoder cannot just memorize the pixels. It is forced to mathematically learn the difference between "signal" (the actual object) and "noise," becoming a highly robust feature extractor (and a great tool for removing watermarks or static from images).

## 6.3 Variational Autoencoders (VAEs)
Standard autoencoders are deterministic; if you pass the same image in, you get the exact same vector out. The latent space is discontinuous (meaning if you pick a random point in the latent space and decode it, you will likely get garbage).

**VAEs are Generative Models.**
Instead of mapping an input to a single fixed vector, the Encoder in a VAE maps the input to a **Probability Distribution** (a mean and a standard deviation).

1.  The Encoder outputs a mean ($\mu$) and a variance ($\sigma^2$) defining a normal distribution.
2.  The network *samples* a random point from this specific distribution.
3.  The Decoder reconstructs the image from that sampled point.

*   **The Result:** VAEs force the latent space to be continuous and organized. If you train a VAE on faces, you can pick a random point in the latent space, pass it to the Decoder, and it will generate a brand new, realistic face that never existed in the training data. You can also do "latent space arithmetic" (e.g., taking the vector for a smiling face, subtracting a neutral face, and adding it to a different person to make them smile).
