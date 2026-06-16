# 01 · Text Representation Evolution

> **Goal**: Trace how we turned words into numbers — from naive bag-of-words to the contextual embeddings that power modern AI — and understand *why* each step was needed. This is the prehistory of LLMs.
> **Prerequisites**: [Linear Algebra](../00_Math_Foundations/01_Linear_Algebra_For_AI.md), [Neural Networks](../01_ML_Fundamentals/04_Neural_Networks_From_Scratch.md).
> **Time**: ~50 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

Computers can only crunch **numbers**, but language is made of **words**. So before any AI can "understand" text, we have to turn words into numbers. That sounds simple, but doing it *well* — in a way that captures **meaning** — took scientists about 60 years. This note tells that story, from clumsy early attempts to the brilliant modern method.

The journey, in plain words:

1. **Counting words** (earliest idea): just tally which words appear. 🧒 *Like describing a book by counting how many times each word shows up.* Problem: "The movie was good, not bad" and "The movie was bad, not good" get nearly identical counts — order and meaning are lost.
2. **Word2Vec / embeddings** (the breakthrough): give each word a list of numbers (a **vector**) arranged so that *similar-meaning words get similar numbers*. 🧒 *Now "king" and "queen" sit near each other in number-space, and you can even do "king − man + woman ≈ queen".* This is where meaning finally enters the numbers.
3. **Contextual embeddings** (today): the same word gets *different* numbers depending on the sentence around it. 🧒 *"river bank" vs "money bank" — same word "bank", but now the numbers reflect which one you mean.*

> 💡 **Why care?** Those number-lists (embeddings) are the foundation of semantic search, recommendations, and [RAG](../07_RAG/01_RAG_Architecture.md) — the most important backend AI skill you'll learn later. This note is the "prehistory" that makes all of it click.

If you remember the [Linear Algebra note](../00_Math_Foundations/01_Linear_Algebra_For_AI.md) ("meaning becomes geometry"), this is where that idea was actually invented.

---

## 1. Why This Matters

Computers do math on numbers, not words. So the very first problem in NLP is: **how do you turn "the cat sat" into numbers a model can process?** The answer to this question evolved over 60 years, and each leap forward unlocked new capabilities. Modern embeddings (the foundation of search, RAG, and LLMs) are the latest chapter.

> 🔑 **The grand arc: from counting words (ignoring meaning and order) → to learning that "meaning is geometry" (similar words get similar vectors) → to context-aware representations where the same word gets different vectors depending on its sentence.**

Understanding this evolution makes embeddings (next module) feel obvious, and explains *why* semantic search works where keyword search fails.

---

## 2. The Core Concept

The central challenge: a good text representation should capture **meaning** and **relationships**, not just spelling. We want "car" and "automobile" to be close, and "bank" (river) vs "bank" (money) to be distinguishable.

```mermaid
graph LR
    A["1️⃣ One-hot<br/>(every word isolated)"] --> B["2️⃣ Bag-of-Words<br/>(count words)"]
    B --> C["3️⃣ TF-IDF<br/>(weight by importance)"]
    C --> D["4️⃣ Word2Vec/GloVe<br/>(meaning = geometry)"]
    D --> E["5️⃣ Contextual<br/>(ELMo, BERT, GPT)"]
```

---

## 3. How It Works (The Five Eras)

### 3.1 One-Hot Encoding — Every Word Is an Island

Give each word in the vocabulary its own dimension; mark it with a 1, everything else 0.

```
Vocabulary: [cat, dog, sat, ran]
"cat" = [1, 0, 0, 0]
"dog" = [0, 1, 0, 0]
```

⚠️ **Fatal flaws**: (1) vectors are gigantic and sparse (vocab of 50,000 → 50,000-dim vectors), and (2) **every word is equidistant from every other** — "cat" is exactly as "far" from "dog" as from "spreadsheet." No notion of meaning at all. The cosine similarity between any two different words is always 0.

### 3.2 Bag-of-Words (BoW) — Count the Words

Represent a *document* by how many times each word appears, ignoring order.

```
"the cat sat on the mat" → {the: 2, cat: 1, sat: 1, on: 1, mat: 1}
```

