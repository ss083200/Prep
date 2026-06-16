# 06 · Decoding & Generation

> **Goal**: Understand how an LLM turns next-token probabilities into actual text — greedy, beam search, temperature, top-k, and top-p (nucleus) sampling — and how to control creativity vs determinism in practice.
> **Prerequisites**: [How LLMs Are Built](04_How_LLMs_Are_Built.md), [Probability & Statistics](../00_Math_Foundations/02_Probability_And_Statistics.md) (softmax, sampling).
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

When an LLM writes a sentence, it produces it **one word (token) at a time**. At each step it doesn't output a single word — it produces a *list of possible next words with a probability for each* ("'soon' 60%, 'tonight' 15%, 'later' 10%..."). **Decoding** is simply the rule for *which* word it actually picks from that list.

> 🧒 **Everyday analogy:** Imagine writing a story by repeatedly spinning a wheel of word-choices. If the wheel always lands on the single most likely word, your story is safe but boring and repetitive. If the wheel gives less-likely words a real chance, your story gets more creative — but also riskier (it might wander or make things up). Decoding settings control how that wheel behaves.

The knobs you'll actually use in every API call, in plain words:

- **Temperature** = the "creativity / randomness" dial. **Low** (near 0) = focused, predictable, repeatable — best for facts, code, extracting data. **High** (around 1+) = adventurous and creative — best for brainstorming and creative writing.
- **Top-p / Top-k** = how much of the "long tail" of unlikely words to even consider.
- **Max tokens** = a cap on how long the answer can get (protects your wallet and stops runaway output).

> 💡 **The single most useful takeaway:** For anything where you want *reliable, consistent* output (pulling data into JSON, code, classification) → set **temperature = 0**. For anything where you want *fresh, varied* output (ideas, copywriting) → turn temperature up. Knowing just this will instantly make your AI apps better.

---

## 1. Why This Matters

Every API call you'll ever make exposes knobs like `temperature`, `top_p`, and `max_tokens`. These control the **decoding strategy** — how the model picks each next token from its probability distribution. Getting them right is the difference between a reliable JSON extractor and a creative brainstorming partner.

> 🔑 **The model doesn't output text — it outputs a probability for every possible next token. "Decoding" is the algorithm that picks one token at a time, then feeds it back in to generate the next. Temperature and top-p are the dials that make output deterministic or creative.**

---

## 2. The Core Concept

Generation is **autoregressive**: produce one token, append it, repeat.

```mermaid
graph LR
    P["Prompt"] --> M1["Model"]
    M1 --> D1["Probabilities over vocab"]
    D1 --> S1["Pick token: 'The'"]
    S1 --> M2["Model (prompt + 'The')"]
    M2 --> D2["Probabilities"]
    D2 --> S2["Pick token: ' cat'"]
    S2 --> Loop["... repeat until stop ..."]
```

At each step the model gives a [softmax](../00_Math_Foundations/02_Probability_And_Statistics.md) distribution over the whole vocabulary. The decoding strategy decides *which* token to actually emit. This continues until a stop token, `max_tokens`, or a stop sequence.

---

## 3. How It Works (The Strategies)

### 3.1 Greedy decoding — always pick the most likely

Take the single highest-probability token every time.

- ✅ Fast, deterministic, reproducible.
- ❌ Repetitive, bland, can get stuck in loops ("I think I think I think..."). Locally optimal ≠ globally good.

### 3.2 Beam search — keep several candidate sequences

Track the top *k* partial sequences ("beams") and expand them, keeping the highest-probability *overall* sequences.

- ✅ Better for tasks with a "correct" answer (translation, summarization).
- ❌ Slow, can be generic/safe, rarely used for open-ended chat.

### 3.3 Temperature — flatten or sharpen the distribution

Temperature $T$ reshapes the probabilities *before* sampling (see the [softmax with temperature](../00_Math_Foundations/02_Probability_And_Statistics.md)):

