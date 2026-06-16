# 05 · Tokenization

> **Goal**: Understand how raw text is split into tokens (the units LLMs actually process), how subword algorithms like BPE work, and why token counts directly control your latency, context limits, and bill.
> **Prerequisites**: [Text Representation Evolution](01_Text_Representation_Evolution.md).
> **Time**: ~40 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Here's the simple version.*

An LLM doesn't read text the way you do — letter by letter or even word by word. It chops text into chunks called **tokens**, and a token is usually a word or a *piece* of a word. For example, "tokenization" might be split into "token" + "ization".

> 🧒 **Everyday analogy:** Think of LEGO. You don't manufacture every object as one solid piece — you build everything from a set of standard bricks. Tokens are the LEGO bricks of language: a fixed set of pieces the model snaps together to read and write *any* text, including words it has never seen.

Why should a beginner care about this seemingly technical detail? Because **tokens are literally what you pay for and what gets measured**:

- 💰 **Cost:** AI APIs charge you *per token*, not per word. More tokens = bigger bill.
- 📏 **Limits:** A model's "context window" (how much it can read at once, e.g. "128k") is measured in tokens.
- 🤔 **Quirks:** Ever heard that AI struggles to count the letters in "strawberry"? That's because it sees the chunks "straw" + "berry", not the individual letters!

**Rough rule of thumb:** 1 token ≈ 4 characters ≈ ¾ of a word. So 100 tokens ≈ 75 English words. This note shows you how to count tokens and estimate costs — a genuinely practical, money-saving skill.

---

## 1. Why This Matters

LLMs don't see words or characters — they see **tokens**. Every prompt you send and every response you get is measured, billed, and length-limited in tokens. Misunderstanding tokenization leads to surprise bills, truncated context, and confusing model behavior.

> 🔑 **A token is a chunk of text — often a word, a word-piece, or a few characters. Roughly: 1 token ≈ 4 characters ≈ ¾ of a word in English. "100 tokens ≈ 75 words."**

Practically, tokenization explains: why your API costs scale with text length, why context windows are sized in tokens (e.g., "128k context"), why the model struggles to spell or reverse words, and why non-English text often costs more.

---

## 2. The Core Concept

The model needs text as numbers. Tokenization is the bridge:

```mermaid
graph LR
    A["'Tokenization is fun!'"] --> B["Tokenizer"]
    B --> C["['Token', 'ization', ' is', ' fun', '!']"]
    C --> D["[15496, 1634, 318, 1257, 0]<br/>(token IDs)"]
    D --> E["Embedding lookup → vectors → model"]
```

Each token maps to an integer ID, which indexes into the model's [embedding](../03_Embeddings_And_Representations/01_What_Are_Embeddings.md) table. The set of all possible tokens is the **vocabulary** (typically 30k–200k tokens).

### Why not just use words or characters?

| Approach | Problem |
|----------|---------|
| **Whole words** | Vocabulary explodes (millions of words + typos + new terms); can't handle unseen words |
| **Single characters** | Sequences become extremely long; model wastes capacity learning to spell |
| **Subwords (BPE)** ✅ | Sweet spot: common words = 1 token, rare words split into pieces, *nothing* is unseen |

🔑 **Subword tokenization is the winning compromise: frequent words stay whole, rare words break into reusable pieces, and any string can be represented.**

---

## 3. How It Works

### 3.1 Byte-Pair Encoding (BPE) — the dominant algorithm

BPE *learns* its vocabulary from data by greedily merging the most frequent adjacent pairs:

```mermaid
graph TD
    A["Start: every character is a token<br/>l-o-w, l-o-w-e-r, n-e-w-e-s-t"] --> B["Count adjacent pairs;<br/>merge most frequent: 'e'+'s' → 'es'"]
    B --> C["Repeat: 'es'+'t' → 'est'"]
    C --> D["Repeat thousands of times"]
    D --> E["Final vocab: mix of chars,<br/>word-pieces, and whole words"]
```

After training, common words like " the" become single tokens, while a rare word like "antidisestablishmentarianism" splits into several subword pieces. Crucially, **out-of-vocabulary words don't exist** — worst case, a string falls back to individual bytes.

### 3.2 The main families

| Algorithm | Used by | Notes |
|-----------|---------|-------|
| **BPE** | GPT-2/3/4, Llama, most | Merge frequent pairs |
| **WordPiece** | BERT | Similar, likelihood-based merges |
| **SentencePiece / Unigram** | T5, Llama, multilingual | Language-agnostic, treats text as raw bytes (good for non-spaced languages) |

### 3.3 Things that surprise people

- **Leading spaces matter**: " cat" and "cat" are often *different* tokens. Spacing affects token counts.
- **Capitalization matters**: "Hello" and "hello" may tokenize differently.
- **Numbers fragment**: "12345" might split into "123" + "45" — part of why LLMs are shaky at arithmetic.
- **Non-English costs more**: languages underrepresented in training (or with non-Latin scripts) often need more tokens per word, increasing cost and using up context faster.
- **Code has its own patterns**: indentation, brackets, and common keywords tokenize efficiently in code-trained models.

🔑 **The "model can't count the r's in strawberry" meme exists *because* of tokenization — the model sees " straw" + "berry", not individual letters.**

