# 05 · Deep Learning Architectures

> **Goal**: Understand the major neural network architectures that came *before* transformers — CNNs, RNNs, LSTMs — and exactly why their limitations created the need for the transformer, setting up the entire NLP module.
> **Prerequisites**: [04 · Neural Networks from Scratch](04_Neural_Networks_From_Scratch.md).
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Here's the big picture before the details.*

Not all neural networks are wired the same way. Over the years, people designed different **shapes** ("architectures") of networks, each good at a different kind of data. This note tours the famous ones that came *before* the transformer — so you understand why the transformer was such a leap.

The main characters, in plain words:

- **CNN (Convolutional Neural Network)** — great for **images**. It scans a picture in little patches, looking for edges, shapes, then objects. 🧒 *Like your eye sweeping across a photo, noticing details and combining them into "that's a cat."*
- **RNN (Recurrent Neural Network)** — designed for **sequences** like sentences. It reads one word at a time, trying to remember what came before. 🧒 *Like reading a sentence word by word while holding the earlier words in your head.*
- **LSTM** — a smarter RNN with a better "memory" so it doesn't forget things from earlier in a long sentence.

Here's the punchline: RNNs and LSTMs had **two painful problems**. (1) They read one word at a time (slow — can't use modern parallel hardware well), and (2) they *forgot* information from far back in long texts. 🧒 *Imagine reading a 300-page novel but only being able to remember the last paragraph — you'd lose the plot.*

The **transformer** (the next module) was invented to fix exactly these two problems. So this note sets the stage: once you feel *why* the old designs struggled, the transformer's clever ideas will feel obvious instead of intimidating.

---

## 1. Why This Matters

Transformers didn't appear out of nowhere. They were invented to fix specific, painful limitations of the architectures that came before. If you understand *what RNNs and LSTMs couldn't do*, the transformer's design choices (especially attention and parallelism) will feel inevitable rather than arbitrary.

> 🔑 **Different data shapes need different architectures. CNNs exploit spatial structure (images). RNNs/LSTMs process sequences one step at a time (text, time series). The transformer's breakthrough was processing sequences *all at once*, in parallel — which is why it scaled to today's giant LLMs.**

This note is the bridge from "generic neural networks" to "language models." After it, the [Transformers Deep Dive](../02_NLP_And_Language_Models/03_Transformers_Deep_Dive.md) will land cleanly.

---

## 2. The Core Concept

A plain MLP (from the last note) treats every input independently and has no notion of *structure*. But real data has structure:
- **Images** have *spatial* structure — nearby pixels are related.
- **Text & time series** have *sequential* structure — order matters, and context spans across positions.

Specialized architectures bake in **inductive biases** — built-in assumptions that match the data's structure, so the model doesn't have to learn them from scratch.

```mermaid
graph TD
    NN["Neural Networks"]
    NN --> MLP["MLP / Feed-forward<br/>no structure assumed<br/>(tabular data)"]
    NN --> CNN["CNN<br/>spatial structure<br/>(images, video)"]
    NN --> RNN["RNN / LSTM / GRU<br/>sequential structure<br/>(text, audio, time series)"]
    NN --> TF["Transformer<br/>sequences in parallel + attention<br/>(modern NLP, and now everything)"]
```

---

## 3. How It Works (Each Architecture)

### 3.1 CNNs — Convolutional Neural Networks (Images)

A CNN slides small **filters** (kernels) across an image, detecting local patterns regardless of *where* they appear. Early layers detect edges; deeper layers combine them into textures, shapes, and objects (exactly the hierarchy from the last note).

```mermaid
graph LR
    I["Image<br/>(grid of pixels)"] --> C1["Conv: detect edges"]
    C1 --> C2["Conv: detect shapes"]
    C2 --> C3["Conv: detect objects"]
    C3 --> F["Classify:<br/>cat / dog / car"]
```

Two key ideas:
- **Parameter sharing**: the same filter is reused across the whole image (a "cat-ear detector" works in any corner). Hugely efficient.
- **Translation invariance**: a cat is a cat whether it's top-left or bottom-right.

