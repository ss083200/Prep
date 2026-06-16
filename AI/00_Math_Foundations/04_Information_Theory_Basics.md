# 04 · Information Theory Basics for AI

> **Goal**: Understand entropy, cross-entropy, and KL divergence — the concepts behind the loss function that trains *every* language model, and the metric (perplexity) used to evaluate them.
> **Prerequisites**: [02 · Probability & Statistics](02_Probability_And_Statistics.md), [03 · Calculus & Optimization](03_Calculus_And_Optimization.md).
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Here's the gentle version first.*

This note is about measuring **surprise**. That sounds odd for a math topic, but it's the key idea.

- If I tell you "the sun rose this morning," you learn almost nothing — *zero surprise*.
- If I tell you "it snowed in the desert today," that's *very surprising* — it carries a lot of information.

**Information theory** turns this gut feeling into numbers. The big terms:

- **Entropy** = the *average surprise* of a situation. A fair coin (50/50) is more uncertain — more surprising on average — than a weighted coin that lands heads 99% of the time.
- **Cross-entropy** = how surprised a *model* is by the real answer. This is the exact "wrongness score" (the **loss** from the [last note](03_Calculus_And_Optimization.md)) that every language model is trained to make small. When the model confidently predicts the right next word, surprise is low → loss is low → good.
- **Perplexity** = the same thing in friendlier clothing: roughly, *"how many words is the model torn between, on average?"* Perplexity of 1 = perfectly confident and correct. Lower is better.

> 🧒 **Everyday analogy:** Think of the game *20 Questions*. A good player asks questions that cut the possibilities in half each time, quickly zeroing in on the answer. Information theory is the math of "how many yes/no questions does it take to pin down the answer?" A confident, well-trained model needs very few — it's rarely surprised.

You don't need to compute these by hand in your job, but understanding "the model is just trying to be less surprised by the truth" demystifies how *all* LLMs learn.

---

## 1. Why This Matters

When an LLM is trained, what *exactly* is the "wrongness score" (loss) that gradient descent minimizes? The answer is **cross-entropy loss**. And the metric you'll see quoted for model quality — **perplexity** — is just cross-entropy in different clothing.

> 🔑 **Cross-entropy measures how *surprised* the model is by the correct next token. Training = reducing the model's surprise at real text. A well-trained model is rarely surprised by natural language.**

This note gives you the three core ideas:
- **Entropy** — how much uncertainty/information is in a distribution.
- **Cross-entropy** — the loss function for classification and language modeling.
- **KL divergence** — how different two distributions are (used in RLHF, distillation, and more).

Understanding these makes you fluent in *how models are trained and measured*, which matters even if you only ever consume models via API.

---

## 2. The Core Concept

### 2.1 Information = Surprise

Information theory (Claude Shannon, 1948) starts with a simple idea: **a surprising event carries more information than an expected one.**

- "The sun rose this morning." → 0 surprise, ~0 information.
- "It snowed in the Sahara today." → huge surprise, lots of information.

Mathematically, the information content of an event with probability `p` is:

$$I = -\log_2(p)$$

The rarer the event (smaller `p`), the larger `-log(p)`. A certain event (`p=1`) carries `-log(1) = 0` bits of information. Measured in **bits** when using log base 2.

### 2.2 Entropy — Average Surprise

**Entropy** `H` is the *expected* (average) information of a distribution — how uncertain it is overall:

$$H(P) = -\sum_i p_i \log_2(p_i)$$

```mermaid
graph TD
    subgraph "Low entropy — predictable"
    A["Loaded die:<br/>90% sixes<br/>H ≈ 0.6 bits"]
    end
    subgraph "High entropy — uncertain"
    B["Fair die:<br/>each face 1/6<br/>H ≈ 2.58 bits"]
    end
```

- **Low entropy** = predictable, little uncertainty (a near-certain outcome).
- **High entropy** = uniform, maximum uncertainty (all outcomes equally likely).

A fair coin has entropy `1 bit` (maximum for two outcomes). A two-headed coin has entropy `0` (you always know the result).

🔑 Entropy answers: *"On average, how many yes/no questions would I need to guess the outcome?"*

---

## 3. How It Works (Cross-Entropy: The LLM Loss Function)

### 3.1 The Setup

When predicting the next token, the model outputs a probability distribution `Q` (its prediction). The *truth* is a distribution `P` that puts 100% on the actual correct token (a "one-hot" distribution).

