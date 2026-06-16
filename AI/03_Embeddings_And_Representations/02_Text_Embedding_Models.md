# 02 · Text Embedding Models

> **Goal**: Learn *which* embedding models exist, how they're trained (contrastive learning), how to choose one using the MTEB benchmark, the trade-offs between API and open-source models, and the practical knobs (dimensions, context length, prefixes, cost) that matter in production.
> **Prerequisites**: [What Are Embeddings](01_What_Are_Embeddings.md), [How LLMs Are Built](../02_NLP_And_Language_Models/04_How_LLMs_Are_Built.md).
> **Time**: ~50 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

In the last note you learned *what* an embedding is (a list of numbers representing meaning). This note is about the **machines that produce them** — the embedding models — and how to **pick the right one** for your project.

> 🧒 **Everyday analogy — choosing a camera.**
> Every camera turns a scene into a photo, but they differ: phone cameras are cheap and instant; pro cameras cost more but capture more detail; some are tiny, some are huge. You choose based on *budget, quality needed, and where it'll be used.*
> Embedding models are the same. They all turn text into vectors, but they differ in **quality, speed, size, cost, languages, and how long an input they accept.** Picking one is an engineering trade-off, not a search for "the best."

The good news: you don't guess. There's a public scoreboard called **MTEB** that ranks models on real tasks, so you can compare them like benchmark scores for laptops.

> 💡 **Punchline:** Start with a small free model to prototype, measure on *your* data, and only upgrade if you need to. "Best on the leaderboard" ≠ "best for you."

---

## 1. Why This Matters

The embedding model is the **foundation of your entire retrieval system**. If it produces poor vectors, no clever vector database or prompt can fix it — garbage in, garbage out. Choosing well affects:

- 🎯 **Retrieval quality** — do the right documents come back? (Directly determines RAG answer quality.)
- 💰 **Cost** — API models charge per token; at millions of docs this is real money.
- ⚡ **Latency & throughput** — local models add no network hop; big models are slow.
- 🔐 **Privacy** — can your data leave your servers? (API vs. self-hosted.)
- 📏 **Storage** — vector dimension × number of docs = your database size and RAM bill.

> 🔑 **The embedding model is a decision you live with for a long time** — re-embedding millions of documents to switch models is expensive. Choose deliberately.

---

## 2. The Core Concept — How Modern Text Embedders Are Trained

Word2Vec learned from "predict nearby words." Modern *sentence* embedders use **contrastive learning**, which directly optimizes the property we want: *similar texts close, dissimilar texts far.*

```mermaid
graph LR
    Q["Anchor:<br/>'how to reset password'"] 
    P["Positive:<br/>'steps to recover login'"]
    N["Negative:<br/>'history of the Roman empire'"]
    Q -->|pull together| P
    Q -->|push apart| N
```

You feed the model **triples**: an anchor, a *positive* (something that should be close), and one or more *negatives* (should be far). The training objective (often **InfoNCE / contrastive loss**) rewards the model for scoring the positive higher than all negatives:

$$
\mathcal{L} = -\log \frac{e^{\,\text{sim}(q, p^+)/\tau}}{e^{\,\text{sim}(q, p^+)/\tau} + \sum_j e^{\,\text{sim}(q, p^-_j)/\tau}}
$$

- $\text{sim}$ is usually cosine similarity; $\tau$ (temperature) sharpens/softens the distribution.
- The denominator includes negatives — often **in-batch negatives** (every *other* example in the batch is treated as a negative, which is free and effective).
- "**Hard negatives**" (plausible-looking wrong answers) make the model much sharper than random negatives.

> 💡 This is *why* good embedders need huge, high-quality pair datasets (question↔answer, title↔body, query↔passage). The data matters as much as the architecture.

---

## 3. How It Works — The Model Landscape (2025–2026)

Two broad families: **API (hosted)** and **open-source (self-hostable)**.

### 3.1 API / hosted models

