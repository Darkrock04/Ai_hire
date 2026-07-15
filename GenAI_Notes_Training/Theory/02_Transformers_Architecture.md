# 2. The Transformer Architecture

Introduced in the seminal 2017 paper *"Attention is All You Need"* by researchers at Google, the Transformer architecture revolutionized Deep Learning. It completely rendered RNNs and LSTMs obsolete for Natural Language Processing and became the foundational architecture for all modern Large Language Models (LLMs) like GPT, Llama, and Claude.

## 2.1 The Problem with RNNs/LSTMs
Before Transformers, sequential data (like text) was processed using RNNs. 
*   **Sequential Bottleneck:** RNNs process words one by one, strictly left-to-right. This means word 100 cannot be processed until word 99 is finished. This sequential nature meant RNNs could not be parallelized across GPUs, making training on massive datasets impossibly slow.
*   **Long-Range Dependencies:** Even with LSTMs, the network struggles to remember a word at the beginning of a paragraph by the time it reaches the end.

## 2.2 The Solution: "Attention is All You Need"
Transformers discard recurrence entirely. They process the *entire sequence of words all at once* in parallel. To understand the context and relationships between words, they rely entirely on the **Attention Mechanism**.

### 2.2.1 Self-Attention
Self-attention allows the model to look at other words in the input sequence to gain a better understanding of the *current* word it is processing.

*   *Example Sentence:* "The animal didn't cross the street because **it** was too tired."
*   What does "it" refer to? The animal or the street? 
*   When a Transformer processes the word "it", the self-attention mechanism assigns a high mathematical weight to the word "animal" and a low weight to "street", allowing the model to perfectly disambiguate the pronoun.

### 2.2.2 The Mathematics of Self-Attention (Q, K, V)
For every word in a sequence, the model creates three vectors by multiplying the word's embedding by three learned weight matrices:
1.  **Query (Q):** What I am looking for (as the current word).
2.  **Key (K):** What I contain (as a target word).
3.  **Value (V):** What I will actually output if my Key matches your Query.

The attention score is calculated by taking the dot product of the Query and Key (measuring similarity), scaling it, applying a Softmax function to turn it into percentages, and multiplying that by the Value vector.
*   $Attention(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$

### 2.2.3 Multi-Head Attention
Instead of performing self-attention once, the Transformer performs it multiple times in parallel (e.g., 8 or 12 "heads").
*   *Why?* Different heads can learn to pay attention to different linguistic properties. One head might focus on pronoun resolution (it -> animal), another might focus on grammar, and another on historical context. The outputs of all heads are concatenated together.

## 2.3 Positional Encoding
Because Transformers process all words simultaneously in parallel, they inherently have *no idea* about the order of the words. To the attention mechanism, "The dog bit the man" and "The man bit the dog" look mathematically identical.

*   **Solution:** Before the word embeddings enter the Transformer, we inject a **Positional Encoding** vector. This is a mathematical signature (usually using Sine and Cosine waves of different frequencies) added to the word vector that gives the model a sense of absolute and relative position.

## 2.4 The Original Encoder-Decoder Architecture
The original 2017 Transformer was designed for Machine Translation (English to French) and had two distinct halves:

### 1. The Encoder
*   Reads the entire input sequence simultaneously.
*   Uses Self-Attention to map the input into a highly contextualized mathematical representation.
*   *Modern descendent:* **BERT** (Bidirectional Encoder Representations from Transformers) by Google. Excellent for text classification and sentiment analysis.

### 2. The Decoder
*   Generates the output sequence one word (token) at a time (Autoregressive).
*   Uses **Masked Self-Attention** (so it cannot "cheat" and look at future words it hasn't generated yet).
*   Uses **Cross-Attention** to look back at the output of the Encoder to figure out what to translate next.
*   *Modern descendent:* **GPT** (Generative Pre-trained Transformer) by OpenAI. Excellent for text generation. Modern LLMs are almost exclusively Decoder-only architectures.
