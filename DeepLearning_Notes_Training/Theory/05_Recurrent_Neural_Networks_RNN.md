# 5. Recurrent Neural Networks (RNNs)

Standard neural networks (like MLPs and CNNs) have a critical flaw: they have no memory. They process inputs completely independently. If you are predicting the next word in a sentence, the model must remember the words that came before it. 

Recurrent Neural Networks (RNNs) are designed specifically for **Sequential Data** (Text, Time-Series, Audio).

## 5.1 The RNN Architecture
An RNN possesses an internal "loop." When it processes step $t$ in a sequence, it takes two inputs:
1.  The actual input data at step $t$ (e.g., the current word).
2.  The **Hidden State** from step $t-1$ (the network's memory of everything it has processed in the sequence so far).

The RNN updates its hidden state based on these two inputs, makes a prediction for step $t$, and passes the newly updated hidden state forward to step $t+1$.

### 5.1.1 Backpropagation Through Time (BPTT)
To train an RNN, the network is "unrolled" through time. A 10-word sentence unrolls into a 10-layer network. Backpropagation is then applied backward across all time steps.

### 5.1.2 The Vanishing Gradient Problem in RNNs
Standard ("Vanilla") RNNs suffer catastrophically from the vanishing gradient problem. If a sequence is long (e.g., a 100-word paragraph), the gradients vanish as they are propagated back to the first word. 
*   **Result:** A Vanilla RNN has severe short-term memory. By the time it reaches the end of a paragraph, it has completely forgotten what the first sentence was about.

## 5.2 LSTMs (Long Short-Term Memory)
LSTMs were invented specifically to solve the vanishing gradient short-term memory problem of standard RNNs. They are arguably the most successful RNN architecture in history.

Instead of a simple hidden state, an LSTM cell contains a complex internal structure utilizing a "Cell State" (a conveyor belt running straight down the entire sequence) and three "Gates".

### 5.2.1 The Gates of an LSTM
Gates are neural network layers (using Sigmoid activations between 0 and 1) that decide what information is allowed to pass through.

1.  **Forget Gate:** Looks at the new input and the previous hidden state, and decides what information from the long-term Cell State should be thrown away or forgotten.
2.  **Input Gate:** Decides what new information from the current step should be added to the long-term Cell State.
3.  **Output Gate:** Decides what parts of the updated Cell State should be output as the new Hidden State (to be passed to the next step).

*   *Analogy:* If the text shifts from talking about "Alice" to "Bob", the Forget gate deletes Alice's gender from memory, and the Input gate adds Bob's gender, so the Output gate can correctly predict the pronoun "he" later on.

## 5.3 GRUs (Gated Recurrent Units)
GRUs are a newer, slightly simplified version of LSTMs.
*   They combine the Forget and Input gates into a single "Update Gate."
*   They merge the Cell State and Hidden State.
*   **Result:** GRUs have fewer parameters, meaning they train faster and require less data, while often achieving performance indistinguishable from LSTMs on many tasks.

## 5.4 Sequence-to-Sequence (Seq2Seq)
How do you build a language translator (English to French) if the input sequence is 5 words, but the output sequence needs to be 7 words? Standard RNNs require a 1:1 input/output ratio.

**Seq2Seq Architecture:**
1.  **Encoder:** An RNN (or LSTM) that reads the entire input sequence word by word. It does not output anything. Its only job is to compress the entire meaning of the input sentence into a single, dense vector (the final Hidden State), often called the **Context Vector**.
2.  **Decoder:** A second RNN that takes the Context Vector as its initial state and generates the output sequence one word at a time, until it outputs an `<END>` token.

*   *The Bottleneck Problem:* Squashing a massive 100-word paragraph into a single, fixed-size Context Vector causes massive information loss. This bottleneck directly led to the invention of the **Attention Mechanism** (which we will cover in the Generative AI branch).