| Model | Dims | Max tokens | Notes |
|-------|------|-----------|-------|
| **OpenAI `text-embedding-3-small`** | 1536 (resizable) | 8191 | Cheap, strong default. Supports dimension shortening. |
| **OpenAI `text-embedding-3-large`** | 3072 (resizable) | 8191 | Higher quality, pricier. |
| **Cohere `embed-v3`** | 1024 | 512 | Great multilingual; has a "search_query" vs "search_document" mode. |
| **Voyage `voyage-3`** | 1024 | 32k | Strong on retrieval / long context, code/finance variants. |
| **Google `gemini-embedding`** | up to 3072 | 2048+ | Solid multilingual. |

### 3.2 Open-source / self-hostable models

| Model | Dims | Notes |
|-------|------|-------|
| **`all-MiniLM-L6-v2`** | 384 | Tiny, fast, the classic free starter. Great for prototypes. |
| **BGE (`bge-base/large-en-v1.5`)** | 768 / 1024 | Strong English; needs query prefix `"Represent this sentence..."`. |
| **E5 (`e5-base/large-v2`)** | 768 / 1024 | Needs `"query: "` / `"passage: "` prefixes. |
| **GTE / `gte-large`** | 1024 | Strong general purpose. |
| **`nomic-embed-text-v1.5`** | 768 (Matryoshka) | Open data + weights, long context (8k). |
| **`jina-embeddings-v3`** | 1024 | Long context (8k), multilingual, task LoRAs. |

> 🔑 **Decoder-LLM embedders are rising.** Newer top performers (e.g., GTE-Qwen2, NV-Embed, LLM2Vec, gemini/`text-embedding`) are built from generative LLMs adapted for embeddings — they top MTEB but are large/slow. Use when quality is paramount and you can afford the compute.

### 3.3 Key feature: Matryoshka embeddings (dimension shortening)

Some models (OpenAI v3, Nomic, `mxbai`) are trained so that **the first $k$ dimensions are themselves a usable, smaller embedding**. You can truncate a 1536-dim vector to 256 dims and keep most of the quality — trading a little accuracy for big savings in storage and search speed.

```python
# OpenAI: ask for fewer dimensions directly
from openai import OpenAI
client = OpenAI()
v = client.embeddings.create(
    model="text-embedding-3-large",
    input="hello world",
    dimensions=256,          # Matryoshka: 3072 -> 256, still meaningful
).data[0].embedding
```

---

## 4. The Math/Method Behind Choosing — The MTEB Benchmark

You don't pick by vibes — you use **MTEB (Massive Text Embedding Benchmark)**: a public leaderboard scoring models across ~50+ datasets and 8 task types (retrieval, reranking, clustering, classification, semantic textual similarity, summarization, etc.), across many languages.

```mermaid
graph TD
    M["A model"] --> R["Retrieval (nDCG@10)"]
    M --> C["Clustering (v-measure)"]
    M --> S["STS (Spearman corr.)"]
    M --> CL["Classification (accuracy)"]
    R --> AVG["Averaged → leaderboard rank"]
    C --> AVG["Averaged → leaderboard rank"]
    S --> AVG["Averaged → leaderboard rank"]
    CL --> AVG["Averaged → leaderboard rank"]
```

> ⚠️ **Don't just grab #1.** The leaderboard average hides what matters for *you*. If you're building RAG, look specifically at the **Retrieval** column. Also weigh **model size, dimensions, max context, and license** — a model that's 2% better but 10× slower and 4× larger may be a bad trade.

**How to actually choose (practical recipe):**

1. Filter MTEB by your **language(s)** and your **task** (usually Retrieval for RAG).
2. Shortlist 2–3 that fit your constraints (size, license, max context, dims).
3. **Evaluate on YOUR data** with a small labeled set (see §8). The leaderboard is a starting point, *your* numbers are the decision.

---

## 5. Code Example — Embedding with Three Different Backends

```python
# --- Option A: Open-source, local, free (sentence-transformers) ---
from sentence_transformers import SentenceTransformer
model = SentenceTransformer("BAAI/bge-base-en-v1.5")

# BGE wants a prefix on the QUERY only:
def embed_query(q):     return model.encode("Represent this sentence for searching relevant passages: " + q,
                                             normalize_embeddings=True)
def embed_passage(p):   return model.encode(p, normalize_embeddings=True)

# --- Option B: OpenAI API ---
from openai import OpenAI
client = OpenAI()
def embed_openai(texts, dims=1536):
    resp = client.embeddings.create(model="text-embedding-3-small",
                                    input=texts, dimensions=dims)
    return [d.embedding for d in resp.data]

# --- Option C: Cohere API (note the input_type!) ---
import cohere
co = cohere.Client()
def embed_cohere(texts, kind):   # kind: "search_query" or "search_document"
    return co.embed(texts=texts, model="embed-english-v3.0",
                    input_type=kind).embeddings
```