```mermaid
graph TD
    A["Low T (→0): sharp distribution<br/>picks top token almost always<br/>= focused, deterministic"]
    B["T = 1.0: the model's natural distribution"]
    C["High T (>1): flattened distribution<br/>rare tokens get a chance<br/>= creative, random, riskier"]
```

- `temperature=0` → effectively greedy (deterministic). **Use for: extraction, classification, code, JSON.**
- `temperature=0.7` → balanced. **Use for: chat, general writing.**
- `temperature=1.2+` → wild and creative. **Use for: brainstorming, poetry, ideation.**

### 3.4 Top-k sampling — sample from the k best tokens

Keep only the top *k* most likely tokens, renormalize, sample. Caps weirdness while keeping variety. Drawback: fixed *k* is rigid — sometimes 5 tokens are all reasonable, sometimes only 1 is.

### 3.5 Top-p (nucleus) sampling — sample from the smallest set covering p% probability

Keep the smallest group of tokens whose cumulative probability reaches *p* (e.g., 0.9), then sample. **Adaptive**: when the model is confident, the set is tiny; when uncertain, it's larger.

🔑 **Top-p is the most popular modern default. `temperature=0.7, top_p=0.9` is a great general-purpose setting. For deterministic/structured tasks, set `temperature=0`.**

### 3.6 Repetition / frequency / presence penalties

Extra knobs that down-weight tokens already used, reducing loops and encouraging variety. Handy for long generations that otherwise repeat.

```mermaid
graph TD
    Logits["Raw model logits"] --> Temp["Apply temperature<br/>(sharpen/flatten)"]
    Temp --> Filter["Filter: top-k and/or top-p<br/>(remove the long tail)"]
    Filter --> Pen["Apply repetition penalties"]
    Pen --> Sample["Sample one token"]
```

---

## 4. The Math Behind It

**Softmax with temperature** turns logits $z_i$ into probabilities:

$$P(i) = \frac{e^{z_i / T}}{\sum_j e^{z_j / T}}$$

- As $T \to 0$, the largest logit dominates → greedy (one-hot).
- As $T \to \infty$, probabilities flatten toward uniform → maximum randomness.

**Top-p (nucleus)**: sort tokens by probability descending; keep the smallest prefix where $\sum P(i) \ge p$; renormalize that subset; sample.

📐 Temperature *reshapes* the distribution; top-k/top-p *truncate its tail*. They're complementary — temperature controls "how spread out," top-p controls "how much of the tail to allow."

---

## 5. Code Example

Implementing the decoding pipeline on a toy distribution, then the real API parameters:

```python
import numpy as np

def softmax_with_temp(logits, T=1.0):
    z = np.array(logits) / T
    e = np.exp(z - z.max())
    return e / e.sum()

def top_p_filter(probs, p=0.9):
    idx = np.argsort(probs)[::-1]                 # sort high → low
    cumulative = np.cumsum(probs[idx])
    keep = idx[cumulative <= p]
    if len(keep) == 0:                            # always keep at least the top token
        keep = idx[:1]
    mask = np.zeros_like(probs); mask[keep] = 1
    filtered = probs * mask
    return filtered / filtered.sum()              # renormalize

vocab = ["cat", "dog", "house", "quantum", "the"]
logits = [3.0, 2.5, 1.0, 0.2, 2.8]

for T in [0.2, 1.0, 1.5]:
    probs = softmax_with_temp(logits, T)
    print(f"T={T}: " + ", ".join(f"{w}={p:.2f}" for w, p in zip(vocab, probs)))
# Low T → 'cat' dominates; high T → flatter, 'quantum' gets a real chance.

probs = softmax_with_temp(logits, T=1.0)
nucleus = top_p_filter(probs, p=0.9)
choice = np.random.choice(vocab, p=nucleus)
print("Sampled (top-p=0.9):", choice)
```

**How these map to a real API call:**

