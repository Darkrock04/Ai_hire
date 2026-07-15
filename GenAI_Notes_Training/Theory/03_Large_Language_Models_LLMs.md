# 3. Large Language Models (LLMs)

Large Language Models (LLMs) are the flagship application of Generative AI. They are massive neural networks (almost exclusively Decoder-only Transformers) containing billions of parameters, trained on internet-scale text data.

## 3.1 The LLM Lifecycle: How a Model is Made

Training an LLM like GPT-4 or Llama-3 is a multi-stage, highly complex engineering feat. It involves three primary phases: Pre-training, Supervised Fine-Tuning, and Preference Alignment.

### Phase 1: Pre-training (The Base Model)
This is the most computationally expensive phase, requiring thousands of GPUs running for months.
*   **The Task:** Self-supervised learning. The model is given a massive corpus of text (Wikipedia, Reddit, books, code repositories) and plays a simple game: **Next-Token Prediction**. Given "The cat sat on the...", predict "mat".
*   **The Goal:** By learning to predict the next word across trillions of examples, the model is forced to learn grammar, facts, reasoning, logic, and coding. 
*   **The Output:** A "Base Model" (e.g., Llama-3-8B-Base). Base models are *not* assistants. They only want to complete text. If you prompt a Base model with "What is the capital of France?", it might output "...and what is the capital of Germany?" instead of answering the question.

### Phase 2: Supervised Fine-Tuning (SFT)
To turn a Base model into an Assistant, we must fine-tune it.
*   **The Task:** Human experts write thousands of high-quality conversational examples in a `[User Prompt] -> [Ideal Assistant Response]` format.
*   **The Goal:** The model updates its weights to learn the *format* and *style* of being a helpful, conversational chatbot, rather than just an autocomplete engine.
*   **The Output:** An "Instruction-Tuned" model.

### Phase 3: Alignment (RLHF & DPO)
Even after SFT, the model might occasionally output toxic, biased, or unhelpful answers. We must align the model with human values.
*   **RLHF (Reinforcement Learning from Human Feedback):** 
    1. The model generates multiple answers to a prompt.
    2. Human labelers rank the answers from best to worst.
    3. A separate "Reward Model" learns what humans prefer.
    4. Reinforcement Learning (PPO algorithm) uses the Reward Model to adjust the LLM's weights, encouraging it to generate responses that humans rate highly.
*   **DPO (Direct Preference Optimization):** A newer, more mathematically elegant alternative to RLHF that bypasses the need for a separate Reward Model, optimizing the LLM directly on human preference data.

## 3.2 Parameter-Efficient Fine-Tuning (PEFT)
Fine-tuning a 70-billion parameter model requires massive GPU clusters. What if an individual developer wants to fine-tune a model on their specific medical data?
*   **PEFT** techniques allow you to fine-tune massive models on consumer hardware by "freezing" the original model weights and only training a tiny number of *new* parameters.

### 3.2.1 LoRA (Low-Rank Adaptation)
The most popular PEFT technique.
*   **How it works:** LoRA freezes the massive pre-trained weight matrices. Instead of updating them, it injects small, trainable "rank decomposition matrices" alongside them. 
*   **Result:** You can fine-tune a model using 1/10,000th of the parameters, meaning you can do it on a single GPU in hours, achieving performance nearly identical to full fine-tuning.

### 3.2.2 QLoRA (Quantized LoRA)
Takes LoRA a step further by **Quantizing** (compressing) the frozen base model from 16-bit precision down to 4-bit precision, drastically reducing RAM requirements. This allows massive models to be fine-tuned on standard desktop gaming GPUs.

## 3.3 Hallucinations and Limitations
Despite their fluency, LLMs have critical flaws.

*   **Hallucination:** LLMs are fundamentally probability engines playing next-token prediction. They do not have a database of "facts" or a concept of "truth." If they lack information, they will confidently generate highly plausible, grammatically correct, but completely fabricated information.
*   **Context Window Limits:** Models can only "read" a certain amount of text at a time (e.g., 8,000 to 1 million tokens). If a conversation exceeds this window, the model forgets the beginning.
*   **Stale Knowledge:** An LLM's knowledge is frozen at the moment its training finishes. A model trained in 2023 knows nothing about events in 2024. (This limitation is solved by RAG, covered in later sections).
