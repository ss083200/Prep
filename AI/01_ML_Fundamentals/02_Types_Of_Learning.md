# 02 · Types of Learning

> **Goal**: Understand the four paradigms of machine learning — supervised, unsupervised, reinforcement, and self-supervised — and see exactly which ones combine to create a modern LLM.
> **Prerequisites**: [01 · What Is Machine Learning](01_What_Is_Machine_Learning.md).
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Here's the simple version.*

There isn't just *one* way for a computer to learn from examples — there are a few different *styles*, depending on what kind of examples you have. This note covers the four main styles. Here they are with everyday analogies:

- **Supervised learning** = learning with an **answer key**. You show the computer questions *and* their correct answers ("this photo = cat", "this photo = dog"). It learns to match. 🧒 *Like studying with flashcards that have the answer on the back.*
- **Unsupervised learning** = learning with **no answer key**. You just dump in data and ask the computer to *find patterns or groupings* on its own. 🧒 *Like sorting a pile of mixed Lego bricks into groups without being told the categories.*
- **Reinforcement learning** = learning by **trial and error with rewards**. The computer tries things, gets a "good!" or "bad!" signal, and adjusts. 🧒 *Like training a dog with treats, or getting better at a video game by playing it.*
- **Self-supervised learning** = a clever trick where the data **creates its own answer key**. For text: hide a word in a sentence and make the model guess it. The hidden word *is* the answer — no humans needed to label anything. 🧒 *Like fill-in-the-blank exercises that grade themselves.*

> 💡 **Why you should care:** A model like ChatGPT is built using *three of these in sequence* — first self-supervised (read the whole internet, fill in blanks), then supervised (humans show it good answers), then reinforcement (humans rate its answers to make it polite and helpful). Knowing these four styles lets you actually understand how every modern AI is made.

---

## 1. Why This Matters

When you read how GPT or Claude was built, you'll see phrases like *"pretrained with self-supervised learning, then fine-tuned with supervised learning, then aligned with reinforcement learning from human feedback (RLHF)."* That sentence is a tour through three different learning paradigms.

> 🔑 **A modern LLM is not made by one kind of learning — it's a pipeline that stacks self-supervised → supervised → reinforcement learning, each fixing what the previous one couldn't.**

Knowing these paradigms lets you understand *why* models behave the way they do — why they're knowledgeable (pretraining), why they follow instructions (supervised fine-tuning), and why they're polite and safe (RLHF).

---

## 2. The Core Concept

The paradigms differ by **what kind of feedback** the model gets while learning.

```mermaid
graph TD
    ML["Machine Learning"]
    ML --> S["Supervised<br/>learns from labeled examples"]
    ML --> U["Unsupervised<br/>finds structure in unlabeled data"]
    ML --> R["Reinforcement<br/>learns from rewards via trial & error"]
    ML --> SS["Self-Supervised<br/>creates its own labels from raw data"]
```

| Paradigm | Feedback signal | "Teacher" analogy |
|----------|----------------|-------------------|
| **Supervised** | Correct answers (labels) | A teacher grading every answer |
| **Unsupervised** | None — just the data | A student finding patterns alone |
| **Reinforcement** | Rewards / penalties | Training a dog with treats |
| **Self-supervised** | Labels derived from the data itself | A student quizzing themselves by hiding parts of a textbook |

---

## 3. How It Works (Each Paradigm in Detail)

### 3.1 Supervised Learning — Learning from Labeled Examples

You provide input-output pairs `(x, y)` and the model learns the mapping. This is the most common and well-understood paradigm.

```mermaid
graph LR
    A["Email text"] --> M["Model"]
    M --> B["spam / not-spam<br/>(compared to true label)"]
    B -->|adjust| M
```

Two sub-types:
- **Classification**: predict a category. (spam/not-spam, cat/dog/bird, sentiment positive/negative)
- **Regression**: predict a continuous number. (house price, temperature, stock value)

**Examples**: image classification, sentiment analysis, fraud detection, medical diagnosis.

⚠️ The bottleneck: **labeled data is expensive.** Someone has to label thousands/millions of examples by hand. This is why supervised learning alone couldn't scale to "learn all of language."

### 3.2 Unsupervised Learning — Finding Structure Without Labels

