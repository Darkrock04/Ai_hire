# 4. Convolutional Neural Networks (CNNs)

Standard Dense (Fully Connected) Neural Networks completely fail at image processing. If you flatten a 1000x1000 pixel image into a 1D array of 1,000,000 pixels, a Dense layer loses all spatial context (it forgets which pixels were next to each other). Furthermore, the number of weights required would be mathematically impossible to train.

Convolutional Neural Networks (CNNs) solve this by preserving the spatial structure of images and drastically reducing the number of parameters.

## 4.1 The Convolution Operation
The core building block of a CNN. Instead of connecting every pixel to every neuron, a CNN slides a small window (called a **Filter** or **Kernel**) across the image.

*   **Filters:** A 2D matrix (e.g., 3x3 or 5x5) containing weights. As the filter slides over the image, it performs an element-wise matrix multiplication and sums the result to create a single pixel in a new "Feature Map."
*   **What they learn:** In the early layers, filters automatically learn to detect simple edges, lines, and colors. In deeper layers, they learn to detect complex shapes (eyes, wheels). In the deepest layers, they detect entire concepts (faces, cars).
*   **Strides:** How many pixels the filter shifts at a time. A stride of 1 means it moves pixel-by-pixel. A stride of 2 skips a pixel, halving the output size.
*   **Padding:** Applying convolutions reduces the size of the image and ignores the borders. "Zero-Padding" adds a border of zeros around the original image so the output feature map remains the same size as the input.

## 4.2 Pooling Layers
Pooling layers are used to aggressively downsample the feature maps, reducing the computational load and controlling overfitting, while achieving **spatial invariance** (if an eye is slightly shifted in the image, pooling ensures the network still recognizes it).

*   **Max Pooling:** Slides a window (e.g., 2x2) and only keeps the maximum value in that window. Discards 75% of the data, keeping only the most prominent features.
*   **Average Pooling:** Takes the average of the window. Less common today than Max Pooling.

## 4.3 The CNN Architecture Flow
A standard CNN architecture follows a specific pattern:
1.  **Input Image** (e.g., 224x224x3 for an RGB image).
2.  **Conv Block:** A sequence of `[CONV -> RELU -> POOLING]` layers repeated multiple times. The image shrinks in height/width but grows in depth (number of feature maps).
3.  **Flattening:** The 3D tensor is unrolled into a flat 1D vector.
4.  **Fully Connected (Dense) Layers:** Standard ANN layers that take the high-level features extracted by the convolutions and map them to the final classes.
5.  **Output Layer:** Softmax (for multi-class classification).

## 4.4 Classic CNN Architectures
The evolution of CNNs is heavily tied to the ImageNet competition (ILSVRC).

### 4.4.1 LeNet-5 (1998)
Pioneered by Yann LeCun. The first successful CNN, used to read zip codes on bank checks. It established the standard `Conv -> Pool -> Dense` architecture.

### 4.4.2 AlexNet (2012)
The model that sparked the Deep Learning revolution. It was much larger and deeper than LeNet, stacked Convolutional layers directly on top of each other, used ReLU activation (preventing vanishing gradients), and was trained on GPUs.

### 4.4.3 VGGNet (2014)
Known for its extreme simplicity and depth. It exclusively used tiny 3x3 filters. It proved that simply making a network deeper (up to 19 layers) consistently improved performance.

### 4.4.4 ResNet (Residual Networks) (2015)
As networks got deeper than 20 layers, accuracy ironically started dropping due to the vanishing gradient problem. ResNet solved this brilliantly by introducing **Skip Connections** (or Residual Blocks).
*   **Skip Connection:** Instead of forcing data to pass through every single layer, a skip connection allows the data to "jump" over several layers and add itself to the output further down the network. This provides a clear, unimpeded path for the gradient to flow all the way back to layer 1 during backpropagation, allowing the training of insanely deep networks (100+ layers).

## 4.5 Object Detection
Standard CNNs classify an entire image. What if there are multiple objects in the image, and you need to draw a bounding box around each one?
*   **YOLO (You Only Look Once):** The state-of-the-art for real-time object detection. Instead of scanning the image thousands of times (like older algorithms), YOLO passes the image through the CNN exactly once. It divides the image into a grid and simultaneously predicts bounding boxes and class probabilities for every grid cell instantly.
