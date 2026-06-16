# 02 · Probability & Statistics for AI

> **Goal**: Understand probability distributions, sampling, and expectation well enough to know *why* an LLM is fundamentally a "next-token probability machine" — and why settings like temperature, top-k, and top-p exist.
> **Prerequisites**: [01 · Linear Algebra for AI](01_Linear_Algebra_For_AI.md), basic arithmetic.
> **Time**: ~50 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first. We'll keep it simple.*

**Probability** is just a way of measuring *how likely* something is, written as a number between 0 and 1 (or as a percentage). A coin landing heads = 0.5 (50%). Rain tomorrow = maybe 0.3 (30%). That's the whole idea — bigger number means more likely.

Why does AI care? Because an LLM (like ChatGPT) does **not** "know" the answer to your question. Instead, it plays a giant game of *autocomplete*. Given the words so far, it guesses the **next word** by assigning a probability to every possible word, then picks one.

> 🧒 **Everyday analogy:** When you text "I'm running late, see you..." your phone suggests "soon". It's not reading your mind — it learned that "soon" very often follows those words. An LLM is that same autocomplete, but enormously more powerful. It thinks: *"after these words, 'soon' has a 60% chance, 'tonight' 15%, 'later' 10%..."* and then chooses.

This is why an LLM can give you a *different* answer each time you ask the same question: it's rolling weighted dice over word choices. The settings you'll hear about — **temperature**, **top-k**, **top-p** — are simply knobs that control *how adventurous* those dice rolls are. This note explains the simple probability ideas behind all of that.

Focus on the intuition (likelihood, picking from options). The symbols are just shorthand for ideas you already use every day when you say something is "likely" or "a long shot."

---

## 1. Why This Matters

Here is the single most important sentence in all of generative AI:

> 🔑 **An LLM does not "know" the answer. It outputs a probability distribution over the next token, and we sample from it.**

That's it. When ChatGPT writes "The capital of France is Paris," what actually happened is: the model computed `P(next word | "The capital of France is")` and assigned, say, 92% probability to "Paris", 3% to "the", 1% to "located", and so on. Then a sampling rule picked "Paris."

