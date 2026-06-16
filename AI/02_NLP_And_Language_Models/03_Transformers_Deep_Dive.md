# 03 · Transformers Deep Dive

> **Goal**: Truly understand the transformer — not just "attention is all you need" as a slogan, but *every* component, the exact math of self-attention, why each design choice exists, and the modern variants (RoPE, GQA, FlashAttention, KV cache) that power today's frontier LLMs. By the end you should be able to draw the architecture from memory and explain it to an interviewer.
> **Prerequisites**: [02 · Sequence Models](02_Sequence_Models.md) (attention intuition), [Neural Networks](../01_ML_Fundamentals/04_Neural_Networks_From_Scratch.md) (MLP, backprop), [Linear Algebra](../00_Math_Foundations/01_Linear_Algebra_For_AI.md) (matrix multiplication, dot products), [Probability](../00_Math_Foundations/02_Probability_And_Statistics.md) (softmax).
> **Time**: ~2.5 hours (this is a big, important note — take it in two sittings)

---

## 0. In Plain English (Start Here) 🌱

*Heads up: this is the longest, most detailed note in the course — because the transformer is the most important idea in modern AI. If you're a beginner, don't try to absorb it all at once. Read this plain-English summary, then take the rest slowly over two sittings. It's totally fine if parts feel hard the first time.*

A **transformer** is the type of neural network behind ChatGPT, Claude, Gemini, and basically every modern AI. The name to remember its core trick is **attention**.

Here's the entire idea in everyday terms:

> 🧒 **Analogy — a roundtable discussion.** Picture every word in your sentence as a person sitting around a table. The transformer works in two repeating steps:
> 1. **Everyone talks (attention):** each word looks at all the other words and pulls in the information that's relevant to it. (The word "it" looks around and realizes it refers to "the dog.")
> 2. **Everyone thinks alone (a small neural network):** each word quietly processes what it just heard.
>
> Repeat these two steps a few dozen times, and the words collectively "understand" the sentence well enough to predict what comes next.

That's genuinely it. Everything else in this note — "queries and keys," "positional encoding," "multi-head," "layer norm" — are just the precise engineering details of those two simple steps: *let words share information, then let each word think.*

**What to actually take away as a beginner:**
- Transformers understand text by letting every word **pay attention** to every other word.
- They process all words **at once** (not one at a time like older models), which is why they're fast on modern hardware and why they scaled up into giant LLMs.
- "Bigger transformer + more text" kept making AI smarter — that's why models exploded in size.

Now, with that picture in mind, here's the deep dive. Take your time. 👇

---

## Table of Contents

