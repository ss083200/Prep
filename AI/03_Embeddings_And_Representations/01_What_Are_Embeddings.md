# 01 · What Are Embeddings

> **Goal**: Build a rock-solid mental model of what an embedding *is*, why "meaning becomes geometry," and how to actually create, compare, and reason about embedding vectors in code. This is the single most important concept for backend GenAI work (search, recommendations, RAG).
> **Prerequisites**: [Linear Algebra for AI](../00_Math_Foundations/01_Linear_Algebra_For_AI.md) (vectors, dot product, cosine similarity), [Text Representation Evolution](../02_NLP_And_Language_Models/01_Text_Representation_Evolution.md).
> **Time**: ~55 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

An **embedding** is just a **list of numbers** (a *vector*) that represents the *meaning* of something — a word, a sentence, an image, a product — in a way that a computer can compare.

The whole trick is this: **things that mean similar stuff get number-lists that are close together; things that mean different stuff get number-lists that are far apart.**

> 🧒 **Everyday analogy — the map of a city.**
> Imagine every restaurant in a city placed on a map. Pizza places cluster in one neighborhood, sushi places in another, dessert shops in a third. You didn't *tell* the map "these are similar" — but because similar restaurants ended up near each other, you can answer "find me something *like* this place" just by looking at **who's nearby**.
> An embedding does exactly this, except the "map" has hundreds or thousands of dimensions instead of two, and the "restaurants" are pieces of text or images.

So an embedding model is a machine that reads some text and outputs a point on a giant invisible map — positioned so that **distance = difference in meaning**.

Why backend engineers care: once meaning is a *location*, "find similar documents," "search by what I mean (not exact keywords)," and "retrieve relevant context for an LLM" all become the same simple operation: **find the nearest points.** That operation powers semantic search, recommendations, and [RAG](../07_RAG/01_RAG_Architecture.md).

> 💡 If you remember one sentence from this whole module: **"An embedding turns meaning into a location, so comparing meaning becomes measuring distance."**

---

## 1. Why This Matters

Keyword search breaks the moment people use different words for the same idea. A user searches *"how do I reset my password"*; your document says *"steps to recover account credentials."* Zero keywords overlap — keyword search returns nothing useful.

Embeddings fix this. Both phrases map to nearby points because they *mean* the same thing. This is the foundation of:

- 🔍 **Semantic search** — search by meaning, not exact words.
- 🧠 **RAG** — fetch the right context to feed an LLM (the killer backend use case).
- 🎯 **Recommendations** — "users who liked X also liked Y."
- 🗂️ **Clustering / deduplication** — group similar tickets, find near-duplicate docs.
- 🚦 **Classification & routing** — is this message spam? which department handles it?

> 🔑 **Every one of these reduces to the same primitive: embed things into vectors, then measure which vectors are close.** Learn this once, reuse it everywhere.

---

## 2. The Core Concept

An **embedding** is a function that maps an object into a fixed-length vector in a high-dimensional space, such that **semantic similarity corresponds to geometric closeness**.

$$
\text{embed}: \text{object} \longrightarrow \mathbb{R}^d
$$

- $d$ is the **dimensionality** (e.g., 384, 768, 1536, 3072). Every object becomes a list of exactly $d$ numbers.
- The space is often called the **latent space**, **embedding space**, or **vector space**.
- Directions and distances in this space carry meaning — not the raw numbers themselves.

```mermaid
graph LR
    A["'king'"] -->|embed| AV["[0.21, -0.7, 0.4, ...]"]
    B["'queen'"] -->|embed| BV["[0.19, -0.6, 0.5, ...]"]
    C["'banana'"] -->|embed| CV["[-0.8, 0.3, -0.1, ...]"]
    AV -.near.- BV
    AV -.far.- CV
```

> ⚠️ **You never read the numbers by hand.** No single dimension means "royalty" or "fruit." Meaning is distributed across *all* dimensions and only emerges through *comparisons* between vectors. This is called a **distributed representation**.

### The famous example: meaning has structure

The classic Word2Vec result showed embeddings capture *relationships* as directions:

$$
\text{vec}(\text{king}) - \text{vec}(\text{man}) + \text{vec}(\text{woman}) \approx \text{vec}(\text{queen})
$$

The "male → female" relationship is a consistent *direction* in the space. Same for "country → capital" (Paris − France + Italy ≈ Rome). This is the geometric proof that the space encodes meaning, not just spelling.

---

## 3. How It Works

### 3.1 Where do the numbers come from?

You do **not** design embeddings by hand. A neural network *learns* them by being trained on a task where understanding meaning helps. Two dominant recipes:

1. **Self-supervised pretraining** (how Word2Vec, BERT, modern embedders learn): predict missing/next words from context. To predict well, the model is *forced* to place words used in similar contexts near each other. Meaning falls out as a side effect. (See [How LLMs Are Built](../02_NLP_And_Language_Models/04_How_LLMs_Are_Built.md).)
2. **Contrastive learning** (how most modern *sentence/text* embedders learn): show the model pairs that *should* be close (a question and its answer) and pairs that *should* be far (random unrelated text). Train it to pull positives together and push negatives apart. (Detailed in [02 · Text Embedding Models](02_Text_Embedding_Models.md).)