✅ Simple, works surprisingly well for topic classification and spam detection.
⚠️ **Loses word order entirely** ("dog bites man" == "man bites dog") and still treats words as unrelated symbols. "Great" and "excellent" share nothing.

### 3.3 TF-IDF — Weight by Importance

**Term Frequency–Inverse Document Frequency** improves BoW by down-weighting common words ("the", "is") and up-weighting distinctive ones.

$$\text{TF-IDF}(t, d) = \underbrace{\text{TF}(t, d)}_{\text{how often in this doc}} \times \underbrace{\log\frac{N}{\text{DF}(t)}}_{\text{how rare across all docs}}$$

- A word appearing in *every* document (like "the") gets ≈ 0 weight (not distinctive).
- A word appearing in *few* documents (like "thrombosis") gets high weight (very informative).

🔑 **TF-IDF is still the backbone of classic keyword search (and the "sparse" half of hybrid search in modern RAG — see [Retrieval & Reranking](../07_RAG/04_Retrieval_And_Reranking.md)). It's not dead — it's a teammate to embeddings.** Algorithms like BM25 are refined TF-IDF.

⚠️ Still no *semantic* understanding: "car" and "automobile" remain unrelated because they're different strings.

### 3.4 Word2Vec & GloVe — Meaning Becomes Geometry 🎉

The 2013 breakthrough (Mikolov et al.). The insight, paraphrasing linguist J.R. Firth:

> **"You shall know a word by the company it keeps."**

Train a small neural network to predict a word from its neighbors (or vice versa). After training, words used in similar contexts end up with similar vectors — **dense** vectors (e.g., 300 numbers) where *direction encodes meaning*.

```mermaid
graph TD
    subgraph "Learned vector space"
    K["king"] -.->|"− man + woman"| Q["queen"]
    P["Paris"] -.->|"− France + Italy"| R["Rome"]
    end
```

The famous result: `vector("king") − vector("man") + vector("woman") ≈ vector("queen")`. **Analogies became arithmetic.** This is the moment "embeddings" were born — and exactly the [cosine similarity geometry](../00_Math_Foundations/01_Linear_Algebra_For_AI.md) you learned.

⚠️ **One remaining flaw**: each word gets *one fixed* vector. "Bank" has a single vector blending river-bank and money-bank — it can't tell them apart based on context.

### 3.5 Contextual Embeddings — The Same Word, Different Vectors

ELMo (2018), then **BERT** and **GPT**, solved the "bank" problem. Instead of a fixed lookup table, a deep transformer reads the *whole sentence* and produces a vector for each word **conditioned on its context**.

```
"I sat by the river bank."    → "bank" vector ≈ near {river, water, shore}
"I deposited cash at the bank." → "bank" vector ≈ near {money, account, finance}
```

🔑 **Same word, different vectors, depending on context. This is what makes modern language understanding work — and it comes from the transformer's attention mechanism** (next two notes). Contextual embeddings are why an LLM "understands" that "it" refers to the right noun, or that "bank" means finance here.

---

## 4. The Math Behind It (Comparing Representations)

| Representation | Vector type | Captures meaning? | Captures context? | Dimensionality |
|----------------|-------------|-------------------|-------------------|----------------|
| One-hot | Sparse | ❌ | ❌ | = vocab size (huge) |
| Bag-of-Words | Sparse | ❌ | ❌ (no order) | = vocab size |
| TF-IDF | Sparse | ❌ (weighted counts) | ❌ | = vocab size |
| Word2Vec/GloVe | **Dense** | ✅ (static) | ❌ | ~100–300 |
| Contextual (BERT/GPT) | **Dense** | ✅ | ✅ | ~768–4096 |

**Sparse vs Dense** is a key vocabulary distinction:
- **Sparse** = mostly zeros, one dimension per vocabulary word, interpretable but no semantics.
- **Dense** = compact, every dimension is a learned "feature," semantically rich but not directly interpretable.

🔑 Modern systems often use **both**: dense embeddings for semantic similarity + sparse (BM25/TF-IDF) for exact keyword matching = **hybrid search**.

---

## 5. Code Example

See the evolution concretely with scikit-learn:

