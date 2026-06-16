# 03 · Training & Evaluation Pipeline

> **Goal**: Understand the train/validation/test split, overfitting vs underfitting, regularization, and the evaluation metrics that tell you whether a model is genuinely good — knowledge that directly transfers to evaluating LLM and RAG systems.
> **Prerequisites**: [01 · What Is Machine Learning](01_What_Is_Machine_Learning.md), [02 · Types of Learning](02_Types_Of_Learning.md).
> **Time**: ~50 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

Imagine a student who **memorized** every answer in the practice exam but never actually understood the subject. They'll ace that exact practice test — and then *fail* the real exam, because the questions are slightly different. This is the **single biggest trap in machine learning**, and it has a name: **overfitting** (memorizing instead of truly learning).

To avoid being fooled by a "memorizer," we use a simple, powerful trick: **we hide some of the data from the model during training, then test it on that hidden data.** If it does well on questions it has *never seen*, we know it genuinely learned the pattern. That ability — doing well on new, unseen data — is called **generalization**, and it's the *only* thing that matters.

> 🧒 **Everyday analogy:** A driving instructor doesn't let you practice on the *exact* route of your driving test. They make you drive *new* routes, because they want to know you can actually *drive* — not just that you memorized one path. Splitting data into "practice" and "final exam" sets does the same job.

The key terms in this note, in plain words:

- **Training set** = the practice material the model learns from.
- **Validation/Test set** = the "final exam" of unseen questions, to check real understanding.
- **Overfitting** = memorizing the practice answers (great on practice, bad in reality).
- **Underfitting** = the opposite — the model is too simple and didn't even learn the practice material well.
- **Metrics** (accuracy, precision, recall) = different ways of scoring "how good is it, really?"

These exact ideas come back later when we measure whether a [RAG](../07_RAG/01_RAG_Architecture.md) system or an LLM is actually any good.

---

## 1. Why This Matters

A model that scores 100% on the data it was trained on can still be **completely useless** in the real world. Why? Because it might have *memorized* the answers instead of *learning the pattern*. This is the single most important concept in practical ML: **generalization**.

> 🔑 **The whole game of ML is generalization: performing well on data you've *never seen*, not the data you trained on.**

Even as someone who mostly *uses* pretrained LLMs, this matters enormously:
- When you **fine-tune**, overfitting is the #1 thing that ruins your model.
- When you **evaluate** a RAG system or a prompt, you need to measure it on a *held-out* test set, or you're fooling yourself.
- When a vendor claims "99% accuracy," you need to know which metric, on which data, to call BS.

---

## 2. The Core Concept

### 2.1 The Train / Validation / Test Split

You **never** evaluate a model on the same data it learned from — that's like giving students the exam answers during study, then being shocked they "ace" it. Instead, split your data into three parts:

```mermaid
graph LR
    D["All your data (100%)"] --> Tr["Training set ~70%<br/>model learns from this"]
    D --> V["Validation set ~15%<br/>tune settings on this"]
    D --> Te["Test set ~15%<br/>final, one-time evaluation"]
```

| Set | Used for | Rule |
|-----|----------|------|
| **Training** | Adjusting model parameters (the actual learning) | The model sees this constantly |
| **Validation** | Tuning hyperparameters (learning rate, model size, prompt) and catching overfitting | Checked often during development |
| **Test** | Final, unbiased estimate of real-world performance | Touch it **once**, at the very end |

⚠️ **The cardinal sin: "data leakage"** — letting test data influence training (even indirectly, via repeated tuning). If you tune against your test set, it's no longer an honest measure. Treat the test set like a sealed envelope.

### 2.2 Overfitting vs Underfitting

```mermaid
graph TD
    subgraph "Underfitting (too simple)"
    A["Model can't even capture<br/>the training pattern<br/>→ bad on train AND test"]
    end
    subgraph "Good fit"
    B["Captures the real pattern<br/>→ good on train AND test ✅"]
    end
    subgraph "Overfitting (too complex)"
    C["Memorizes training noise<br/>→ great on train, BAD on test"]
    end
```

A picture worth memorizing — fitting a curve to data points:

```
UNDERFIT          GOOD FIT          OVERFIT
   .  .              .  .              .  .
  ___________       __/\__/\_        _/\  /\_/\
 (too straight)    (captures        (wiggles through
                    the trend)        every point)
```