**Where you'll meet CNNs in GenAI**: image generation backbones, **CLIP** (vision-text embeddings — see [Multimodal Embeddings](../03_Embeddings_And_Representations/04_Multimodal_Embeddings.md)), and as the "vision encoder" in multimodal LLMs like GPT-4V.

### 3.2 RNNs — Recurrent Neural Networks (Sequences)

To handle sequences, RNNs process tokens **one at a time**, maintaining a **hidden state** (a memory) that carries information forward:

```mermaid
graph LR
    x1["the"] --> h1["state₁"]
    h1 --> h2["state₂"]
    x2["cat"] --> h2
    h2 --> h3["state₃"]
    x3["sat"] --> h3
    h3 --> out["predict next word"]
```

The hidden state is updated at each step: `stateₜ = f(stateₜ₋₁, inputₜ)`. In principle, the state can carry context from the beginning of the sentence to the end.

⚠️ **Two fatal problems:**
1. **Sequential bottleneck**: each step depends on the previous one, so you **can't parallelize** across the sequence. Training on long texts is painfully slow — a disaster for scaling.
2. **Vanishing gradients / short memory**: information from early tokens fades as it's passed along. RNNs "forget" the start of a long sentence by the time they reach the end.

### 3.3 LSTMs & GRUs — RNNs with Better Memory

**LSTMs (Long Short-Term Memory)** add a "cell state" and **gates** (learned valves) that decide what to remember, forget, and output:

```mermaid
graph LR
    subgraph "LSTM cell"
    F["Forget gate<br/>what to drop"]
    I["Input gate<br/>what to add"]
    O["Output gate<br/>what to expose"]
    end
    F --> Cell["Long-term cell state"]
    I --> Cell
    Cell --> O
```

LSTMs (and the simpler **GRUs**) dramatically improved long-range memory and powered the first good machine translation, speech recognition, and text generation (2014–2017).

⚠️ But LSTMs **still process sequentially** — the parallelization problem remained. And even their memory degrades over *very* long contexts. They were a patch, not a cure.

### 3.4 The seq2seq + Attention Stepping Stone

For translation, researchers used an **encoder-decoder** (seq2seq): one RNN/LSTM encodes the source sentence into a single fixed vector, another decodes it into the target language.

⚠️ The flaw: cramming an entire sentence into *one* fixed vector is a brutal bottleneck — long sentences lose information.

**The fix that changed everything: attention (2014–2015).** Instead of one fixed summary, let the decoder "look back" at *all* encoder states and **focus on the relevant ones** for each output word. (Translating "bank" → look at "river" vs "money" elsewhere in the sentence.)

🔑 **Attention was originally a *helper* bolted onto RNNs. In 2017, the "Attention Is All You Need" paper asked: what if we throw away the RNN entirely and keep *only* attention? That's the transformer.**

---

## 4. The Math Behind It (Light) — Why Parallelism Wins

The core reason transformers dethroned RNNs is computational, not just about quality:

| | RNN / LSTM | Transformer |
|--|-----------|-------------|
| **Process sequence** | One token at a time (sequential) | All tokens at once (parallel) |
| **Training on GPUs** | Underutilizes GPUs (must wait for each step) | Saturates GPUs (massive parallelism) |
| **Long-range dependencies** | Degrade over distance | Direct connection between any two tokens |
| **Scales to billions of params?** | Painfully | Beautifully |

🔑 **GPUs are parallel machines. RNNs can't use that parallelism across a sequence; transformers can. That single fact is why we have trillion-token training runs and giant LLMs today.** The architecture that maps best onto the hardware wins.

---

## 5. Code Example

A conceptual illustration of the RNN's *sequential* nature vs the transformer's *parallel* nature (pseudo-code to feel the difference, not a full implementation):

```python
import numpy as np

# --- RNN: MUST process one step at a time (sequential dependency) ---
def rnn_forward(tokens, Wx, Wh):
    state = np.zeros(Wh.shape[0])
    states = []
    for token in tokens:                       # <-- a Python loop you can't avoid
        state = np.tanh(Wx @ token + Wh @ state)  # depends on PREVIOUS state
        states.append(state)
    return states
# To compute state[5], you NEED state[4], which needs state[3]... no parallelism.

# --- Transformer (conceptually): all positions computed together ---
def attention(Q, K, V):
    scores = Q @ K.T / np.sqrt(K.shape[-1])    # every token vs every token AT ONCE
    weights = softmax(scores)                  # one big matrix op -> GPU-friendly
    return weights @ V

def softmax(x):
    e = np.exp(x - x.max(axis=-1, keepdims=True))
    return e / e.sum(axis=-1, keepdims=True)

# The transformer computes ALL token interactions in parallel matrix multiplies.
# No step-by-step loop over the sequence during training.
```