```python
# Conceptual — see Module 05 for full API usage
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Write a tagline for a coffee shop."}],
    temperature=0.9,      # creative
    top_p=0.95,           # allow a healthy tail
    max_tokens=30,        # cap output length (cost & latency!)
    frequency_penalty=0.3 # discourage repetition
)

# For structured extraction, you'd instead use:
#   temperature=0   → deterministic, reliable, reproducible
```

> 💡 **Determinism rule of thumb:** for extraction, classification, function-calling, and JSON output → `temperature=0`. For creative or conversational output → `temperature` 0.7–1.0 with `top_p` ~0.9. Note even at `temperature=0`, outputs aren't *guaranteed* identical across runs due to hardware/infra nondeterminism.

---

## 6. Common Pitfalls

- ⚠️ **Using high temperature for structured output.** Want valid JSON or a precise extraction? `temperature=0`. High temperature invites malformed output.
- ⚠️ **Setting both temperature *and* top_p aggressively.** They interact; tune one primarily. A common safe combo is `temperature=0.7, top_p=0.9`. Don't crank both.
- ⚠️ **Forgetting `max_tokens`.** Unbounded generation can run long, spike cost and latency, or hit context limits. Always cap output.
- ⚠️ **Expecting `temperature=0` to be perfectly reproducible.** It's *near*-deterministic, not a cryptographic guarantee, due to backend nondeterminism.
- ⚠️ **Blaming the model for repetition.** Loops often come from greedy/low-temp decoding. Add a frequency/presence penalty or raise temperature slightly.
- ⚠️ **Thinking creativity = quality.** Higher temperature also raises hallucination and incoherence risk. Match the setting to the task.

---

## 7. When to Use / When NOT to Use

| Setting | Use for | Avoid for |
|---------|---------|-----------|
| `temperature=0` (greedy) | Extraction, classification, code, JSON, math | Brainstorming, creative writing |
| `temperature≈0.7, top_p≈0.9` | Chat, general writing, summaries | When you need byte-exact reproducibility |
| `temperature≥1.0` | Ideation, poetry, diverse options | Anything requiring accuracy/structure |
| Beam search | Translation, captioning | Open-ended chat (too generic/slow) |

---

## 8. Exercises

🧪 **Exercise 1 (hands-on).** Run the temperature loop. Describe how the probability spread changes from `T=0.2` to `T=1.5` and what that means for output variety.

🧪 **Exercise 2 (reasoning).** Explain the difference between top-k and top-p, and give a scenario where top-p adapts better than a fixed top-k.

🧪 **Exercise 3 (decision).** For each task pick a temperature and justify it: (a) extract dates from contracts, (b) generate 10 startup name ideas, (c) write a customer-support reply, (d) produce JSON for an API.

🧪 **Exercise 4 (debugging).** A model keeps repeating phrases in long outputs. Name two parameter changes that could reduce this.

🧪 **Exercise 5 (coding).** Modify `top_p_filter` to instead implement top-k (keep only the k highest-probability tokens). Test both on the toy distribution.

---

## 9. Resources

- 🔗 **Hugging Face — "How to generate text: decoding methods"** (blog) — the definitive, example-rich guide to greedy/beam/top-k/top-p. *Free.*
- 🔗 **OpenAI API reference — "Chat completions" parameters** — exact meaning of `temperature`, `top_p`, penalties. *Free.*
- 🔗 **"The Curious Case of Neural Text Degeneration"** (Holtzman et al.) — the paper that introduced nucleus (top-p) sampling. *Free on arXiv.*
- 🔗 **Anthropic docs — temperature & sampling guidance** — provider-specific best practices. *Free.*

---

🎉 **You've finished Module 02 — NLP & Language Models!** You now understand text representation, sequence models, the full transformer architecture, how LLMs are trained, tokenization, and decoding. **You understand what an LLM *is* and how it works end to end.**

➡️ **Next module:** [03 · Embeddings & Representations](../03_Embeddings_And_Representations/01_What_Are_Embeddings.md) — the foundation of semantic search and RAG.