---

## 4. The Math Behind It (Token Economics)

Cost and limits are linear in tokens:

$$\text{API cost} = \frac{\text{input tokens}}{1{,}000{,}000}\times P_{in} \;+\; \frac{\text{output tokens}}{1{,}000{,}000}\times P_{out}$$

where $P_{in}, P_{out}$ are per-million-token prices (output usually costs 2–5× more than input).

**Context window** = max(input + output) tokens the model can handle at once (e.g., 128,000). Exceed it → the request fails or text is truncated.

📐 **Rule-of-thumb conversions** (English): 1 token ≈ 4 chars ≈ 0.75 words; 1,000 tokens ≈ 750 words ≈ 1.5 pages. Always *measure* for production — don't guess.

---

## 5. Code Example

Use OpenAI's `tiktoken` to see real tokenization and count tokens (which is how you'd estimate cost before sending):

```python
# pip install tiktoken
import tiktoken

enc = tiktoken.get_encoding("cl100k_base")   # used by GPT-4 family

text = "Tokenization is fun! 🚀 strawberry"
token_ids = enc.encode(text)
tokens = [enc.decode([tid]) for tid in token_ids]

print(f"Text: {text!r}")
print(f"Token count: {len(token_ids)}")
print(f"Token IDs: {token_ids}")
print(f"Tokens:    {tokens}")
# Notice: 'strawberry' splits into pieces; the emoji takes several tokens;
# leading spaces are attached to words.

# --- Estimate cost before calling the API ---
def estimate_cost(prompt, max_output_tokens, price_in, price_out, model="cl100k_base"):
    enc = tiktoken.get_encoding(model)
    in_tokens = len(enc.encode(prompt))
    cost = (in_tokens / 1_000_000) * price_in + (max_output_tokens / 1_000_000) * price_out
    return in_tokens, cost

tokens_in, cost = estimate_cost(
    prompt="Summarize the theory of relativity." * 50,
    max_output_tokens=500,
    price_in=2.50,    # $ per 1M input tokens (example)
    price_out=10.00,  # $ per 1M output tokens (example)
)
print(f"\nInput tokens: {tokens_in}, estimated cost: ${cost:.5f}")
```

> 💡 **Always count tokens, never characters or words, when reasoning about cost and limits.** For Anthropic/others, use their respective tokenizers or token-counting endpoints — token counts differ slightly between model families.

---

## 6. Common Pitfalls

- ⚠️ **Estimating cost by word count.** Tokens ≠ words. Code, emojis, JSON, and non-English text break the "0.75 words" rule. Measure with the actual tokenizer.
- ⚠️ **Assuming all models tokenize identically.** GPT, Claude, and Llama use different tokenizers — the same text has different token counts on each.
- ⚠️ **Forgetting output tokens count too.** Both input *and* generated output consume the context window and the bill. Long responses can dominate cost.
- ⚠️ **Stuffing the whole context window "because it fits."** More tokens = higher cost, higher latency, and sometimes *worse* answers ("lost in the middle"). Send only what's needed.
- ⚠️ **Expecting character-level reasoning.** Spelling, counting letters, and reversing strings are hard *because* the model sees subword tokens, not characters.

---

## 7. When to Use / When NOT to Use

This is foundational knowledge you'll apply constantly:

| Matters a lot when... | Matters less when... |
|-----------------------|----------------------|
| Estimating/optimizing API cost | One-off experiments |
| Fitting documents into context (RAG chunking) | — |
| Comparing models across providers | — |
| Debugging "input too long" errors | — |
| Designing prompts and [chunking](../07_RAG/03_Chunking_Strategies.md) | — |

---

## 8. Exercises

🧪 **Exercise 1 (hands-on).** Run the `tiktoken` example. Tokenize "strawberry", "Strawberry", and " strawberry". Note how counts/IDs differ and explain why.

🧪 **Exercise 2 (estimation).** Without code, estimate the tokens in a 600-word email. Then verify with `tiktoken`. How close was your rule-of-thumb guess?

🧪 **Exercise 3 (cost).** Given $2.50/1M input and $10/1M output tokens, compute the cost of a request with 4,000 input tokens and 800 output tokens.

🧪 **Exercise 4 (reasoning).** Explain to a non-technical colleague why the model "can't count the letters in a word" using the tokenization concept.

🧪 **Exercise 5 (investigation).** Tokenize the same sentence in English and in another language (or as code). Compare token counts and explain the cost implication.

---

## 9. Resources

- 🔗 **OpenAI Tokenizer playground** ([platform.openai.com/tokenizer](https://platform.openai.com/tokenizer)) — paste text, see tokens live. *Free.*
- 🔗 **`tiktoken` GitHub repo** — the official fast tokenizer with examples. *Free.*
- 🔗 **Hugging Face — "Summary of the tokenizers"** (NLP course chapter) — BPE vs WordPiece vs Unigram explained clearly. *Free.*
- 🔗 **Andrej Karpathy — "Let's build the GPT Tokenizer"** (YouTube) — builds BPE from scratch; the definitive deep dive. *Free.*

---

➡️ **Next:** [06 · Decoding & Generation](06_Decoding_And_Generation.md) — how the model turns probabilities into actual text, and how temperature/top-p control creativity.