```mermaid
graph TD
    T["Training signal<br/>(predict context / match pairs)"] --> M["Neural network<br/>adjusts weights"]
    M --> S["Embedding space organizes itself:<br/>similar meaning → nearby points"]
```

### 3.2 Word embeddings vs. sentence/document embeddings

| Type | Unit embedded | Example models | Note |
|------|---------------|----------------|------|
| **Word (static)** | single word, one fixed vector | Word2Vec, GloVe, fastText | "bank" has ONE vector regardless of context |
| **Contextual (token)** | word *in context* | BERT, GPT hidden states | "bank" differs in "river bank" vs "bank loan" |
| **Sentence/Document** | whole sentence/passage | sentence-transformers, OpenAI `text-embedding-3` | one vector per chunk — **what you use for search/RAG** |

> 🔑 **For backend GenAI work you almost always want sentence/document embeddings** — one vector per chunk of text — because you're comparing *passages*, not individual words. Module 03 from here on focuses on these.

### 3.3 From contextual tokens to one sentence vector (pooling)

A transformer outputs one vector *per token*. To get a single vector for the whole sentence, you **pool** them:

- **Mean pooling** — average all token vectors (most common, robust).
- **[CLS] pooling** — use the special first-token vector (BERT-style).
- **Last-token pooling** — use the final token's vector (common for decoder-based embedders like LLM2Vec, GTE-Qwen).

```python
import numpy as np

def mean_pool(token_vectors, attention_mask):
    """token_vectors: (seq_len, d); attention_mask: (seq_len,) of 0/1."""
    mask = attention_mask[:, None]                 # (seq_len, 1)
    summed = (token_vectors * mask).sum(axis=0)    # ignore padding
    counts = np.clip(mask.sum(axis=0), 1e-9, None) # avoid divide-by-zero
    return summed / counts                         # (d,)
```

---

## 4. The Math Behind It — Measuring Similarity

Once everything is a vector, "are these similar?" becomes a distance/angle question. Three measures dominate.

### 4.1 Cosine similarity (the default for text)

Measures the **angle** between two vectors, ignoring their length:

$$
\cos(\mathbf{a}, \mathbf{b}) = \frac{\mathbf{a} \cdot \mathbf{b}}{\lVert \mathbf{a} \rVert \, \lVert \mathbf{b} \rVert}
= \frac{\sum_i a_i b_i}{\sqrt{\sum_i a_i^2}\,\sqrt{\sum_i b_i^2}}
$$

- Range: $[-1, 1]$. **1 = identical direction (very similar)**, 0 = unrelated (orthogonal), −1 = opposite.
- **Why cosine and not raw distance?** Text vector *length* often reflects things like document length or word frequency — not meaning. The *direction* carries the meaning. Cosine throws away length and keeps direction.

### 4.2 Dot product

$$
\mathbf{a} \cdot \mathbf{b} = \sum_i a_i b_i
$$

If vectors are **normalized** (length 1), dot product **equals** cosine similarity. That's why a hugely common trick is: *normalize once, then just use dot product* (it's cheaper and is what vector databases optimize).

### 4.3 Euclidean (L2) distance

$$
\lVert \mathbf{a} - \mathbf{b} \rVert_2 = \sqrt{\sum_i (a_i - b_i)^2}
$$

Straight-line distance. For **normalized** vectors, L2 distance and cosine similarity rank results identically, so the choice often doesn't change *which* neighbors you get — only the score scale.

> 💡 **Rule of thumb:** For text embeddings, **normalize your vectors and use cosine / dot product.** Most embedding APIs already return normalized vectors — check the docs.

```python
import numpy as np

def cosine_similarity(a, b):
    a, b = np.asarray(a, float), np.asarray(b, float)
    return (a @ b) / (np.linalg.norm(a) * np.linalg.norm(b) + 1e-9)

def normalize(v):
    return v / (np.linalg.norm(v) + 1e-9)
```

---

## 5. Code Example — A Tiny Semantic Search Engine

This is the entire idea of RAG retrieval in ~20 lines. (Uses `sentence-transformers`; `pip install sentence-transformers`.)

```python
import numpy as np
from sentence_transformers import SentenceTransformer

# A small, fast, free, open-source embedding model (384 dims)
model = SentenceTransformer("all-MiniLM-L6-v2")

# Our "knowledge base" (in a real app: chunks of your docs)
docs = [
    "To reset your password, click 'Forgot password' on the login page.",
    "Our refund policy allows returns within 30 days of purchase.",
    "The mitochondria is the powerhouse of the cell.",
    "You can recover your account credentials via the account settings menu.",
]

# Embed all docs once (normalized so dot product == cosine similarity)
doc_vecs = model.encode(docs, normalize_embeddings=True)  # shape (4, 384)

def search(query, top_k=2):
    q = model.encode(query, normalize_embeddings=True)     # (384,)
    scores = doc_vecs @ q                                  # cosine sims, (4,)
    ranked = np.argsort(-scores)[:top_k]
    return [(docs[i], round(float(scores[i]), 3)) for i in ranked]

print(search("how do I change my login password?"))
# Notice: matches doc 0 AND doc 3 — even though doc 3 shares NO keywords
# with the query ("recover account credentials" ≈ "change login password").
```