You give the model *only* data (no answers) and ask it to find hidden structure.

- **Clustering**: group similar items. (customer segments, topic grouping) — e.g., k-means.
- **Dimensionality reduction**: compress data while keeping its essence. (PCA, t-SNE, UMAP — used to *visualize* embeddings!)
- **Anomaly detection**: find the odd ones out. (network intrusion, defective products)

```mermaid
graph TD
    D["Unlabeled customer data"] --> C["Clustering algorithm"]
    C --> G1["Cluster 1:<br/>budget shoppers"]
    C --> G2["Cluster 2:<br/>premium buyers"]
    C --> G3["Cluster 3:<br/>occasional visitors"]
```

🔑 You'll meet unsupervised ideas again in **embeddings** (vectors naturally cluster by meaning) and in **vector database visualization**.

### 3.3 Reinforcement Learning (RL) — Learning by Trial, Error, and Reward

An **agent** takes **actions** in an **environment**, receives **rewards** or penalties, and learns a **policy** (strategy) that maximizes long-term reward. No labeled "correct action" — only feedback on how good the outcome was.

```mermaid
graph LR
    Agent -->|action| Env["Environment"]
    Env -->|reward + new state| Agent
```

**Examples**: game-playing AI (AlphaGo, Atari), robotics, recommendation optimization, and — crucially — **RLHF** for aligning LLMs.

🔑 **RLHF (Reinforcement Learning from Human Feedback)** is how raw LLMs become helpful assistants: humans rank model outputs, a "reward model" learns those preferences, and RL nudges the LLM toward responses humans prefer. This is what makes ChatGPT *pleasant* rather than just *knowledgeable*.

### 3.4 Self-Supervised Learning — The Trick That Made LLMs Possible

Here's the genius move. Labeled data is scarce, but **raw text is nearly infinite** (the whole internet). Self-supervised learning creates labels *automatically* from the data itself.

For language models, the task is **next-token prediction**: hide the next word and ask the model to predict it. The "label" is just the actual next word — which is *already there in the text*. No human labeling required!

```
Input:  "The capital of France is ___"
Label:  "Paris"   ← derived for free from the original sentence
```

```mermaid
graph LR
    T["Raw internet text<br/>(no labels needed)"] --> Mask["Hide the next token"]
    Mask --> Pred["Model predicts it"]
    Pred --> Compare["Compare to actual token<br/>(cross-entropy loss)"]
    Compare -->|adjust billions of params| Pred
```

🔑 **Self-supervised learning is why LLMs can be trained on trillions of words without anyone labeling them.** By predicting the next token billions of times, the model is forced to learn grammar, facts, reasoning patterns, and world knowledge — all as a side effect of getting good at "guess the next word."

---

## 4. Putting It Together: How an LLM Is Actually Built

```mermaid
graph TD
    A["1. PRETRAINING<br/>Self-supervised<br/>Predict next token on trillions of words<br/>→ raw knowledge & language ability"]
    A --> B["2. SUPERVISED FINE-TUNING (SFT)<br/>Supervised<br/>Train on curated instruction→response pairs<br/>→ learns to follow instructions"]
    B --> C["3. RLHF / DPO<br/>Reinforcement<br/>Optimize toward human preferences<br/>→ becomes helpful, harmless, honest"]
    C --> D["✅ Aligned assistant<br/>(ChatGPT, Claude)"]
```

| Stage | Paradigm | What it adds |
|-------|----------|-------------|
| **Pretraining** | Self-supervised | Knowledge, grammar, reasoning (a "base model") |
| **Supervised fine-tuning** | Supervised | Instruction-following ("answer questions, don't just continue text") |
| **RLHF / DPO** | Reinforcement | Helpfulness, safety, tone, refusing harmful requests |

🔑 **A "base model" (pretraining only) is knowledgeable but unruly — it just continues text. The SFT + RLHF stages turn it into the polite, helpful assistant you interact with.** This is why "base" and "instruct/chat" versions of the same model behave so differently.

---

## 5. Code Example

A minimal demonstration of **self-supervised label creation** — turning raw text into next-token training pairs, exactly like LLM pretraining (conceptually):