| | Training error | Test error | Diagnosis |
|--|---------------|-----------|-----------|
| **Underfitting** | High | High | Model too simple / not trained enough |
| **Good fit** | Low | Low | 🎯 What you want |
| **Overfitting** | Very low | High | Model memorized; doesn't generalize |

🔑 **The telltale sign of overfitting: a big gap between training performance and test/validation performance.** Train accuracy 99%, test accuracy 65%? Classic overfit.

### 2.3 The Bias-Variance Tradeoff

- **Bias** = error from overly simplistic assumptions (→ underfitting). High bias = model is "stubborn," ignores the data's nuance.
- **Variance** = error from being too sensitive to the training data (→ overfitting). High variance = model "panics" at every data point.

You're always balancing the two. More model capacity → less bias, more variance. The sweet spot minimizes *total* error on unseen data.

---

## 3. How It Works (Fighting Overfitting: Regularization)

**Regularization** = any technique that discourages the model from memorizing, pushing it toward simpler, more general solutions.

```mermaid
graph TD
    O["Overfitting risk"] --> R1["More data<br/>(best fix if available)"]
    O --> R2["L1/L2 regularization<br/>(penalize large weights)"]
    O --> R3["Dropout<br/>(randomly disable neurons)"]
    O --> R4["Early stopping<br/>(stop before memorizing)"]
    O --> R5["Data augmentation<br/>(create varied examples)"]
```

| Technique | How it works | Mental model |
|-----------|-------------|--------------|
| **More data** | Harder to memorize a bigger, more varied dataset | Can't memorize the whole internet |
| **L1 / L2 regularization** | Add a penalty for large parameter values to the loss | "Keep it simple" tax |
| **Dropout** | Randomly switch off neurons during training | Forces redundancy; no single neuron can "cheat" |
| **Early stopping** | Stop training when validation loss stops improving | Quit while you're ahead |
| **Data augmentation** | Create variations (flip/crop images, paraphrase text) | More effective examples for free |

🔑 **Early stopping is the most intuitive: watch the validation loss. While it's dropping, keep training. The moment it starts *rising* (even as training loss keeps dropping), stop — you've begun memorizing.**

```
loss
 |  \  training loss (keeps dropping)
 |   \____________
 |    validation loss
 |   /‾‾‾\___
 |  /       ‾‾‾\___  ← STOP HERE (validation starts rising)
 +-------------------------> epochs
        ↑ best model
```

---

## 4. Evaluation Metrics (How "Good" Is Measured)

"Accuracy" is often the *wrong* metric. Here's the toolkit.

### 4.1 The Confusion Matrix (Classification)

For a yes/no classifier:

```
                  Predicted Positive   Predicted Negative
Actual Positive     True Positive (TP)   False Negative (FN)
Actual Negative     False Positive (FP)  True Negative (TN)
```

From this we get:

| Metric | Formula | Answers the question | Care when... |
|--------|---------|---------------------|--------------|
| **Accuracy** | (TP+TN) / all | "What fraction did I get right?" | Classes are balanced |
| **Precision** | TP / (TP+FP) | "When I say positive, how often am I right?" | False positives are costly (spam filter flagging real email) |
| **Recall** | TP / (TP+FN) | "Of all real positives, how many did I catch?" | False negatives are costly (missing a disease, fraud) |
| **F1 score** | 2·(P·R)/(P+R) | "Balance of precision and recall" | You need both |

⚠️ **The accuracy trap**: if 99% of transactions are legitimate, a model that says "everything is fine" achieves **99% accuracy** while catching **zero fraud**. Accuracy is meaningless here — use precision/recall.

🔑 **Precision vs recall is a tradeoff.** A spam filter tuned for high precision rarely flags good email but lets some spam through. Tuned for high recall, it catches all spam but occasionally flags real email. You choose based on which error hurts more.

### 4.2 Regression Metrics

- **MAE (Mean Absolute Error)**: average absolute difference. Easy to interpret (same units as target).
- **MSE / RMSE**: squared error — punishes big mistakes more. RMSE is in the original units.
- **R² (R-squared)**: fraction of variance explained (1.0 = perfect, 0 = no better than guessing the mean).

### 4.3 Connecting to LLMs and RAG

These ideas transfer directly:
- **LLM benchmarks** report accuracy on test sets the model didn't train on (MMLU, HumanEval).
- **RAG evaluation** (Module 07) uses precision/recall of *retrieved documents* and faithfulness metrics.
- **Overfitting in fine-tuning**: train on 50 examples too long → the model parrots them and loses general ability (a form of memorization).