```python
from sklearn.feature_extraction.text import CountVectorizer, TfidfVectorizer

docs = [
    "the cat sat on the mat",
    "the dog ran in the park",
    "cats and dogs are great pets",
]

# --- Bag-of-Words: raw counts ---
bow = CountVectorizer()
X_bow = bow.fit_transform(docs)
print("BoW vocab:", bow.get_feature_names_out()[:8])
print("BoW doc 0:", X_bow.toarray()[0])     # counts, order lost

# --- TF-IDF: importance-weighted ---
tfidf = TfidfVectorizer()
X_tfidf = tfidf.fit_transform(docs)
print("TF-IDF doc 0:", X_tfidf.toarray()[0].round(2))  # 'the' down-weighted

# Notice: 'the' appears a lot but gets LOW tf-idf weight (common = uninformative)
```

For **dense semantic** embeddings (the modern way), a one-liner with sentence-transformers:

```python
# pip install sentence-transformers
from sentence_transformers import SentenceTransformer, util

model = SentenceTransformer("all-MiniLM-L6-v2")   # tiny, free, runs locally
emb = model.encode(["car", "automobile", "spreadsheet"])

print("car vs automobile:", util.cos_sim(emb[0], emb[1]).item())  # high ~0.7
print("car vs spreadsheet:", util.cos_sim(emb[0], emb[2]).item()) # low ~0.1
```

> 💡 BoW/TF-IDF would say "car" and "automobile" share *nothing* (different strings). Dense embeddings correctly place them close together. **That gap is the entire reason semantic search beats keyword search** — and why RAG uses embeddings.

---

## 6. Common Pitfalls

- ⚠️ **Thinking keyword search is obsolete.** BM25/TF-IDF still wins for exact matches (product codes, names, rare jargon). Best systems combine sparse + dense.
- ⚠️ **Using static Word2Vec where context matters.** For modern apps, use contextual embeddings (from transformer-based embedding models), not Word2Vec.
- ⚠️ **Comparing embeddings from different models.** A vector from Model A is meaningless in Model B's space. Pick one embedding model per index.
- ⚠️ **Ignoring preprocessing.** Lowercasing, stopword handling, and tokenization choices materially affect sparse representations (less so for modern dense models, which handle raw text).
- ⚠️ **Confusing "word embedding" with "sentence/document embedding."** Modern RAG embeds whole chunks of text into one vector, not individual words.

---

## 7. When to Use / When NOT to Use

| Representation | Use when... |
|----------------|-------------|
| **TF-IDF / BM25** | Exact keyword matching, small/interpretable systems, the sparse half of hybrid search |
| **Static embeddings (Word2Vec)** | Legacy systems, ultra-low-resource environments (rare today) |
| **Contextual embeddings** | Virtually all modern semantic search, RAG, classification, clustering |

---

## 8. Exercises

🧪 **Exercise 1 (conceptual).** Explain why one-hot encoding makes "cat" exactly as similar to "dog" as to "democracy." Why is that a problem?

🧪 **Exercise 2 (by hand).** In a corpus of 1000 documents, the word "the" appears in all 1000, and "quantum" appears in 5. Compute the IDF (`log(N/DF)`) for each. Which word does TF-IDF consider more informative?

🧪 **Exercise 3 (coding).** Using the TF-IDF code, add a 4th document and observe how the weights of existing words shift. Why does adding documents change IDF?

🧪 **Exercise 4 (coding).** With sentence-transformers, embed the word "bank" alone, then embed "river bank" and "savings bank." Are the contextual embeddings of the two sentences different? What does this demonstrate?

🧪 **Exercise 5 (reasoning).** Describe a real search scenario where pure semantic (dense) search would *fail* and keyword (sparse) search would succeed. (Hint: think product SKUs or error codes.)

---

## 9. Resources

- 🔗 **Jay Alammar — "The Illustrated Word2vec"** ([jalammar.github.io](https://jalammar.github.io/illustrated-word2vec/)) — the definitive visual explanation. *Free.*
- 🔗 **Stanford CS224n — "Word Vectors" lectures** (YouTube + notes) — rigorous and free.
- 🔗 **scikit-learn — Text feature extraction docs** — practical TF-IDF/BoW reference. *Free.*
- 🔗 **Google ML — "Text classification guide"** — BoW to embeddings in practice. *Free.*

---

➡️ **Next:** [02 · Sequence Models](02_Sequence_Models.md) — RNNs, LSTMs, and the birth of attention, leading directly into transformers.