> 🔑 **The magic moment:** the query *"change my login password"* retrieves *"recover your account credentials"* despite zero shared keywords. That's semantic search — impossible with keyword matching, trivial with embeddings.

---

## 6. Common Pitfalls

- ⚠️ **Comparing vectors from different models.** A vector from OpenAI's model and one from BGE live in *different spaces* — their similarity is meaningless. **Always embed queries and documents with the *same* model.**
- ⚠️ **Forgetting to normalize, then using dot product.** Unnormalized dot product is dominated by vector length, not meaning. Either normalize + dot product, or use cosine directly.
- ⚠️ **Assuming dimensions are interpretable.** No single number means "sentiment" or "topic." Don't try to read them.
- ⚠️ **Embedding too much text at once.** Models have a max input length (e.g., 512 tokens). Text beyond it is silently **truncated** — the tail is ignored. This is why [chunking](../07_RAG/03_Chunking_Strategies.md) matters.
- ⚠️ **Mismatched query/document framing.** Many models (e.g., E5, BGE) expect prefixes like `"query: ..."` and `"passage: ..."`. Skipping them quietly hurts quality. Read the model card.
- ⚠️ **"Curse of dimensionality" intuition traps.** In high dimensions almost everything is roughly orthogonal; absolute cosine scores can look low (0.2–0.5) even for good matches. Judge by *relative ranking*, not absolute thresholds, unless you've calibrated.

---

## 7. When to Use / When NOT to Use

**Use embeddings when:**
- ✅ You need to match by *meaning* (semantic search, RAG, dedup, recommendations).
- ✅ Vocabulary varies (synonyms, paraphrases, typos, multiple languages).
- ✅ You need fuzzy "find similar" rather than exact lookup.

**Don't reach for embeddings when:**
- ❌ You need **exact** matching (IDs, SKUs, exact error codes) — a hash map or keyword index is faster and exact.
- ❌ Structured filtering is the real need (price < $50, date range) — that's a database `WHERE` clause, not vector math. (Often you **combine** both → *hybrid search*.)
- ❌ The relationship you care about is purely lexical (e.g., regex on log lines).

> 💡 **Best practice in production:** combine **keyword (BM25)** + **embeddings** → *hybrid search*. Embeddings catch meaning; keywords catch exact terms (names, codes, rare jargon) that embeddings sometimes blur. More in [Vector Databases](../06_Vector_Databases/01_Vector_DB_Fundamentals.md) and [RAG](../07_RAG/04_Retrieval_Strategies.md).

---

## 8. Exercises 🧪

1. **Build the search engine.** Run the §5 example. Then add 6 of your own sentences (mix topics) and query it. Find one query where it succeeds and one where it surprisingly fails — write down *why*.
2. **Prove normalization matters.** Embed two sentences *without* normalization. Compare ranking by raw dot product vs. cosine similarity. Construct a case where one long and one short sentence flip order. (Hint: pad a sentence with repeated words.)
3. **Analogy hunt.** Using any word-embedding model (e.g., `gensim` GloVe), compute `vec("paris") - vec("france") + vec("japan")` and find the nearest word. Does it return `tokyo`? Try three analogies of your own.
4. **Dimensionality experiment.** Embed 100 random short sentences. Plot the histogram of pairwise cosine similarities. Notice how they cluster around a value > 0 (not 0). Explain why in one sentence (curse of dimensionality).
5. **Same model, please.** Deliberately embed your query with one model and your docs with another, then search. Observe the garbage results. This cements *why* the same-model rule exists.

---

## 9. Resources 🔗

- 🔗 [Illustrated Word2Vec — Jay Alammar](https://jalammar.github.io/illustrated-word2vec/) (free) — the best visual intuition for "meaning is geometry."
- 🔗 [sentence-transformers docs](https://www.sbert.net/) (free) — the practical library you'll use for text embeddings.
- 🔗 [TensorFlow Embedding Projector](https://projector.tensorflow.org/) (free, interactive) — *fly through* a real embedding space in 3D; see clusters form.
- 🔗 [Cohere LLM University — Text Embeddings](https://docs.cohere.com/docs/text-embeddings) (free) — clear, applied explanations.

---

➡️ **Next:** [02 · Text Embedding Models](02_Text_Embedding_Models.md) — which models to actually use (OpenAI, Cohere, BGE, sentence-transformers), how they're trained, and how to pick one with the MTEB benchmark.
