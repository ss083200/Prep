# 02 · Sequence Models

> **Goal**: Understand how models process sequences (text, time series) — RNNs, LSTMs, encoder-decoder (seq2seq), and the attention mechanism that was bolted onto them — so the transformer (next note) feels like the natural conclusion.
> **Prerequisites**: [Deep Learning Architectures](../01_ML_Fundamentals/05_Deep_Learning_Architectures.md), [Text Representation Evolution](01_Text_Representation_Evolution.md).
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Here's the simple version.*

Language comes in a specific **order**, and order changes meaning: "dog bites man" is very different from "man bites dog," even though it's the same three words. So a model that reads text needs to handle *sequences* — things that come one after another, where what came earlier affects what comes later.

This note covers the early designs built for sequences, leading up to the **one idea that changed everything: attention.**

In plain words:

- **RNN** — reads text one word at a time, trying to keep a "memory" of what it has read so far. 🧒 *Like reading a sentence aloud while holding the earlier words in your head.* Weakness: it forgets things from far back.
- **LSTM** — an RNN with a better memory system, so it forgets less. Still reads one word at a time (slow).
- **Attention** — the game-changer. Instead of cramming everything into one fading memory, attention lets the model **look back at any earlier word directly** and decide which ones matter *right now*. 🧒 *Like reading with a highlighter: when you hit the word "it," you instantly glance back and highlight which noun "it" refers to.*

> 💡 **Why this is the most important note in the module:** "Attention" is the core idea behind every modern AI (the "T" in GPT stands for *Transformer*, which is built entirely on attention). Get the *intuition* here — a spotlight that focuses on the relevant words — and the heavy-duty [Transformers note](03_Transformers_Deep_Dive.md) next will make sense.

---

## 1. Why This Matters

Language is a **sequence** — order carries meaning ("dog bites man" ≠ "man bites dog"). The MLPs and CNNs you've seen don't naturally model "what came before affects what comes next." This note covers the architectures built specifically for sequences, and — critically — the **attention mechanism**, which is the single most important idea in modern AI.

> 🔑 **Attention is the answer to one question: "When processing this word, which *other* words should I pay attention to?" That question, and its mathematical answer, is the foundation of every LLM.**

This note is the immediate setup for the transformer. By the end, you'll understand the problem attention solves and roughly how it works — then the next note formalizes it.

---

## 2. The Core Concept

### 2.1 The Sequence Problem

To predict the next word in "The clouds are in the ___", a model needs to **remember** earlier context ("clouds" → likely "sky"). A representation of a sequence must somehow carry information across positions.

```mermaid
graph LR
    w1["The"] --> w2["clouds"] --> w3["are"] --> w4["in"] --> w5["the"] --> pred["??? (sky)"]
```

Three generations of solutions: **RNN → LSTM → Attention/Transformer.** (We met these architecturally in Module 01; here we focus on the *language* angle and attention.)

### 2.2 RNNs: Memory via a Passed-Along State

An RNN reads one word at a time, updating a **hidden state** that acts as a running summary:

```mermaid
graph LR
    h0["state₀"] --> h1["state₁"]
    w1["The"] --> h1
    h1 --> h2["state₂"]
    w2["clouds"] --> h2
    h2 --> h3["state₃ → predict"]
    w3["are"] --> h3
```

The state theoretically carries the whole history forward. In practice, for long sequences it **forgets** early information (vanishing gradients) and **can't be parallelized** (each step waits for the previous).

### 2.3 LSTMs: Gated Memory

LSTMs add gates (forget / input / output) that learn what to keep and discard, giving much longer effective memory. They powered the best translation and text systems from ~2014–2017. But they're **still sequential** and still struggle with very long-range dependencies.

---

## 3. How It Works (Attention: The Game Changer)

### 3.1 The seq2seq Bottleneck

For translation, the encoder-decoder ("seq2seq") design encodes the *entire* source sentence into **one fixed vector**, then the decoder generates the translation from it:

