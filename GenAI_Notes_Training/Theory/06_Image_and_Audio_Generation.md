# 6. Image, Audio, and Video Generation

While LLMs dominate text, Generative AI has seen equally explosive breakthroughs in multimodal generation—creating novel images, audio, and video from text descriptions.

## 6.1 Image Generation: Diffusion Models
For years, GANs (Generative Adversarial Networks) were the gold standard for image generation. However, they were notoriously unstable to train and suffered from "mode collapse" (only generating a few variations of the same image). 

Today, the state-of-the-art architectures (powering Midjourney, DALL-E 3, and Stable Diffusion) are **Diffusion Models**.

### 6.1.1 The Mechanics of Diffusion
Diffusion models are inspired by non-equilibrium thermodynamics. They operate in two distinct processes:

1.  **Forward Diffusion Process (Destroying the Image):**
    *   The model takes a pristine image (e.g., a photograph of a cat).
    *   Over a series of steps (e.g., 1000 steps), it slowly adds Gaussian noise (static) to the image.
    *   By the final step, the image is completely unrecognizable; it is pure TV static (pure noise).
2.  **Reverse Diffusion Process (Creating the Image):**
    *   A neural network (typically a U-Net architecture) is trained to *reverse* this process. 
    *   It looks at a slightly noisy image and predicts what the noise is, subtracting it to reveal a slightly cleaner image.
    *   **Generation:** To generate a brand new image, we start with a canvas of pure, random static. We pass it through the trained network 1000 times, slowly predicting and removing the noise, until a crystal-clear image emerges from the static.

### 6.1.2 Conditioning (Text-to-Image)
How do we make the static turn into a "cat riding a skateboard"? 
*   **CLIP (Contrastive Language-Image Pre-training):** Developed by OpenAI. CLIP is a model trained on millions of images and their text captions. It learns a shared mathematical space where the text vector for "dog" is mathematically identical to the image vector of a dog.
*   **Conditioning the U-Net:** During the Reverse Diffusion process, the text prompt is passed through CLIP, and the resulting vector is injected into the U-Net. This acts as a guide, forcing the U-Net to subtract noise in a very specific way that results in an image matching the text prompt.

### 6.1.3 Latent Diffusion (Stable Diffusion)
Running the diffusion process on high-resolution images (1024x1024 pixels) requires immense VRAM and computing power.
*   **Stable Diffusion** solved this by compressing the image into a tiny "Latent Space" using an Autoencoder (VAE) *before* applying the diffusion process. The noise is added and subtracted in this tiny latent space, making the model incredibly fast and capable of running on consumer GPUs. The final clean latent representation is then decoded back into a full-resolution image.

## 6.2 Audio Generation
Audio generation includes Text-to-Speech (TTS), Music Generation, and Sound Effect generation.

*   **Autoregressive Models (WaveNet):** Originally developed by DeepMind, these models generate audio one single sample at a time (e.g., 16,000 samples per second). Highly realistic but historically slow to generate.
*   **Transformers (MusicGen / Suno):** Modern systems treat audio like text. The audio is converted into discrete "tokens" (using an audio tokenizer like EnCodec). A Transformer model is then trained on these tokens, learning to predict the next audio token just like an LLM predicts the next word.
*   **Diffusion in Audio:** Diffusion models are also increasingly used to generate spectrograms (visual representations of sound frequencies), which are then converted back into raw audio waveforms using a vocoder.

## 6.3 Video Generation
Video generation is the most computationally demanding frontier. A video is essentially a sequence of images (frames) playing over time, with accompanying audio.

*   **The Temporal Challenge:** An image generator only has to ensure a single frame looks realistic. A video generator must ensure **temporal consistency**—objects cannot randomly change shape, color, or disappear between frame 1 and frame 2.
*   **Sora (OpenAI):** Represents a massive leap forward. Sora utilizes a **Diffusion Transformer (DiT)**. It breaks video down into "spacetime patches" (similar to how text models break sentences into tokens). It scales massively with compute, demonstrating an emergent understanding of 3D physics, object permanence, and long-range temporal consistency.