**Cross-entropy** measures how well the model's predicted distribution `Q` matches the true distribution `P`:

$$H(P, Q) = -\sum_i p_i \log(q_i)$$

Because `P` is one-hot (1 for the correct token, 0 everywhere else), this collapses to something beautifully simple:

$$\text{loss} = -\log(q_{\text{correct token}})$$

🔑 **The loss is just the negative log of the probability the model assigned to the *correct* token.**

### 3.2 Why This Is the Perfect Loss

```mermaid
graph LR
    A["Model assigns 0.95<br/>to correct token"] -->|"-log(0.95)"| B["loss ≈ 0.05<br/>tiny ✅"]
    C["Model assigns 0.01<br/>to correct token"] -->|"-log(0.01)"| D["loss ≈ 4.6<br/>huge ❌"]
```

- If the model is **confident and right** (assigned 0.95 to the correct token): `-log(0.95) ≈ 0.05` → tiny loss. Good.
- If the model is **confidently wrong** (assigned 0.01 to the correct token): `-log(0.01) ≈ 4.6` → big loss. The gradient pushes hard to fix it.

The `-log` shape **punishes confident mistakes severely** and rewards confident correct answers — exactly what you want training to optimize.

### 3.3 Perplexity — Cross-Entropy You Can Read

**Perplexity** is just the exponential of the average cross-entropy loss:

$$\text{Perplexity} = e^{\text{average cross-entropy}}$$

Intuition: perplexity ≈ "on average, how many tokens is the model *effectively choosing between*?" 

- Perplexity of 1 → the model is perfectly certain every time (knows the next token exactly).
- Perplexity of 100 → the model is as confused as if randomly picking among 100 options.

🔑 **Lower perplexity = better language model.** When you read "GPT-X achieves perplexity 3.2 on this benchmark," it means the model is, on average, only mildly uncertain about the next token.

### 3.4 KL Divergence — Distance Between Distributions

**Kullback-Leibler (KL) divergence** measures how different distribution `Q` is from a reference `P`:

$$D_{KL}(P \| Q) = \sum_i p_i \log\frac{p_i}{q_i}$$

Relationship: `Cross-entropy = Entropy + KL divergence`. KL is the "extra surprise" from using the wrong distribution `Q` instead of the true `P`. It's always `≥ 0`, and `= 0` only when `P = Q`.

Where you'll meet KL divergence:
- **RLHF / PPO**: a KL penalty keeps the fine-tuned model from drifting too far from the original (prevents it "forgetting how to speak").
- **Knowledge distillation**: train a small "student" model to match a big "teacher's" output distribution by minimizing KL.
- **Variational methods** (e.g., VAEs, diffusion models).

> ⚠️ KL divergence is **not symmetric**: `D_KL(P‖Q) ≠ D_KL(Q‖P)`. It's a "directed" difference, not a true distance.

---

## 4. The Math Behind It (Worked Example)

Suppose the correct next token is "Paris," and we compare two models:

**Model A (well-trained):** assigns `P(Paris) = 0.9`.
- loss = `-log(0.9) ≈ 0.105` (using natural log) → low loss ✅

**Model B (poorly-trained):** assigns `P(Paris) = 0.1`.
- loss = `-log(0.1) ≈ 2.303` → high loss ❌

Model B's loss is ~22× larger, so gradient descent will push much harder to correct Model B's parameters. Over billions of such tokens, the model learns to assign high probability to tokens that actually appear in real text — i.e., it learns language.

**Entropy example** — compare a fair vs loaded coin:
- Fair coin `[0.5, 0.5]`: `H = -(0.5 log₂0.5 + 0.5 log₂0.5) = -(−0.5 − 0.5) = 1 bit`.
- Loaded coin `[0.9, 0.1]`: `H = -(0.9 log₂0.9 + 0.1 log₂0.1) ≈ 0.47 bits`. Less uncertain → less entropy.

---

## 5. Code Example

