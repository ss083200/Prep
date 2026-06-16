# 03 · Data Preparation

> **Goal**: Learn the part of fine-tuning that actually decides success: the **data**. You'll learn the standard dataset formats (chat/instruction JSONL), why **quality beats quantity**, how to build, clean, and split a dataset, how to generate **synthetic data** safely, and the failure modes (leakage, imbalance, garbage-in-garbage-out) that quietly ruin fine-tunes.
> **Prerequisites**: [When to Fine-Tune](01_When_To_Fine_Tune.md), [Fine-Tuning Methods](02_Fine_Tuning_Methods.md), [Training a Model](../01_ML_Fundamentals/03_Training_A_Model.md).
> **Time**: ~40 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

A fine-tuned model is a mirror of its training data. If you show it 500 perfect examples of the behavior you want, it learns that behavior. If you show it 5,000 sloppy, inconsistent examples, it learns to be sloppy and inconsistent — confidently. The method (LoRA, QLoRA) is the easy, well-trodden part; **assembling clean, consistent, representative examples is the hard part and the part that determines whether your fine-tune works.** Most failed fine-tunes are data failures, not method failures.

> 🧒 **Everyday analogy — teaching by showing examples.**
> If you teach someone to write business emails by showing 50 excellent ones, they'll write excellent ones. Show them a pile that mixes great emails, typos, and a few rude ones, and they'll imitate the *average* — including the typos and rudeness. The model copies exactly what you show it, so what you show it must be exactly what you want.

> 💡 **Punchline:** Fine-tuning data is (input → ideal output) pairs, usually in **JSONL** (chat or instruction format). **Quality, consistency, and coverage beat raw volume** — 500 great examples routinely outperform 5,000 mediocre ones. Garbage in, garbage out, but *amplified*.

---

## 1. Why This Matters

- 🪞 **The model imitates the data exactly** — including its inconsistencies, biases, and errors. Data quality *is* model quality.
- 📉 **Most fine-tune failures are data failures.** Wrong format, leaked test data, imbalanced classes, or inconsistent style produce disappointing or misleading results.
- 💎 **Quality > quantity is real and counterintuitive.** Research (e.g., LIMA) shows ~1,000 carefully curated examples can outperform tens of thousands of noisy ones.
- 🏭 **Data is the bottleneck, so it's where to invest.** Time spent curating/cleaning pays off more than tweaking hyperparameters.

> 🔑 **You are not "training a model," you are *curating a demonstration*.** Treat every example as a thing the model will copy.

---

## 2. The Core Concept — Dataset Formats

Fine-tuning data is a list of **examples**, each an input and the ideal output, stored one JSON object per line (**JSONL**). Two common shapes:

**Chat format** (matches how chat models are used — most common today):
```jsonl
{"messages": [{"role": "system", "content": "You are a terse SQL assistant."}, {"role": "user", "content": "users older than 30"}, {"role": "assistant", "content": "SELECT * FROM users WHERE age > 30;"}]}
{"messages": [{"role": "user", "content": "count orders per customer"}, {"role": "assistant", "content": "SELECT customer_id, COUNT(*) FROM orders GROUP BY customer_id;"}]}
```

**Instruction format** (instruction / optional input / output):
```jsonl
{"instruction": "Convert to SQL.", "input": "users older than 30", "output": "SELECT * FROM users WHERE age > 30;"}
```

| Element | Role in training |
|---------|------------------|
| **system** | the persona/rules the model should internalize |
| **user / instruction+input** | the prompt the model will see at inference |
| **assistant / output** | the **target** — the model learns to produce this |

The model is trained to predict the **assistant/output** tokens given the rest. So that field must be *exactly* the quality and format you want at inference time.

> 💡 **Match the format to how you'll *use* the model.** If you'll call a chat model, train in chat format with the *same* system prompt you'll deploy.

---

## 3. How It Works — Building a Quality Dataset

```mermaid
graph LR
    A[Collect raw examples] --> B[Clean & normalize]
    B --> C[Ensure consistency<br/>format, style, labels]
    C --> D[Check coverage & balance]
    D --> E[Split: train / val / test]
    E --> F[Validate format<br/>+ sanity-read samples]
```