---

## 5. Code Example

```python
import numpy as np

def evaluate_classifier(y_true, y_pred):
    """Compute confusion matrix metrics for binary classification (1=positive)."""
    tp = np.sum((y_pred == 1) & (y_true == 1))
    fp = np.sum((y_pred == 1) & (y_true == 0))
    fn = np.sum((y_pred == 0) & (y_true == 1))
    tn = np.sum((y_pred == 0) & (y_true == 0))

    accuracy  = (tp + tn) / len(y_true)
    precision = tp / (tp + fp) if (tp + fp) else 0.0
    recall    = tp / (tp + fn) if (tp + fn) else 0.0
    f1        = 2 * precision * recall / (precision + recall) if (precision + recall) else 0.0
    return dict(accuracy=accuracy, precision=precision, recall=recall, f1=f1)

# A fraud detector on imbalanced data: 95 legit (0), 5 fraud (1)
y_true = np.array([0]*95 + [1]*5)

# "Lazy" model: predicts everything legit -> 95% accuracy but USELESS
lazy = np.array([0]*100)
print("Lazy model: ", evaluate_classifier(y_true, lazy))
# accuracy=0.95 but recall=0.0  -> catches no fraud!

# A real model: catches 4/5 fraud, 2 false alarms
real = np.array([0]*93 + [1]*2 + [1]*4 + [0]*1)
print("Real model: ", evaluate_classifier(y_true, real))
```

> 💡 The "lazy" model's 95% accuracy looks great until you see recall = 0. **This is why you must look past accuracy.** Always ask: what's the base rate, and which metric reflects the real cost?

---

## 6. Common Pitfalls

- ⚠️ **Evaluating on training data.** Always hold out a test set. Training performance is meaningless for predicting real-world behavior.
- ⚠️ **Data leakage.** Information from the test set sneaking into training (e.g., normalizing using stats computed over all data). Inflates scores; collapses in production.
- ⚠️ **Relying on accuracy for imbalanced data.** Use precision, recall, F1, or AUC instead.
- ⚠️ **Tuning on the test set.** Use the *validation* set for tuning; reserve the test set for one final check.
- ⚠️ **Overfitting during fine-tuning.** Too many epochs on too little data → the model memorizes your examples and degrades elsewhere. Watch validation loss; stop early.
- ⚠️ **No held-out eval for prompts/RAG.** "It worked on the 3 examples I tried" is not evaluation. Build a real test set of 50-200 cases.

---

## 7. When to Use / When NOT to Use

| This knowledge is essential when... | Less critical when... |
|------------------------------------|-----------------------|
| Fine-tuning any model | Single one-off prompt with no quality bar |
| Building an eval suite for your LLM feature | — |
| Evaluating a RAG pipeline's retrieval quality | — |
| Choosing between two models/prompts rigorously | — |
| Reading and trusting (or distrusting) benchmark claims | — |

---

## 8. Exercises

🧪 **Exercise 1 (conceptual).** Your fine-tuned model gets 98% on training data and 71% on validation data. What's happening, and name two fixes.

🧪 **Exercise 2 (metrics).** A disease test has TP=40, FP=10, FN=5, TN=945. Compute accuracy, precision, and recall. For a *disease screening*, which metric matters most and why?

🧪 **Exercise 3 (coding).** Extend `evaluate_classifier` to also return **specificity** (TN / (TN+FP)) and explain when you'd care about it.

🧪 **Exercise 4 (scenario).** You're building a content-moderation classifier. Flagging safe content as harmful annoys users; missing harmful content is dangerous. Do you optimize for precision or recall? Justify.

🧪 **Exercise 5 (reasoning).** Explain why "early stopping" works as regularization. What signal tells you exactly when to stop?

---

## 9. Resources

- 🔗 **Google ML Crash Course — "Classification," "Generalization," "Overfitting"** — free, with interactive widgets.
- 🔗 **StatQuest with Josh Starmer (YouTube)** — "Bias and Variance," "ROC and AUC," confusion matrix — wonderfully clear. *Free.*
- 🔗 **scikit-learn docs — Model evaluation** — the practical reference for metrics in Python. *Free.*
- 🔗 **"Evaluating ML Models" by Alice Zheng** (O'Reilly short report) — concise and practical.

---

➡️ **Next:** [04 · Neural Networks from Scratch](04_Neural_Networks_From_Scratch.md) — open the black box: perceptrons, layers, activations, and how backprop ties it together.