> 💡 Feel the difference: the RNN has an unavoidable `for` loop over the sequence (each step waits for the last). The transformer's attention is one big matrix multiplication over *all* positions simultaneously — perfectly suited to GPUs. **This is the whole reason transformers scaled and RNNs didn't.**

---

## 6. Common Pitfalls

- ⚠️ **Thinking RNNs/LSTMs are obsolete and useless.** They're still used in low-resource, streaming, or edge settings, and the *ideas* (gates, hidden state, attention) live on. But for large-scale NLP, transformers won decisively.
- ⚠️ **Believing attention was invented by the transformer.** Attention predates it (2014–15) as an RNN add-on. The transformer's novelty was making attention the *only* mechanism and dropping recurrence.
- ⚠️ **Assuming CNNs are only for images.** CNNs also work on audio, text (1D convolutions), and are key components in multimodal models.
- ⚠️ **Confusing "parallel" with "instant."** Transformers parallelize across the sequence during *training*. During autoregressive *generation*, they still produce one token at a time (the KV cache makes this efficient — see [Decoding & Generation](../02_NLP_And_Language_Models/06_Decoding_And_Generation.md)).

---

## 7. When to Use / When NOT to Use

| Architecture | Reach for it when... |
|--------------|---------------------|
| **MLP** | Tabular/structured data with no spatial/sequential structure |
| **CNN** | Images, video, spectrograms; as a vision encoder in multimodal models |
| **RNN/LSTM** | Small-scale or streaming sequences, edge devices, classic time-series |
| **Transformer** | Anything language; increasingly vision, audio, and multimodal too |

As a GenAI backend engineer, you'll work almost exclusively with **transformers** (via APIs). But knowing the lineage explains *why* transformers are shaped the way they are.

---

## 8. Exercises

🧪 **Exercise 1 (conceptual).** Name the two key limitations of RNNs that the transformer was designed to overcome.

🧪 **Exercise 2 (matching).** Match the architecture to the data: (a) classifying chest X-rays, (b) predicting tomorrow's temperature from the last 30 days, (c) translating English to French at scale, (d) credit-risk scoring from a spreadsheet.

🧪 **Exercise 3 (reasoning).** Explain why LSTMs improved on vanilla RNNs but *still* couldn't scale to GPT-sized models. What problem did they NOT solve?

🧪 **Exercise 4 (conceptual).** In your own words, what does "attention" let a model do that a single fixed summary vector (in seq2seq) could not?

🧪 **Exercise 5 (scenario).** A teammate proposes using an LSTM for a new large-scale document-understanding feature. What's your counter-recommendation and the core technical justification?

---

## 9. Resources

- 🔗 **Chris Olah — "Understanding LSTM Networks"** ([colah.github.io](https://colah.github.io/posts/2015-08-Understanding-LSTMs/)) — the legendary, must-read visual explanation of LSTMs. *Free.*
- 🔗 **Jay Alammar — "Visualizing A Neural Machine Translation Model (seq2seq + attention)"** — perfect bridge to transformers. *Free.*
- 🔗 **3Blue1Brown — "But what is a convolution?"** — visual intuition for CNNs. *Free.*
- 🔗 **Stanford CS231n (CNNs) & CS224n (NLP)** lecture notes — free, deep, canonical.

---

🎉 **You've finished Module 01 — ML Fundamentals!** You now understand learning paradigms, the train/eval pipeline, neural networks, and the architectural lineage that leads to transformers.

➡️ **Next module:** [02 · NLP & Language Models → Text Representation Evolution](../02_NLP_And_Language_Models/01_Text_Representation_Evolution.md) — how we turned words into numbers, from bag-of-words to the contextual embeddings that power modern AI.