```python
def make_self_supervised_pairs(text: str, window: int = 3):
    """Turn raw text into (context -> next word) pairs. No human labels!"""
    words = text.split()
    pairs = []
    for i in range(len(words) - 1):
        start = max(0, i - window + 1)
        context = " ".join(words[start:i + 1])
        next_word = words[i + 1]              # the 'label' comes free from the text
        pairs.append((context, next_word))
    return pairs

text = "the capital of France is Paris"
for context, target in make_self_supervised_pairs(text):
    print(f"context: {context!r:35}  -> predict: {target!r}")
```

Output:
```
context: 'the'                                -> predict: 'capital'
context: 'the capital'                        -> predict: 'of'
context: 'the capital of'                      -> predict: 'France'
context: 'capital of France'                   -> predict: 'is'
context: 'of France is'                        -> predict: 'Paris'
```

> 💡 Every one of these pairs is a free training example. A real LLM does this over *trillions* of words. The model that gets good at this task ends up "knowing" that the capital of France is Paris — not because anyone told it, but because it had to predict it correctly millions of times.

---

## 6. Common Pitfalls

- ⚠️ **Calling everything "supervised."** LLM pretraining is *self*-supervised, not supervised. The distinction matters: self-supervised needs no human labels, which is the whole reason LLMs scale.
- ⚠️ **Confusing the RL "agent" with an "AI agent."** In RL, "agent" means the learner. In GenAI, "AI agent" (Module 08) means an LLM that uses tools in a loop. Same word, different meanings.
- ⚠️ **Thinking RLHF adds knowledge.** It mostly shapes *behavior* (tone, safety, format). The knowledge comes from pretraining. RLHF can't teach the model new facts effectively.
- ⚠️ **Assuming unsupervised = useless for LLMs.** Clustering and dimensionality reduction are everywhere in *analyzing* embeddings and building retrieval systems.

---

## 7. When to Use / When NOT to Use

| Paradigm | Reach for it when... |
|----------|---------------------|
| **Supervised** | You have labeled data and a clear prediction target (classify tickets, score leads) |
| **Unsupervised** | You want to explore/segment data with no labels (cluster users, detect anomalies) |
| **Reinforcement** | You're optimizing sequential decisions with a reward signal (rare for app developers) |
| **Self-supervised** | You're (pre)training large models on unlabeled data (mostly model providers) |

As an app developer, you'll *consume* the output of all four (via an LLM API) far more than you'll implement them. But you'll occasionally do supervised classification and unsupervised clustering yourself.

---

## 8. Exercises

🧪 **Exercise 1 (classification).** Label each as supervised, unsupervised, reinforcement, or self-supervised: (a) predicting house prices from features, (b) grouping news articles by topic with no labels, (c) a robot learning to walk via rewards, (d) predicting masked words in Wikipedia.

🧪 **Exercise 2 (conceptual).** Explain in two sentences why self-supervised learning was the key unlock for LLMs, where supervised learning alone failed.

🧪 **Exercise 3 (coding).** Extend `make_self_supervised_pairs` to also create "fill in the blank" (masked) pairs, where the hidden word is in the *middle* of the context (like BERT's masked language modeling).

🧪 **Exercise 4 (scenario).** You have 50 million unlabeled support chat logs and want to discover the top 10 recurring customer issues. Which paradigm and which technique do you use?

🧪 **Exercise 5 (reasoning).** A "base model" and its "chat" version share the same pretrained knowledge but behave very differently. Using the three-stage pipeline, explain what the chat version went through that the base model didn't.

---

## 9. Resources

- 🔗 **Google ML Crash Course — "Framing" & "Types of ML problems"** — free, concise.
- 🔗 **OpenAI — "Aligning language models to follow instructions" (InstructGPT blog)** — the clearest explanation of SFT + RLHF. *Free.*
- 🔗 **Hugging Face — "RLHF: Reinforcement Learning from Human Feedback"** blog post — visual and approachable. *Free.*
- 🔗 **DeepLearning.AI — "Reinforcement Learning from Human Feedback"** short course. *Free.*

---

➡️ **Next:** [03 · Training & Evaluation Pipeline](03_Training_Evaluation_Pipeline.md) — overfitting, the train/test split, and the metrics that tell you if a model is actually good.