Principles that matter most:
- **Consistency.** Every output should follow the *same* format and style conventions. Inconsistent targets teach the model to be inconsistent. (Pick a convention and enforce it across all examples.)
- **Quality over quantity.** Hundreds of excellent, hand-checked examples > thousands of noisy ones. Remove anything you wouldn't be proud to ship.
- **Coverage & balance.** Include the variety of inputs you'll see in production (edge cases, formats, difficulties). For classification, balance classes (or the model over-predicts the majority).
- **Representativeness.** Training inputs should look like real inputs. A mismatch (train on clean text, deploy on messy user text) tanks performance.
- **Right amount.** Rough starting points: simple style/format tasks ~50–100; moderate tasks ~hundreds–1,000; complex tasks a few thousand. More only helps if quality holds.

> 🔑 **Consistency + coverage + quality, in that priority.** A small, clean, representative set beats a big, noisy one almost every time.

---

## 4. The Mechanism — Splitting & Synthetic Data

### 4.1 Train / Validation / Test splits
Split your data so you can measure honestly ([Note 04](04_Evaluation_After_FT.md)):

```text
TRAIN (~80%)  → model learns from these
VAL   (~10%)  → tune epochs/hyperparams, watch for overfitting
TEST  (~10%)  → final, untouched judge of quality
```

⚠️ **Data leakage is the silent killer:** if the same (or near-duplicate) example appears in both train and test, your test score is fake — the model just memorized it. **Deduplicate across splits** before trusting any number.

### 4.2 Synthetic data
When you lack enough real examples, generate them with a **stronger LLM** (e.g., use GPT‑4-class to produce examples to fine-tune a smaller model — a form of **distillation**):

```mermaid
graph LR
    S[Seed examples / spec] --> L[Strong LLM generates<br/>candidate examples]
    L --> F[Filter & verify<br/>dedup, correctness, format]
    F --> H[Human spot-check]
    H --> D[Training dataset]
```

- ✅ Fast, cheap way to bootstrap volume and cover edge cases.
- ⚠️ **Verify it** — synthetic data can be subtly wrong, repetitive, or low-diversity. Always filter, dedup, and human-spot-check.
- ⚠️ **Watch licensing/ToS** — some providers restrict using their outputs to train competing models. Check terms.
- ⚠️ **Avoid model-collapse vibes** — too much self-similar synthetic data narrows diversity; mix with real examples.

> 💡 **Synthetic data is a force multiplier, not a free lunch.** Generate broadly, then *filter aggressively* and verify — the filtering is where quality is preserved.

---

## 5. Code Example — Build, Validate, and Split a Dataset

```python
import json, random, hashlib

# --- 1. Your curated examples (chat format) ---
examples = [
    {"messages": [
        {"role": "system", "content": "You are a terse SQL assistant."},
        {"role": "user", "content": "users older than 30"},
        {"role": "assistant", "content": "SELECT * FROM users WHERE age > 30;"}]},
    # ... hundreds more, CONSISTENT in style/format ...
]

# --- 2. Validate format + basic quality ---
def is_valid(ex):
    msgs = ex.get("messages", [])
    if not msgs or msgs[-1]["role"] != "assistant":      # must end with the target
        return False
    if not msgs[-1]["content"].strip():                  # non-empty target
        return False
    return True

clean = [e for e in examples if is_valid(e)]

# --- 3. Deduplicate (prevents leakage & wasted capacity) ---
def fingerprint(ex):
    text = json.dumps(ex["messages"], sort_keys=True)
    return hashlib.md5(text.encode()).hexdigest()

seen, deduped = set(), []
for e in clean:
    fp = fingerprint(e)
    if fp not in seen:
        seen.add(fp); deduped.append(e)

# --- 4. Shuffle and split 80/10/10 (dedup already prevents cross-split leakage) ---
random.seed(42); random.shuffle(deduped)
n = len(deduped); a, b = int(0.8 * n), int(0.9 * n)
train, val, test = deduped[:a], deduped[a:b], deduped[b:]

# --- 5. Write JSONL files ---
for name, rows in [("train", train), ("val", val), ("test", test)]:
    with open(f"{name}.jsonl", "w") as f:
        for r in rows:
            f.write(json.dumps(r) + "\n")

print(f"{len(train)} train / {len(val)} val / {len(test)} test (from {n} unique)")
# Now sanity-READ a few lines of train.jsonl by hand — your eyes catch what code misses.
```