```mermaid
graph LR
    subgraph Encoder
    e1["Je"] --> e2["suis"] --> e3["étudiant"]
    end
    e3 --> ctx["ONE context vector<br/>(the bottleneck)"]
    ctx --> d1["I"] --> d2["am"] --> d3["a student"]
```

⚠️ Cramming a 40-word sentence into one vector loses information. Long sentences translate poorly. The single context vector is a brutal bottleneck.

### 3.2 The Attention Fix (2014–2015)

Instead of forcing everything through one vector, let the decoder **look back at *all* the encoder's states** and decide, for each output word, **which input words to focus on**.

```mermaid
graph TD
    subgraph "Encoder states (all kept)"
    s1["Je"]
    s2["suis"]
    s3["étudiant"]
    end
    D["Decoder generating<br/>'student'"]
    D -.->|"attention weight 0.1"| s1
    D -.->|"attention weight 0.1"| s2
    D -.->|"attention weight 0.8 ⭐"| s3
```

When generating "student," attention puts most weight on "étudiant." When generating "I," it focuses on "Je." 🔑 **Attention = a learned, dynamic, weighted lookup over all positions. The model decides what's relevant for each step, instead of relying on a lossy fixed summary.**

### 3.3 Query, Key, Value — The Mental Model

Attention is often explained with a **database/retrieval analogy** (which will matter again in [vector search](../06_Vector_Databases/01_Vector_DB_Fundamentals.md)):

- **Query (Q)**: what I'm looking for right now ("I'm generating a noun, what's relevant?").
- **Key (K)**: a label on each item ("I am the word 'étudiant'").
- **Value (V)**: the actual content to retrieve if matched.

For each query, you compare it against all keys (via [dot products](../00_Math_Foundations/01_Linear_Algebra_For_AI.md)) to get **attention weights** (how relevant each item is), then take a **weighted sum of the values**.

```
attention_output = Σ (similarity(Query, Keyᵢ) × Valueᵢ)
```

🔑 **"Find what's relevant by comparing a query to keys, then blend the matching values." This single pattern is the engine of every transformer.** It's literally [softmax](../00_Math_Foundations/02_Probability_And_Statistics.md) over dot products, times values.

### 3.4 Self-Attention: Words Attending to Each Other

The transformer's twist: apply attention *within a single sequence* — every word attends to every other word in the same sentence. This is **self-attention**.

```
"The animal didn't cross the street because it was too tired."
                                          ↑
                  "it" attends strongly to "animal" (not "street")
```

Self-attention lets the model resolve references, capture long-range dependencies, and build context-aware representations — directly solving the "bank" problem from the [previous note](01_Text_Representation_Evolution.md). And because it's a set of matrix multiplications, it runs **fully in parallel** across the sequence. That's the transformer.

---

## 4. The Math Behind It (Attention, Simplified)