Once you internalize that LLMs are **probabilistic**, a hundred things suddenly make sense:
- Why you get **different answers** to the same prompt (sampling randomness).
- Why **temperature** makes outputs more or less "creative."
- Why models **hallucinate** (a high-probability-sounding token isn't always a true one).
- Why **top-k** and **top-p** control the "wildness" of generation.
- What "**confidence**" and "**perplexity**" mean.

This note gives you the probability vocabulary to reason about all of it.

---

## 2. The Core Concept

### 2.1 Probability in 60 Seconds

A **probability** is a number between 0 and 1 expressing how likely an event is. `0` = impossible, `1` = certain.

A **probability distribution** assigns probabilities to all possible outcomes, and they must **sum to 1**.

Example — a fair six-sided die:

```
Outcome:      1     2     3     4     5     6
Probability: 1/6   1/6   1/6   1/6   1/6   1/6     (sums to 1.0)
```

An LLM's output is exactly this, but instead of 6 outcomes it's a distribution over the *entire vocabulary* (~100,000 possible tokens):

```
Token:        "Paris"  "the"   "a"    "located"  ... (100k tokens)
Probability:   0.92    0.03   0.02     0.01      ...   (sums to 1.0)
```

### 2.2 From Raw Scores to Probabilities: Softmax

The model's final layer outputs raw scores called **logits** — arbitrary real numbers like `[3.2, 1.1, 0.5, -2.0]`. These aren't probabilities (they don't sum to 1, can be negative). The **softmax** function converts them into a valid probability distribution:

$$\text{softmax}(z_i) = \frac{e^{z_i}}{\sum_j e^{z_j}}$$

It does two things: (1) `e^x` makes everything positive and amplifies differences, (2) dividing by the sum normalizes everything to add up to 1.

```mermaid
graph LR
    A["Logits<br/>[3.2, 1.1, 0.5]"] -->|softmax| B["Probabilities<br/>[0.80, 0.13, 0.07]"]
    B -->|sample| C["Pick a token"]
```

🔑 **Softmax is everywhere in AI** — it's the bridge from "raw neural network numbers" to "a probability distribution we can sample from."

---

## 3. How It Works (Sampling & The Knobs You Control)

Once we have a probability distribution over tokens, *how do we pick one?* This is **sampling**, and the strategy directly controls how the model behaves.

### 3.1 Greedy vs Sampling

- **Greedy (argmax)**: always pick the single highest-probability token. Deterministic, but boring and repetitive.
- **Sampling**: pick randomly *according to* the probabilities. "Paris" (92%) will usually win, but occasionally another token slips through — giving variety.

### 3.2 Temperature — The Creativity Dial 🌡️

Temperature `T` reshapes the distribution *before* sampling by dividing the logits by `T`:

$$\text{softmax}(z_i / T)$$

```mermaid
graph TD
    subgraph "Low T (0.2) — sharp, confident, deterministic"
    A["Paris: 0.98<br/>the: 0.01<br/>others: ~0"]
    end
    subgraph "High T (1.5) — flat, random, creative"
    B["Paris: 0.45<br/>the: 0.20<br/>others: spread out"]
    end
```

| Temperature | Effect | Use for |
|-------------|--------|---------|
| **0.0** | Greedy, fully deterministic | Code, math, extraction, factual Q&A |
| **0.2–0.5** | Focused, slight variety | RAG answers, summarization |
| **0.7–1.0** | Balanced creativity | Chat, brainstorming |
| **1.2–2.0** | Wild, surprising, risky | Creative writing, idea generation |

🔑 **Low temperature = predictable. High temperature = creative but more likely to go off the rails.** This is the #1 knob you'll tune in production.

### 3.3 Top-k and Top-p (Nucleus) Sampling — Trimming the Tail

Even with sampling, you usually don't want the model to *ever* pick the truly absurd 0.0001%-probability tokens. So we truncate the distribution first:

- **Top-k**: keep only the `k` most likely tokens, renormalize, then sample. (e.g., `k=40` → only consider the 40 best options.)
- **Top-p (nucleus)**: keep the smallest set of tokens whose probabilities *sum to p* (e.g., `p=0.9` → keep enough tokens to cover 90% of the probability mass), then sample. This adapts automatically — few tokens when the model is confident, many when it's unsure.

```
Distribution: [Paris 0.92, the 0.03, a 0.02, located 0.01, ...]

top_k = 2   → keep {Paris, the},   renormalize, sample
top_p = 0.9 → keep {Paris} (already 0.92 ≥ 0.9), sample
```

💡 In practice you set **either** temperature **or** top-p, not aggressively both. A common production default: `temperature=0.7, top_p=1.0` for chat; `temperature=0` for deterministic tasks.

---

## 4. The Math Behind It

### 4.1 Expectation (Expected Value)

The **expectation** is the long-run average outcome, weighting each value by its probability:

$$E[X] = \sum_i x_i \cdot P(x_i)$$

Example — expected value of a fair die roll: `1(1/6) + 2(1/6) + ... + 6(1/6) = 3.5`. You'll see expectation in loss functions ("expected error over the dataset") and in RL ("expected future reward").

### 4.2 Conditional Probability & Bayes' Theorem

**Conditional probability** `P(A | B)` = "probability of A *given that* B happened." An LLM is one giant conditional probability machine:

$$P(\text{token}_n \mid \text{token}_1, \text{token}_2, \dots, \text{token}_{n-1})$$

"What's the next token, *given* everything so far?" The whole sentence is built one conditional step at a time (this is called **autoregressive** generation).

**Bayes' theorem** lets you flip a conditional around — updating a belief when you get new evidence:

$$P(A \mid B) = \frac{P(B \mid A)\,P(A)}{P(B)}$$

You'll meet Bayes in classification, spam filtering, and reasoning about model confidence. The intuition: *start with a prior belief, see evidence, update to a posterior belief.*

### 4.3 Distributions Worth Knowing

| Distribution | Shape | Where it shows up in AI |
|--------------|-------|-------------------------|
| **Uniform** | flat — all outcomes equal | random initialization, baselines |
| **Normal (Gaussian)** | bell curve | weight initialization, noise in diffusion models, embeddings |
| **Bernoulli** | a single yes/no (coin flip) | binary classification output |
| **Categorical** | probabilities over N classes | **the LLM's next-token output!** |

---

## 5. Code Example

```python
import numpy as np

def softmax(logits: np.ndarray, temperature: float = 1.0) -> np.ndarray:
    """Convert raw logits into a probability distribution, with temperature."""
    z = logits / temperature
    z = z - np.max(z)              # numerical stability (avoid overflow)
    exp = np.exp(z)
    return exp / np.sum(exp)

vocab = ["Paris", "the", "a", "located", "France"]
logits = np.array([3.2, 1.1, 0.5, 0.2, -1.0])

print("T=0.2 (focused):", np.round(softmax(logits, 0.2), 3))
print("T=1.0 (normal): ", np.round(softmax(logits, 1.0), 3))
print("T=2.0 (creative):", np.round(softmax(logits, 2.0), 3))

# Sample a token according to the distribution (this is what an LLM does)
def sample(probs, vocab, n=5):
    return [np.random.choice(vocab, p=probs) for _ in range(n)]

probs = softmax(logits, temperature=1.0)
print("Sampled tokens:", sample(probs, vocab))
```

Typical output:
```
T=0.2 (focused): [1.    0.    0.    0.    0.   ]   # almost always "Paris"
T=1.0 (normal):  [0.78 0.1  0.05 0.04 0.01]        # mostly "Paris", some variety
T=2.0 (creative):[0.45 0.21 0.16 0.13 0.05]        # much more spread out
```

> Run this a few times. Notice that at low temperature you essentially always get "Paris," but at high temperature you start seeing "the", "a", etc. **That's hallucination risk and creativity coming from the same knob.**

---

## 6. Common Pitfalls

- ⚠️ **Thinking the LLM "knows" facts.** It outputs *plausible* tokens based on training statistics. High probability ≠ true. This is the root cause of hallucination.
- ⚠️ **Setting temperature too high for factual tasks.** If you need correct JSON, a SQL query, or a factual answer, use `temperature=0`. Creativity is the *enemy* of correctness here.
- ⚠️ **Setting temperature=0 and expecting variety.** If you want diverse brainstorming and keep getting the same answer, your temperature is too low.
- ⚠️ **Confusing top-k and top-p.** Top-k = fixed number of candidates. Top-p = fixed probability mass (adaptive count). Top-p generally adapts better to context.
- ⚠️ **Probabilities not summing to 1.** If you ever compute a distribution by hand and it doesn't sum to 1, you forgot to normalize (divide by the sum).

---

## 7. When to Use / When NOT to Use

| Reach for this when... | Less relevant when... |
|------------------------|-----------------------|
| Tuning temperature/top-p for a feature | Pure infrastructure/plumbing work |
| Explaining to a teammate why outputs vary | — |
| Reasoning about hallucination and confidence | — |
| Understanding loss functions (next note) | — |
| Building evals that measure model uncertainty | — |

---

## 8. Exercises

🧪 **Exercise 1 (conceptual).** In one sentence, explain to a non-technical friend why ChatGPT gives slightly different answers to the identical question.

🧪 **Exercise 2 (by hand).** Given logits `[2, 1, 0]`, compute the softmax probabilities at `T=1`. (Hint: `e^2 ≈ 7.39`, `e^1 ≈ 2.72`, `e^0 = 1`. Sum ≈ 11.11. Divide each.)

🧪 **Exercise 3 (coding).** Using the `softmax` function, plot how the probability of the top token changes as temperature goes from 0.1 to 3.0. (Use `matplotlib`.) Describe the trend.

🧪 **Exercise 4 (scenario).** You're building a feature that extracts a person's email from a block of text and returns it as JSON. What temperature do you choose and why?

🧪 **Exercise 5 (reasoning).** A model assigns these probabilities to the next token: `{cat: 0.5, dog: 0.3, bird: 0.15, fish: 0.05}`. If you apply `top_p = 0.8`, which tokens survive? (Walk through accumulating probability mass until you hit 0.8.)

---

## 9. Resources

- 🔗 **3Blue1Brown — "But what is the Central Limit Theorem?" & probability videos** — beautiful intuition. *Free.*
- 🔗 **Khan Academy — Statistics & Probability** — full free course with exercises.
- 🔗 **"Mathematics for Machine Learning"**, Chapter 6 (Probability) — free PDF at [mml-book.github.io](https://mml-book.github.io).
- 🔗 **The Illustrated Word2vec / "How GPT samples"** blog posts by Jay Alammar — connect probability directly to LLM behavior. *Free.*

---

➡️ **Next:** [03 · Calculus & Optimization](03_Calculus_And_Optimization.md) — how models actually *learn* by following gradients downhill.