> 💡 The non-negotiables shown here: **validate format**, **deduplicate** (so test scores are honest), **split with a fixed seed** (reproducible), and **hand-read samples** (automation misses subtle quality issues).

---

## 6. Common Pitfalls

- ⚠️ **Inconsistent outputs.** Mixed formats/styles in the target field teach the model to be inconsistent. Enforce one convention everywhere.
- ⚠️ **Data leakage.** Duplicates across train/test inflate your scores into fiction. Dedup across splits before evaluating.
- ⚠️ **Quantity over quality.** Dumping in noisy data hurts. Curate ruthlessly; cut anything you wouldn't ship.
- ⚠️ **Unrepresentative data.** Training on clean inputs but deploying on messy real ones fails. Make training inputs look like production.
- ⚠️ **Class imbalance.** For classification, a skewed dataset makes the model over-predict the majority class. Balance or weight.
- ⚠️ **Unverified synthetic data.** LLM-generated examples can be wrong/repetitive. Filter, dedup, and human-check; mix with real data.
- ⚠️ **No held-out test set.** Without an untouched test split you can't trust [evaluation](04_Evaluation_After_FT.md). Reserve it and never train on it.
- ⚠️ **Ignoring the system prompt.** Train with the *same* system prompt you'll deploy, or behavior will shift at inference.

---

## 7. When to Use / When NOT to Use (Data Strategy)

| Situation | Data approach |
|-----------|---------------|
| Have real labeled examples | curate, clean, dedup, split — **prefer real** |
| Too few real examples | **synthetic** to bootstrap, then filter + mix with real |
| Classification | balance classes; cover edge cases |
| Style/format task | small (~50–few hundred) but *perfectly consistent* set |
| Distilling a big model | generate from the strong model, verify, train the small one |

**Don't proceed to training when:** ❌ data is inconsistent in format/style; ❌ you haven't deduplicated; ❌ there's no held-out test set; ❌ training inputs don't resemble production; ❌ you haven't hand-read a sample for quality.

> 🔑 **Spend your fine-tuning effort budget on data, not hyperparameters.** A clean, consistent, representative, deduplicated dataset is 80% of a successful fine-tune.

---

## 8. Exercises 🧪

1. **Format a dataset.** Take 20 examples of a task you care about and write them as chat-format JSONL with a consistent system prompt and output style.
2. **Find inconsistencies.** Deliberately add 5 inconsistently-formatted outputs to your set. Write a check that flags them.
3. **Dedup & split.** Run the §5 script on your data. Verify no example appears in two splits.
4. **Synthesize.** Use a strong LLM to generate 50 new examples from a spec + a few seeds. Filter out the wrong/duplicate ones — how many survived?
5. **Quality vs quantity.** Conceptually design two datasets for the same task: 200 hand-curated vs 2,000 noisy. Predict which fine-tunes better and justify with this note's principles.

---

## 9. Resources 🔗

- 🔗 [OpenAI — Fine-tuning data preparation](https://platform.openai.com/docs/guides/fine-tuning) (free) — required JSONL formats, examples.
- 🔗 [LIMA: Less Is More for Alignment (Zhou et al., 2023)](https://arxiv.org/abs/2305.11206) (free) — ~1,000 quality examples beat huge noisy sets.
- 🔗 [Hugging Face — Datasets docs](https://huggingface.co/docs/datasets) (free) — loading, cleaning, splitting data.
- 🔗 [Self-Instruct (Wang et al., 2022)](https://arxiv.org/abs/2212.10560) (free) — generating synthetic instruction data.

---

➡️ **Next:** [04 · Evaluation After Fine-Tuning](04_Evaluation_After_FT.md) — how to know if your fine-tune actually helped: held-out benchmarks, catastrophic forgetting, regression testing, and A/B testing.