> 🔑 **Notice the recurring theme:** most models distinguish **query** vs **document** at embed time (prefixes or an `input_type` flag). Using the wrong mode silently degrades retrieval. Always read the model card.

---

## 6. Common Pitfalls

- ⚠️ **Ignoring query/document asymmetry.** E5, BGE, Cohere, Voyage all treat queries and passages differently. Embed them the right way.
- ⚠️ **Exceeding max context length.** A model with 512-token limit silently truncates long passages — embed *chunks*, not whole documents. ([Chunking](../07_RAG/03_Chunking_Strategies.md).)
- ⚠️ **Switching models without re-embedding everything.** Old vectors are incompatible with a new model's space. Migrating = re-embed your whole corpus.
- ⚠️ **Choosing by leaderboard average, not your task/language.** A great English model may be poor in German or on your domain jargon.
- ⚠️ **Over-paying with dimensions.** 3072-dim vectors cost 2× the storage and RAM of 1536-dim for often <1% retrieval gain. Test smaller / Matryoshka-truncated dims.
- ⚠️ **Forgetting normalization consistency.** Normalize (or not) the *same way* for queries and documents, every time.

---

## 7. When to Use API vs. Open-Source

| Choose **API models** when... | Choose **open-source/self-hosted** when... |
|---|---|
| ✅ You want zero ops and top quality fast | ✅ Data must not leave your infrastructure (privacy/compliance) |
| ✅ Volume is modest (cost is fine) | ✅ High volume — per-token API cost would dominate |
| ✅ Small team, prototype speed matters | ✅ You need full control / offline / air-gapped |
| ✅ You want multilingual without hosting big models | ✅ You want to fine-tune the embedder on your domain |

> 💡 **Common pragmatic path:** prototype with `all-MiniLM-L6-v2` (free, instant) → validate the product → move to a stronger model (BGE-large self-hosted, or OpenAI/Voyage API) once you know retrieval quality is the bottleneck. Don't over-optimize the model before you have users.

---

## 8. Exercises 🧪

1. **Read the leaderboard.** Open MTEB, filter to **Retrieval** + English. Note the top open-source model under 1B params and its dimensions. Compare to OpenAI v3-small.
2. **Prefix matters.** Embed a query with BGE *with* and *without* its required prefix, and search a tiny corpus. Measure the ranking difference.
3. **Build a mini-eval.** Create 10 query→correct-doc pairs from your own domain. Embed with two models. Compute **Recall@3** (is the correct doc in the top 3?) for each. Pick the winner *on your data*.
4. **Matryoshka cost test.** Embed 1,000 sentences with OpenAI v3-large at 3072, 1024, and 256 dims. Measure storage size and Recall@3 on your mini-eval. Is the quality drop worth the savings?
5. **Latency check.** Time embedding 1,000 sentences locally (MiniLM) vs. via an API. Compute throughput (sentences/sec) and note the network overhead.

---

## 9. Resources 🔗

- 🔗 [MTEB Leaderboard (Hugging Face)](https://huggingface.co/spaces/mteb/leaderboard) (free) — the scoreboard you'll consult before every model choice.
- 🔗 [sentence-transformers — Pretrained Models](https://www.sbert.net/docs/pretrained_models.html) (free) — practical model list with sizes and use-cases.
- 🔗 [MTEB Paper (Muennighoff et al., 2022)](https://arxiv.org/abs/2210.07316) (free) — what the benchmark actually measures and why.
- 🔗 [Cohere — Embed Best Practices](https://docs.cohere.com/docs/embeddings) (free) — query/document modes, multilingual tips.

---

➡️ **Next:** [03 · Similarity Search Algorithms](03_Similarity_Search_Algorithms.md) — once you have millions of vectors, how do you find the nearest ones *fast*? Exact search vs. ANN (HNSW, IVF, PQ).