The core attention formula (which you'll see in full next note):

$$\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$

Reading it piece by piece:
- `QKᵀ` — dot products of every query with every key → a grid of raw similarity scores.
- `/√dₖ` — scale down so the numbers don't get huge (keeps softmax stable).
- `softmax(...)` — turn scores into attention weights that sum to 1 (a probability distribution over positions).
- `× V` — weighted sum of the values, weighted by relevance.

📐 You already know every ingredient: dot product (similarity), softmax (normalize to weights), weighted sum (expectation). **Attention is just these three combined.** No new math — only a new arrangement.

---

## 5. Code Example

A minimal self-attention implementation in NumPy — the literal heart of a transformer in ~15 lines:

```python
import numpy as np

def softmax(x):
    e = np.exp(x - x.max(axis=-1, keepdims=True))
    return e / e.sum(axis=-1, keepdims=True)

def self_attention(X, Wq, Wk, Wv):
    """X: (seq_len, d_model). Returns context-aware vectors for each token."""
    Q = X @ Wq            # queries: what each token is looking for
    K = X @ Wk            # keys: what each token offers
    V = X @ Wv            # values: each token's content
    d_k = K.shape[-1]
    scores = Q @ K.T / np.sqrt(d_k)     # every token vs every token
    weights = softmax(scores)           # attention weights (rows sum to 1)
    return weights @ V, weights         # blended values + the attention map

# 3 tokens, each a 4-dim embedding
np.random.seed(0)
X = np.random.randn(3, 4)
Wq = np.random.randn(4, 4); Wk = np.random.randn(4, 4); Wv = np.random.randn(4, 4)

output, attn = self_attention(X, Wq, Wk, Wv)
print("Attention weights (who attends to whom):\n", attn.round(2))
print("Each row sums to 1:", attn.sum(axis=1).round(3))
```

Output (illustrative):
```
Attention weights (who attends to whom):
 [[0.21 0.55 0.24]
  [0.18 0.33 0.49]
  [0.41 0.28 0.31]]
Each row sums to 1: [1. 1. 1.]
```

> 💡 Each row shows how much one token "attends" to the others. Token 0 puts 55% of its attention on token 1. **Stack this operation, add multiple "heads," and feed-forward layers, and you have a transformer block.** The next note assembles the full architecture.

---

## 6. Common Pitfalls

- ⚠️ **Thinking attention is mysterious.** It's softmax over dot products times values — three things you already know. Don't let the jargon intimidate you.
- ⚠️ **Confusing self-attention with cross-attention.** Self-attention: a sequence attends to itself. Cross-attention: one sequence (decoder) attends to another (encoder), as in translation.
- ⚠️ **Assuming attention "understands" like a human.** It computes statistical relevance weights. Powerful, but mechanical.
- ⚠️ **Overlooking the cost.** Self-attention compares every token to every other → cost grows with the *square* of sequence length (O(n²)). This is why long context windows are expensive and why efficiency research (FlashAttention, sparse attention) matters.

---

## 7. When to Use / When NOT to Use

| Concept | Relevance to your work |
|---------|------------------------|
| RNN/LSTM details | Mostly historical; rarely built today |
| **Attention intuition** | **Essential** — underpins every LLM, context limits, and cost |
| Q/K/V mental model | Reappears in vector search and retrieval reasoning |
| O(n²) cost awareness | Directly explains context-window pricing and latency |

You won't implement attention at work, but understanding it explains *why* long prompts cost more, *why* context windows have limits, and *how* the model "knows" what each word refers to.

---

## 8. Exercises

🧪 **Exercise 1 (conceptual).** In the sentence "The trophy didn't fit in the suitcase because it was too big," what should "it" attend to? What about in "...because it was too small"? What does this reveal about attention?

🧪 **Exercise 2 (conceptual).** Explain the seq2seq bottleneck in one sentence and how attention removes it.

🧪 **Exercise 3 (analogy).** Map Query, Key, and Value onto a real library/database lookup. What plays each role?

🧪 **Exercise 4 (coding).** In the self-attention code, add a 4th token and print the attention map. Verify each row still sums to 1. Which token does token 3 attend to most?

🧪 **Exercise 5 (reasoning).** Self-attention is O(n²) in sequence length. If you double the context window, roughly how much more attention computation is needed? Why does this matter for pricing long prompts?

---

## 9. Resources

- 🔗 **Jay Alammar — "Visualizing A Neural Machine Translation Model (Mechanics of Seq2seq Models with Attention)"** — the perfect attention primer. *Free.*
- 🔗 **3Blue1Brown — "Attention in transformers, visually explained"** — gorgeous, intuitive. *Free.*
- 🔗 **Chris Olah — "Attention and Augmented Recurrent Neural Networks"** (distill.pub) — interactive. *Free.*
- 🔗 **Stanford CS224n — "Attention" lecture** — rigorous. *Free.*

---

➡️ **Next:** [03 · Transformers Deep Dive](03_Transformers_Deep_Dive.md) — assemble attention into the full transformer architecture that powers GPT, Claude, and everything else.