1. [Why This Matters](#1-why-this-matters)
2. [The 30-Second Mental Model](#2-the-30-second-mental-model)
3. [Self-Attention — The Heart of Everything](#3-self-attention--the-heart-of-everything)
4. [Multi-Head Attention](#4-multi-head-attention)
5. [Positional Encoding (Sinusoidal, Learned, RoPE)](#5-positional-encoding)
6. [The Feed-Forward Network](#6-the-feed-forward-network-ffn)
7. [Residuals, LayerNorm & the Pre-Norm vs Post-Norm Debate](#7-residuals-layernorm--pre-norm-vs-post-norm)
8. [The Full Transformer Block — Assembled](#8-the-full-transformer-block-assembled)
9. [Encoder vs Decoder vs Encoder-Decoder](#9-encoder-vs-decoder-vs-encoder-decoder)
10. [Causal Masking & Autoregressive Generation](#10-causal-masking--autoregressive-generation)
11. [The KV Cache — Why Inference Is Fast](#11-the-kv-cache)
12. [Complexity, Scaling Laws & Modern Efficiency Tricks](#12-complexity-scaling-laws--efficiency)
13. [Full Code: A Working Transformer Block in NumPy](#13-full-code-a-working-transformer-block-in-numpy)
14. [Common Pitfalls](#14-common-pitfalls)
15. [Exercises](#15-exercises)
16. [Resources](#16-resources)

---

## 1. Why This Matters

The transformer is the single architecture behind GPT, Claude, Gemini, Llama, BERT, Stable Diffusion's text encoder, Whisper (speech), and even protein-folding and vision models. The 2017 paper *"Attention Is All You Need"* is arguably the most consequential ML paper of the century. Almost nothing in modern AI makes sense until you understand it.

> 🔑 **A transformer is a stack of identical blocks. Each block does exactly two things: (1) lets every token *gather information from every other token* via attention, then (2) *processes each token individually* via a small neural network. Stack this 30–120 times, train on the internet, and capabilities emerge from scale.**

Why go this deep? Because nearly every practical decision you'll make downstream is a *consequence* of this architecture:

| You'll later wonder... | The transformer answers it |
|------------------------|----------------------------|
| Why is long context so expensive? | $O(n^2)$ attention cost (§12) |
| Why does the model forget the middle of long docs? | Attention dilution + positional effects (§5, §10) |
| Why are there "system / user / assistant" roles? | They're just tokens in the same causal stream (§10) |
| What is a "128k context window"? | Max sequence length the attention can span (§12) |
| Why is the first token slow but the rest fast? | KV cache (§11) |
| What does "8B parameters" actually count? | Mostly the FFN + attention projection matrices (§6) |

You don't need to *build* one in production, but understanding it converts a hundred magic incantations into engineering decisions.

---

## 2. The 30-Second Mental Model

Imagine a meeting room full of people (tokens). The transformer alternates between two phases, repeated many times:

```mermaid
graph TD
    subgraph "One Transformer Block"
    A["🗣️ DISCUSSION PHASE (Attention)<br/>Every person looks at everyone else<br/>and updates their understanding<br/>based on who's relevant to them"]
    A --> B["🧠 THINKING PHASE (FFN)<br/>Each person goes off alone<br/>and processes what they just heard"]
    end
    B --> C["Repeat with a fresh room<br/>(next block) ..."]
```

- **Attention = communication.** Tokens mix information. "The animal didn't cross the street because *it* was tired" — attention is how *it* figures out it refers to *animal*, not *street*.
- **FFN = computation.** Each token, in isolation, transforms its now-context-rich representation.

Everything else (positional encoding, residuals, layernorm, masking) is *essential supporting machinery* that makes those two phases trainable and ordered. Let's now go deep on each.

---

## 3. Self-Attention — The Heart of Everything

This is the most important section. Read it slowly. We'll build the equation piece by piece.

### 3.1 The Problem Attention Solves

A token's meaning depends on context. "bank" near "river" ≠ "bank" near "money". We need a mechanism where each token's representation is **updated by blending in information from other relevant tokens**. The question is: *how does a token decide which others are relevant, and how much to take from each?*

Attention answers this with three learned roles for every token: **Query, Key, Value.**

### 3.2 Query, Key, Value — The Database Analogy

Think of attention as a *soft, differentiable database lookup*:

```mermaid
graph LR
    Q["QUERY<br/>'What am I looking for?'"] --> Match["Compare query<br/>to every key<br/>(dot product)"]
    K["KEYS<br/>'What do I offer?'<br/>(one per token)"] --> Match
    Match --> W["Attention weights<br/>(softmax → sum to 1)"]
    V["VALUES<br/>'What I actually contribute'<br/>(one per token)"] --> Out["Weighted sum<br/>of values = output"]
    W --> Out
```

- **Query (Q):** what *this* token wants to know. ("I'm a pronoun — who's my antecedent?")
- **Key (K):** what *each* token advertises about itself. ("I'm a noun, animate, singular.")
- **Value (V):** the actual content a token passes along once it's been selected.

Each of Q, K, V is produced by multiplying the token's embedding by a **learned weight matrix** ($W_Q, W_K, W_V$). These matrices are *what the model learns* — they define what "looking for" and "offering" mean.

> 🔑 **The same input token produces three different vectors via three different learned projections. Q and K decide *who attends to whom*; V decides *what gets passed along*.** Separating "matching" (Q·K) from "content" (V) is the key insight — a token can be a strong *match* for a query while contributing different *information* than its match signature.

### 3.3 The Attention Equation, Built Step by Step

Let $X \in \mathbb{R}^{n \times d}$ be our input: $n$ tokens, each a $d$-dimensional vector.

**Step 1 — Project into Q, K, V:**

$$Q = XW_Q,\quad K = XW_K,\quad V = XW_V \qquad (W_\cdot \in \mathbb{R}^{d \times d_k})$$

**Step 2 — Score every query against every key (dot product = similarity):**

$$S = QK^T \in \mathbb{R}^{n \times n}$$

$S_{ij}$ = how much token $i$'s query matches token $j$'s key. A big dot product means "highly relevant." This is just [cosine-similarity-style matching](../00_Math_Foundations/01_Linear_Algebra_For_AI.md) at scale — an $n \times n$ table of "who cares about whom."

**Step 3 — Scale by $\sqrt{d_k}$ (the crucial, easy-to-miss detail):**

$$S_{\text{scaled}} = \frac{QK^T}{\sqrt{d_k}}$$

⚠️ **Why divide by $\sqrt{d_k}$?** Dot products of two random $d_k$-dimensional vectors have variance proportional to $d_k$. For large $d_k$ (say 64 or 128), the raw scores get huge, pushing softmax into a region where one value ≈ 1 and the rest ≈ 0 — a near *one-hot*, *saturated* distribution. Saturated softmax has near-zero gradients → training stalls. Dividing by $\sqrt{d_k}$ keeps the variance ~1 and softmax in a healthy, trainable range. This single $\sqrt{d_k}$ is why it's called **scaled** dot-product attention.

**Step 4 — Softmax each row into a probability distribution:**

$$A = \text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}}\right) \in \mathbb{R}^{n \times n}, \qquad \sum_j A_{ij} = 1$$

Now each row $A_i$ is a set of weights summing to 1: "token $i$ pays $A_{ij}$ attention to token $j$." (See [softmax](../00_Math_Foundations/02_Probability_And_Statistics.md).)

**Step 5 — Weighted sum of values:**

$$\boxed{\text{Attention}(Q,K,V) = \text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}}\right)V}$$

Each token's output is a **blend of all tokens' values, weighted by relevance**. A pronoun's output becomes mostly its antecedent's value; "bank"'s output absorbs "river" or "money" depending on context.

### 3.4 A Concrete Walkthrough

Sentence: **"The cat sat"** (3 tokens). When computing the new representation for **"sat"**:

```mermaid
graph TD
    Sat["Query from 'sat':<br/>'who is my subject?'"] --> Cmp
    Cmp["Dot 'sat'-query with each key"] --> Scores["scores: The=0.1, cat=0.8, sat=0.3"]
    Scores --> Soft["softmax → The=0.18, cat=0.55, sat=0.27"]
    Soft --> Blend["output('sat') =<br/>0.18·V(The) + 0.55·V(cat) + 0.27·V(sat)"]
```

"sat" pulls *most* of its new information from "cat" (its subject) — exactly the linguistic relationship we'd want, **learned automatically** from data, never hand-coded.

### 3.5 Why This Beat RNNs

| | RNN / LSTM | Self-Attention |
|---|-----------|----------------|
| Path between two tokens | $O(n)$ steps (info degrades) | $O(1)$ — direct connection |
| Parallelism | Sequential (slow) | Fully parallel (GPU-friendly) |
| Long-range dependencies | Hard (vanishing gradients) | Easy (every token sees every token) |
| Training speed | Slow | Fast (the reason it won) |

🔑 **Attention gives every token a *direct, constant-length* path to every other token, and the whole thing is one big matrix multiply — perfectly suited to GPUs. This combination of modeling power + parallelism is why transformers replaced RNNs almost overnight.**

---

## 4. Multi-Head Attention

### 4.1 Why One Head Isn't Enough

A single attention operation produces *one* set of relationships. But language has many *simultaneous* relationship types: syntactic (subject–verb), coreference (pronoun–antecedent), positional (adjacent words), semantic (topic). Cramming all of these into one attention pattern is limiting.

**Multi-head attention** runs $h$ independent attention operations in parallel, each with its *own* $W_Q, W_K, W_V$, each free to specialize:

```mermaid
graph TD
    X["Input X (n × d)"] --> H1["Head 1<br/>W_Q¹,W_K¹,W_V¹<br/>(e.g. tracks syntax)"]
    X --> H2["Head 2<br/>(e.g. coreference)"]
    X --> H3["Head 3<br/>(e.g. adjacency)"]
    X --> Hh["Head h<br/>(...)"]
    H1 --> C["Concatenate<br/>all head outputs"]
    H2 --> C
    H3 --> C
    Hh --> C
    C --> WO["Linear projection W_O<br/>mix heads back to d dims"]
    WO --> Out["Output (n × d)"]
```

### 4.2 The Dimensions (this trips people up)

If the model dimension is $d$ and we use $h$ heads, each head works in a *smaller* subspace of size $d_k = d/h$:

- Example: $d = 512$, $h = 8$ → each head uses $d_k = 64$.
- Each head produces an $n \times 64$ output.
- Concatenate 8 heads → back to $n \times 512$.
- A final projection $W_O \in \mathbb{R}^{d \times d}$ mixes the heads together.

🔑 **Multi-head attention is NOT more expensive than single-head of the same width — you split the dimension across heads rather than adding to it.** You get multiple "relationship detectors" essentially for free. Total parameters: $W_Q, W_K, W_V$ each $d\times d$ plus $W_O$ ($d \times d$) → $4d^2$ per attention layer.

$$\text{MultiHead}(X) = \text{Concat}(\text{head}_1, \dots, \text{head}_h)\,W_O,\quad \text{head}_i = \text{Attention}(XW_Q^i, XW_K^i, XW_V^i)$$

### 4.3 What Heads Actually Learn

Interpretability research (e.g. "induction heads") has found real, nameable behaviors: heads that attend to the previous token, heads that track quotation marks, heads that copy patterns ("...A B...A → B"). Not every head is interpretable, and they're partly redundant (you can often prune some), but the *capacity* for many relationship types is what matters.

> 💡 **Modern efficiency variant — GQA/MQA:** Frontier models often use **Grouped-Query Attention (GQA)** or **Multi-Query Attention (MQA)**, where many query heads *share* a smaller number of key/value heads. This shrinks the [KV cache](#11-the-kv-cache) dramatically (cheaper long-context inference) with minimal quality loss. Llama 2/3 and most modern open models use GQA. (More in §11–12.)

---

## 5. Positional Encoding

### 5.1 The Problem: Attention Is Order-Blind

Look back at the attention equation. It's a weighted *sum* — and sums don't care about order. To self-attention, "dog bites man" and "man bites dog" are **identical sets of tokens**. That's catastrophic for language. We must inject *position* information.

```mermaid
graph LR
    A["Token embedding<br/>(what the word means)"] --> Add["➕"]
    B["Positional encoding<br/>(where the word is)"] --> Add
    Add --> C["Position-aware<br/>token representation"]
```

### 5.2 Approach 1 — Sinusoidal (the original paper)

The original transformer added fixed sine/cosine waves of different frequencies. For position $pos$ and dimension $i$:

$$PE_{(pos, 2i)} = \sin\!\left(\frac{pos}{10000^{2i/d}}\right), \qquad PE_{(pos, 2i+1)} = \cos\!\left(\frac{pos}{10000^{2i/d}}\right)$$

Each dimension is a sine wave of a different wavelength (fast waves for fine position, slow waves for coarse). It's like binary counting with smooth waves. Nice property: relative positions are expressible as a *linear function* of these, helping the model generalize to relative distances.

### 5.3 Approach 2 — Learned Positional Embeddings

Simply learn a vector for each position (like a token embedding table indexed by position). Used by BERT, GPT-2. ⚠️ Downside: can't generalize beyond the max length seen in training (no position-512 vector if you only trained to 511).

### 5.4 Approach 3 — RoPE (Rotary Positional Embedding) — the modern winner

Used by Llama, Mistral, Qwen, most modern open LLMs. Instead of *adding* a position vector, RoPE **rotates** the Q and K vectors by an angle proportional to their position. The dot product $Q_i \cdot K_j$ then naturally depends only on the **relative** distance $(i - j)$.

🔑 **Why RoPE dominates:** (1) it encodes *relative* position directly in the attention scores, (2) it extrapolates to longer sequences better, and (3) techniques like "RoPE scaling / YaRN" let you extend a model's context window *after* training. This is how an 8k-trained model gets stretched to 128k.

| Method | Used by | Extrapolates? | Type |
|--------|---------|---------------|------|
| Sinusoidal | Original Transformer | Somewhat | Additive, fixed |
| Learned | BERT, GPT-2 | No | Additive, learned |
| **RoPE** | Llama, Mistral, Qwen, most modern | **Yes (with scaling)** | Rotary, relative |
| ALiBi | some models | Yes | Bias on scores |

---

## 6. The Feed-Forward Network (FFN)

After attention mixes information *between* tokens, the FFN processes *each token independently*. It's a tiny 2-layer [MLP](../01_ML_Fundamentals/04_Neural_Networks_From_Scratch.md) applied to every position separately (same weights for all positions):

$$\text{FFN}(x) = \sigma(xW_1 + b_1)\,W_2 + b_2$$

- $W_1 \in \mathbb{R}^{d \times d_{ff}}$ **expands** (typically $d_{ff} = 4d$, so 512 → 2048).
- Non-linearity $\sigma$ — originally ReLU, now usually **GELU** or **SwiGLU**.
- $W_2 \in \mathbb{R}^{d_{ff} \times d}$ **contracts** back to $d$.

```mermaid
graph LR
    X["token (d=512)"] --> E["expand → 2048<br/>(W1)"]
    E --> Act["GELU / SwiGLU<br/>non-linearity"]
    Act --> C["contract → 512<br/>(W2)"]
    C --> Out["token (d=512)"]
```

### Why this matters more than people think

🔑 **The FFN holds roughly *two-thirds* of a transformer's parameters** (because $d_{ff} = 4d$ makes those matrices huge). Interpretability work suggests the FFN acts as a giant **key-value memory** — this is where much of the model's factual knowledge is *stored*. Attention moves information around; the FFN is where "Paris is the capital of France" likely lives.

> 💡 Modern models often use **SwiGLU** (a gated variant) instead of plain GELU — it consistently improves quality, which is why Llama, PaLM, and others adopted it. The idea: one linear branch gates another, giving the network more expressive control.

---

## 7. Residuals, LayerNorm & Pre-Norm vs Post-Norm

Two pieces of "plumbing" that look boring but make deep transformers *possible*.

### 7.1 Residual (Skip) Connections

Each sublayer's output is *added* to its input:

$$x_{\text{out}} = x + \text{Sublayer}(x)$$

```mermaid
graph LR
    X["x"] --> S["Sublayer<br/>(attention or FFN)"]
    X --> Add["➕"]
    S --> Add
    Add --> Y["x + Sublayer(x)"]
```

🔑 **Residuals create a gradient "highway."** During backprop, gradients flow *directly* through the `+` to earlier layers, bypassing the sublayer. This solves the [vanishing gradient problem](../01_ML_Fundamentals/05_Deep_Learning_Architectures.md) that made deep nets untrainable. Without residuals, you simply cannot train a 96-layer transformer — gradients would vanish long before reaching the early layers. The "residual stream" is also a useful mental model: a shared communication channel that each block reads from and writes to.

### 7.2 Layer Normalization

LayerNorm re-centers and re-scales each token's activation vector to mean 0, variance 1 (then applies learned scale $\gamma$ and shift $\beta$):

$$\text{LayerNorm}(x) = \gamma \cdot \frac{x - \mu}{\sqrt{\sigma^2 + \epsilon}} + \beta$$

where $\mu, \sigma^2$ are computed over the feature dimension *per token*. This keeps activations in a stable numerical range, preventing them from exploding or shrinking as they pass through dozens of layers — making training far more stable and faster to converge.

⚠️ **LayerNorm, not BatchNorm.** Transformers use LayerNorm (normalize across features, per token) rather than BatchNorm (across the batch) because sequence lengths vary and we don't want tokens' statistics to depend on unrelated examples in the batch.

> 💡 Modern models often use **RMSNorm** — a cheaper LayerNorm variant that skips the mean-centering. Same stabilizing benefit, fewer operations. Llama uses it.

### 7.3 Pre-Norm vs Post-Norm (a real architectural choice)

*Where* you put the LayerNorm matters:

```mermaid
graph TD
    subgraph "Post-Norm (original 2017)"
    P1["x"] --> P2["Sublayer"] --> P3["Add"] --> P4["LayerNorm"]
    P1 --> P3
    end
    subgraph "Pre-Norm (modern, GPT-2 onward)"
    Q1["x"] --> Q2["LayerNorm"] --> Q3["Sublayer"] --> Q4["Add"]
    Q1 --> Q4
    end
```

- **Post-norm** (original): norm *after* the residual add. Powerful but unstable for very deep nets — needs careful learning-rate warmup.
- **Pre-norm** (GPT-2, almost all modern LLMs): norm *before* the sublayer. The residual stream stays "clean," gradients flow even better, training is much more stable at depth.

🔑 **Virtually every modern LLM uses pre-norm.** If you see `x + Sublayer(LayerNorm(x))`, that's pre-norm — and it's why models can be hundreds of layers deep without diverging.

---

## 8. The Full Transformer Block (Assembled)

Now stack the pieces. A modern (pre-norm) decoder block:

```mermaid
graph TD
    In["Input x (n × d)"] --> LN1["LayerNorm"]
    LN1 --> MHA["Multi-Head<br/>Self-Attention<br/>(causal mask)"]
    MHA --> Add1["➕ residual"]
    In --> Add1
    Add1 --> LN2["LayerNorm"]
    LN2 --> FFN["Feed-Forward<br/>(expand → GELU → contract)"]
    FFN --> Add2["➕ residual"]
    Add1 --> Add2
    Add2 --> Out["Output (n × d)<br/>→ next block"]
```

And the whole model:

```mermaid
graph TD
    Tok["Token IDs"] --> Emb["Token Embedding<br/>(lookup table)"]
    Emb --> Pos["+ Positional info<br/>(RoPE/sinusoidal)"]
    Pos --> B1["Block 1"]
    B1 --> B2["Block 2"]
    B2 --> Bd["⋮ (N blocks, e.g. 32–120)"]
    Bd --> BN["Block N"]
    BN --> FLN["Final LayerNorm"]
    FLN --> Head["Output projection<br/>(d → vocab size)"]
    Head --> Soft["Softmax →<br/>next-token probabilities"]
```

🔑 **That's the entire architecture.** Token embedding + position → N identical blocks (attention + FFN, each wrapped in norm + residual) → project to vocabulary → softmax. The "output projection" is often *tied* to the input embedding matrix (weight tying) to save parameters. Train this with [next-token prediction](../01_ML_Fundamentals/02_Types_Of_Learning.md) and you get GPT.

---

## 9. Encoder vs Decoder vs Encoder-Decoder

The original paper had two stacks (encoder + decoder). Modern LLMs usually use just one. Three configurations:

```mermaid
graph TD
    subgraph "Encoder-only (BERT)"
    A["Bidirectional attention<br/>every token sees ALL tokens<br/>→ understanding / embeddings"]
    end
    subgraph "Decoder-only (GPT, Claude, Llama)"
    B["Causal attention<br/>token sees only PAST tokens<br/>→ generation"]
    end
    subgraph "Encoder-Decoder (T5, original)"
    C["Encoder reads input bidirectionally,<br/>decoder generates while<br/>cross-attending to encoder<br/>→ translation, summarization"]
    end
```

| Type | Examples | Attention | Trained on | Best at |
|------|----------|-----------|-----------|---------|
| **Encoder-only** | BERT, RoBERTa, embedding models | Bidirectional | Masked-token prediction | Classification, retrieval, [embeddings](../03_Embeddings_And_Representations/01_What_Are_Embeddings.md) |
| **Decoder-only** | GPT-4, Claude, Llama, Gemini, Mistral | Causal (masked) | Next-token prediction | Chat, generation — **the modern LLM** |
| **Encoder-decoder** | T5, BART, original Transformer | Both + cross-attn | Span corruption / seq2seq | Translation, summarization |

🔑 **Today's chat LLMs are overwhelmingly *decoder-only*.** It turned out that a single causal stack, scaled up, can do understanding *and* generation — simpler and more general than the encoder-decoder split. Encoder-only models still dominate **embeddings and classification** (they're cheaper and bidirectional context helps there).

**Cross-attention** (in encoder-decoder models) is the one twist: the decoder's queries attend to the *encoder's* keys/values, letting the output "look at" the input. You'll meet this concept again conceptually in [RAG](../07_RAG/01_RAG_Architecture.md), where retrieved text plays a similar "condition the generation on external content" role.

---

## 10. Causal Masking & Autoregressive Generation

### 10.1 The Mask

For generation, a token must **not** see future tokens (that would be cheating — it'd peek at the answer). We enforce this by setting the upper triangle of the score matrix to $-\infty$ *before* softmax, so those positions get ~0 weight:

```
Scores (before mask):        After causal mask:
  The cat sat                  The  cat  sat
The  ·   ·   ·               The  ·   -∞   -∞
cat  ·   ·   ·               cat  ·    ·   -∞
sat  ·   ·   ·               sat  ·    ·    ·
```

🔑 **Causal masking is the *only* structural difference that makes a model "generative" vs "understanding."** Same architecture; mask the future → GPT (generation); let it see everything → BERT (understanding).

### 10.2 Autoregressive Generation

Generation is a loop: predict one token, append it, predict the next:

```mermaid
graph LR
    P["prompt"] --> M1["model"] --> T1["token: 'The'"]
    T1 --> M2["model (prompt+'The')"] --> T2["'cat'"]
    T2 --> M3["model (prompt+'The cat')"] --> T3["'sat'"]
    T3 --> Stop["... until stop token / max length"]
```

Each step produces a probability distribution over the vocabulary; a [decoding strategy](06_Decoding_And_Generation.md) (greedy, temperature, top-p) picks the actual token. This left-to-right loop is why generation latency grows with output length, and why the "system/user/assistant" chat format is *just tokens in one causal stream* with special delimiter tokens — the model doesn't have separate "channels," it reads roles as text.

---

## 11. The KV Cache

### 11.1 The Naive Inefficiency

During generation, at each step the model re-computes attention over the *entire* sequence so far. But the Keys and Values for already-generated tokens **don't change** — recomputing them every step is wasteful ($O(n^2)$ work repeated $n$ times = $O(n^3)$ total!).

### 11.2 The Fix: Cache K and V

Store each token's computed K and V vectors. When generating the next token, only compute Q/K/V for the *new* token and reuse the cached K/V for all previous tokens:

```mermaid
graph TD
    New["New token only"] --> QKV["Compute Q,K,V for it"]
    QKV --> Append["Append new K,V to cache"]
    Cache["KV cache<br/>(all previous K,V)"] --> Attend["Attend: new Q vs ALL cached K,V"]
    Append --> Attend
    Attend --> Out["Next token"]
```

🔑 **The KV cache turns per-step cost from $O(n^2)$ to $O(n)$ — it's why the *first* token (prompt processing / "prefill") is slow but each subsequent token ("decode") is fast.** This is also the dominant **memory** consumer at inference: the cache grows with sequence length × layers × heads × dim. Long contexts are memory-hungry precisely because of the KV cache — which is exactly why **GQA/MQA** (sharing K/V across query heads, §4.3) was invented: it shrinks the cache, enabling cheaper long-context serving.

---

## 12. Complexity, Scaling Laws & Efficiency

### 12.1 The $O(n^2)$ Wall

Self-attention compares every token with every other token: the score matrix is $n \times n$. So:

$$\text{Attention compute} \propto n^2 \cdot d$$

🔑 **Doubling the context length *quadruples* attention compute and memory.** This single fact is the root cause of why long-context models are expensive, why context windows were historically small, and why a huge research effort targets making attention cheaper.

### 12.2 Efficiency Tricks (worth knowing by name)

| Technique | What it does | Why you care |
|-----------|-------------|--------------|
| **FlashAttention** | Reorders the attention computation to avoid materializing the full $n\times n$ matrix in slow memory | 2–4× faster, less memory — used everywhere now |
| **GQA / MQA** | Query heads share K/V heads | Smaller KV cache → cheaper long-context inference |
| **Sliding-window / sparse attention** | Each token attends to a local window, not all tokens | Near-linear cost (Mistral uses this) |
| **RoPE scaling / YaRN** | Stretch positional encoding | Extend context window post-training |
| **Quantization (INT8/INT4)** | Lower-precision weights | Fit big models on small GPUs (Module 05) |

You won't implement these, but recognizing them lets you read model cards ("uses GQA + sliding-window attention, 32k context via RoPE scaling") and understand the tradeoffs.

### 12.3 Scaling Laws — Why "Just Make It Bigger" Worked

Empirically (Kaplan et al. 2020; Chinchilla, Hoffmann et al. 2022), loss falls *predictably* as a power law in model size, data, and compute. The architecture barely changed from 2017 to today — it mostly got **bigger and trained on more data**. Chinchilla's key correction: many early models were *undertrained* — for a given compute budget you should roughly scale parameters and training tokens *together* (≈20 tokens per parameter), not just grow parameters.

| Model | Layers | Heads | ~Params | Context |
|-------|--------|-------|---------|---------|
| BERT-base | 12 | 12 | 110M | 512 |
| GPT-2 | 48 | 25 | 1.5B | 1,024 |
| GPT-3 | 96 | 96 | 175B | 2,048 |
| Llama 3 (8B) | 32 | 32 (GQA: 8 KV) | 8B | 8k → 128k (scaled) |
| Frontier LLMs | 100+ | many | hundreds of B–T | 128k–1M+ |

> 💡 The fact that *the same recipe keeps working as you scale* — no new ideas needed, just more compute/data — is arguably the most important and surprising empirical result in modern AI. It's why labs spend hundreds of millions on single training runs.

---

## 13. Full Code: A Working Transformer Block in NumPy

Everything above, in runnable code. This is a *complete* (if tiny) decoder block — attention, multi-head, causal mask, FFN, pre-norm, residuals.

```python
import numpy as np

def softmax(x):
    e = np.exp(x - x.max(axis=-1, keepdims=True))
    return e / e.sum(axis=-1, keepdims=True)

def layer_norm(x, gamma=1.0, beta=0.0, eps=1e-5):
    mu = x.mean(-1, keepdims=True)
    var = x.var(-1, keepdims=True)
    return gamma * (x - mu) / np.sqrt(var + eps) + beta

def gelu(x):                                          # smooth ReLU, used in modern transformers
    return 0.5 * x * (1 + np.tanh(np.sqrt(2/np.pi) * (x + 0.044715 * x**3)))

# ---- Scaled dot-product attention for ONE head ----
def attention(Q, K, V, causal=True):
    d_k = K.shape[-1]
    scores = Q @ K.T / np.sqrt(d_k)                   # (n × n) — STEP 3: scale by sqrt(d_k)
    if causal:                                        # STEP 3.5: mask the future
        n = scores.shape[0]
        mask = np.triu(np.full((n, n), -1e9), k=1)    # upper triangle → -inf
        scores = scores + mask
    weights = softmax(scores)                         # STEP 4: each row sums to 1
    return weights @ V, weights                       # STEP 5: weighted sum of values

# ---- Multi-head attention ----
def multi_head_attention(x, params, n_heads=2, causal=True):
    n, d = x.shape
    d_k = d // n_heads                                # split dimension across heads
    Q = x @ params['Wq']; K = x @ params['Wk']; V = x @ params['Wv']
    head_outputs = []
    for h in range(n_heads):                          # each head works on its slice
        s = slice(h * d_k, (h + 1) * d_k)
        out, _ = attention(Q[:, s], K[:, s], V[:, s], causal)
        head_outputs.append(out)
    concat = np.concatenate(head_outputs, axis=-1)    # back to (n × d)
    return concat @ params['Wo']                      # mix heads with W_O

# ---- Feed-forward network ----
def feed_forward(x, params):
    return gelu(x @ params['W1']) @ params['W2']      # expand → GELU → contract

# ---- One PRE-NORM decoder block ----
def transformer_block(x, params, n_heads=2):
    # Sublayer 1: attention (note pre-norm: LayerNorm BEFORE sublayer, residual around it)
    a = multi_head_attention(layer_norm(x), params, n_heads, causal=True)
    x = x + a                                         # residual connection
    # Sublayer 2: FFN
    f = feed_forward(layer_norm(x), params)
    x = x + f                                         # residual connection
    return x

# ---- Run it ----
np.random.seed(0)
n, d, n_heads = 4, 8, 2                               # 4 tokens, dim 8, 2 heads
x = np.random.randn(n, d)
params = {
    'Wq': np.random.randn(d, d) * 0.1,
    'Wk': np.random.randn(d, d) * 0.1,
    'Wv': np.random.randn(d, d) * 0.1,
    'Wo': np.random.randn(d, d) * 0.1,
    'W1': np.random.randn(d, d * 4) * 0.1,           # FFN expands 4x
    'W2': np.random.randn(d * 4, d) * 0.1,
}
out = transformer_block(x, params, n_heads)
print("Input shape: ", x.shape)
print("Output shape:", out.shape)                    # (4, 8) — same shape, richer representation

# Inspect a causal attention pattern (token 0 can't see future tokens):
Q = x @ params['Wq']; K = x @ params['Wk']; V = x @ params['Wv']
_, weights = attention(Q[:, :4], K[:, :4], V[:, :4], causal=True)
print("\nCausal attention weights (note upper triangle ≈ 0):")
print(np.round(weights, 2))
```

> 💡 Stack `transformer_block` 32–96 times, add a token-embedding lookup + RoPE at the front and a vocab projection + softmax at the end, train on the internet with [next-token prediction](../01_ML_Fundamentals/02_Types_Of_Learning.md) — and you have a real GPT. **The production architecture is genuinely this; everything else is scale, data, and the efficiency tricks in §12.** You now understand the machine behind every LLM.

---

## 14. Common Pitfalls

- ⚠️ **Forgetting the $\sqrt{d_k}$ scaling.** Without it, large dot products saturate softmax → vanishing gradients → training fails. It's the most easily-overlooked critical detail (§3.3).
- ⚠️ **Forgetting positional encoding entirely.** Attention is order-blind; with no positional info, "dog bites man" = "man bites dog" (§5.1).
- ⚠️ **Confusing causal vs bidirectional attention.** Masking the future → generation (GPT). Seeing everything → understanding (BERT). This one choice defines what the model is for (§10).
- ⚠️ **Thinking multi-head costs more than single-head.** It doesn't — you *split* the dimension across heads ($d_k = d/h$), not add to it (§4.2).
- ⚠️ **Underestimating the FFN.** Everyone fixates on attention, but the FFN holds ~2/3 of parameters and stores much of the model's knowledge (§6).
- ⚠️ **Ignoring the $O(n^2)$ attention cost.** Doubling context quadruples attention work and memory — the root of long-context expense (§12.1).
- ⚠️ **Assuming more heads/layers always helps linearly.** Returns diminish; Chinchilla says scale params *and* data together (§12.3).
- ⚠️ **Mixing up pre-norm and post-norm.** Modern models put the norm *before* the sublayer (pre-norm) for training stability at depth (§7.3).
- ⚠️ **Believing the model "decides" or "wants."** Attention weights are a learned, mechanical weighted-average — useful interpretively, but not intent.

---

## 15. Exercises

🧪 **Exercise 1 (math, do by hand).** Two tokens have query/key dot products of 2.0 and 4.0 with $d_k = 4$. Compute the scaled scores, then the softmax attention weights. Now redo it *without* the $\sqrt{d_k}$ scaling but with raw scores of 20 and 40. What happens to the weights, and why is that bad for training?

🧪 **Exercise 2 (conceptual).** Explain Query, Key, and Value in your own words using the database analogy. Why does separating "matching" (Q·K) from "content" (V) make attention more expressive than just using the raw embeddings?

🧪 **Exercise 3 (matching).** For each task pick encoder-only, decoder-only, or encoder-decoder and justify: (a) sentiment classification, (b) a chatbot, (c) English→German translation, (d) generating sentence embeddings for semantic search.

🧪 **Exercise 4 (coding).** In the code, set `causal=False` in `transformer_block`'s attention call and print the attention weights. How does the pattern change? Explain what causal masking enforces and why autoregressive generation *requires* it.

🧪 **Exercise 5 (coding).** Modify `multi_head_attention` to run with `n_heads=1` vs `n_heads=4` (with `d=8`). Confirm the output shape is identical. Explain why the parameter count is the same regardless of head count.

🧪 **Exercise 6 (reasoning).** A model has 32 layers, 32 query heads, 8 KV heads (GQA), and 128k context. Explain in plain language: (a) what "layers" contribute, (b) what "heads" contribute, (c) why GQA (8 KV heads) helps, and (d) why the 128k context makes inference memory-hungry.

🧪 **Exercise 7 (scenario).** Your team's LLM is slow on the *first* token of long prompts but fast afterward. Using §11, explain why (prefill vs decode + KV cache), and name one technique from §12 that would reduce the memory cost of long contexts.

🧪 **Exercise 8 (synthesis).** Draw the full transformer block from memory (attention → residual → FFN → residual, with pre-norm). Label where positional encoding enters, where the causal mask applies, and where the KV cache is reused.

---

## 16. Resources

**Start here (visual, intuition):**
- 🔗 **Jay Alammar — "The Illustrated Transformer"** ([jalammar.github.io](https://jalammar.github.io/illustrated-transformer/)) — *the* canonical visual walkthrough of Q/K/V and multi-head. Read it twice. *Free.*
- 🔗 **3Blue1Brown — "Attention in transformers" & "But what is a GPT?"** (Deep Learning series, YouTube) — the most beautiful visual explanation of attention as moving information in a high-dimensional space. *Free.*

**Build one yourself (the best way to truly get it):**
- 🔗 **Andrej Karpathy — "Let's build GPT: from scratch, in code, spelled out"** (YouTube, ~2h) — codes a working GPT live. If you do *one* thing, do this. *Free, essential.*
- 🔗 **"The Annotated Transformer"** (Harvard NLP) — the original paper interleaved with runnable PyTorch, line by line. *Free.*

**Go deeper (mechanics & modern variants):**
- 🔗 **"Attention Is All You Need"** (Vaswani et al., 2017) — the original paper. Skim it *after* the Alammar post; it'll finally make sense. *Free on arXiv.*
- 🔗 **RoPE paper** ("RoFormer", Su et al.) and **FlashAttention** (Dao et al.) — for §5 and §12 deep dives. *Free on arXiv.*
- 🔗 **Anthropic — "A Mathematical Framework for Transformer Circuits"** (transformer-circuits.pub) — for interpretability / what heads actually do. Advanced but illuminating. *Free.*
- 🔗 **Lilian Weng — "The Transformer Family"** (lilianweng.github.io) — a superb survey of all the variants (sparse attention, GQA, etc.). *Free.*

---

➡️ **Next:** [04 · How LLMs Are Built](04_How_LLMs_Are_Built.md) — the full training pipeline from raw text to aligned assistant (pretraining → SFT → RLHF/DPO).