```python
import numpy as np

def entropy(probs: np.ndarray) -> float:
    """Shannon entropy in bits. Higher = more uncertain."""
    probs = probs[probs > 0]              # avoid log(0)
    return -np.sum(probs * np.log2(probs))

def cross_entropy_loss(predicted: np.ndarray, correct_index: int) -> float:
    """LLM-style loss: negative log prob of the correct token (natural log)."""
    return -np.log(predicted[correct_index])

def perplexity(avg_cross_entropy: float) -> float:
    return np.exp(avg_cross_entropy)

# Entropy: predictable vs uncertain distributions
print("Fair coin entropy:  ", round(entropy(np.array([0.5, 0.5])), 3))   # 1.0 bit
print("Loaded coin entropy:", round(entropy(np.array([0.9, 0.1])), 3))   # ~0.47 bits

# Cross-entropy loss: good model vs bad model (correct token at index 0)
good = np.array([0.9, 0.05, 0.05])
bad  = np.array([0.1, 0.45, 0.45])
print("Good model loss:", round(cross_entropy_loss(good, 0), 3))  # ~0.105
print("Bad model loss: ", round(cross_entropy_loss(bad, 0), 3))   # ~2.303

# Perplexity from an average loss
print("Perplexity (loss=0.105):", round(perplexity(0.105), 2))    # ~1.11
print("Perplexity (loss=2.303):", round(perplexity(2.303), 2))    # ~10.0
```

> 💡 Notice perplexity ≈ 10 when loss ≈ 2.3 — meaning the bad model is as uncertain as if guessing among 10 equally-likely tokens. That's a tangible, readable measure of model quality.

---

## 6. Common Pitfalls

- ⚠️ **log(0) = −∞.** If a model assigns probability 0 to the correct token, loss is infinite. In practice softmax never outputs exactly 0, but numerical underflow can happen — frameworks add tiny epsilons to guard against it.
- ⚠️ **Mixing log bases.** Bits use log base 2; "nats" use natural log (base e). Loss in ML is usually natural log. Be consistent.
- ⚠️ **Assuming KL is symmetric.** It is not. `D_KL(P‖Q) ≠ D_KL(Q‖P)`. The order matters.
- ⚠️ **Comparing perplexity across different tokenizers.** Perplexity depends on how text is tokenized. Two models with different vocabularies aren't directly comparable by perplexity alone.
- ⚠️ **Thinking lower entropy is always "better."** Entropy isn't good or bad — it just measures uncertainty. Low entropy in model output can mean confidence *or* mode collapse (repetitive, boring text).

---

## 7. When to Use / When NOT to Use

| Useful when... | Less relevant when... |
|----------------|-----------------------|
| Reading model benchmark reports (perplexity) | Pure API plumbing |
| Understanding *how* models are trained | — |
| Reasoning about RLHF and the KL penalty | — |
| Building distillation or evaluation pipelines | — |
| Interpreting "the model is uncertain here" | — |

---

## 8. Exercises

🧪 **Exercise 1 (conceptual).** Explain in one sentence why a confident *wrong* prediction is penalized far more than an uncertain wrong prediction under cross-entropy loss.

🧪 **Exercise 2 (by hand).** Compute the entropy (in bits) of a fair 4-sided die `[0.25, 0.25, 0.25, 0.25]`. (Hint: should be exactly 2 bits.)

🧪 **Exercise 3 (coding).** Using the code above, compute the cross-entropy loss when the model assigns the correct token a probability of `0.5`, `0.9`, `0.99`, and `0.999`. Plot loss vs probability. What shape do you see?

🧪 **Exercise 4 (scenario).** Model A has perplexity 3.0 on a test set; Model B has perplexity 15.0. Which is the better language model, and roughly how should you interpret those numbers?

🧪 **Exercise 5 (reasoning).** During RLHF, a KL-divergence penalty is added between the fine-tuned model and the original model. Why? What would happen *without* that penalty?

---

## 9. Resources

- 🔗 **3Blue1Brown — "But what is information?" / Khan Academy Information Theory** — visual intuition for entropy and bits. *Free.*
- 🔗 **Chris Olah — "Visual Information Theory"** ([colah.github.io](https://colah.github.io)) — the single best visual blog post on entropy, cross-entropy, and KL divergence. *Free, highly recommended.*
- 🔗 **"The Illustrated GPT-2"** by Jay Alammar — connects cross-entropy loss to language model training. *Free.*
- 🔗 **"Mathematics for Machine Learning"** — free PDF at [mml-book.github.io](https://mml-book.github.io).

---

🎉 **You've finished Module 00 — Math Foundations!** You now understand the vocabulary that underpins everything else: vectors & cosine similarity (linear algebra), probability distributions & sampling (the LLM's output), gradient descent (training), and cross-entropy (the loss). 

➡️ **Next module:** [01 · ML Fundamentals → What Is Machine Learning](../01_ML_Fundamentals/01_What_Is_Machine_Learning.md) — now we assemble these tools into actual learning systems.
