# 01 · Vector DB Fundamentals

> **Goal**: Understand what a vector database *is*, why it exists, and what's happening inside it — storage, the ANN index, metadata filtering, CRUD, and the architecture that lets you search billions of embeddings in milliseconds. This is the storage layer beneath every RAG system.
> **Prerequisites**: [What Are Embeddings](../03_Embeddings_And_Representations/01_What_Are_Embeddings.md), [Similarity Search Algorithms](../03_Embeddings_And_Representations/03_Similarity_Search_Algorithms.md).
> **Time**: ~50 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

You learned that text/images become **embeddings** (lists of numbers representing meaning), and that "find similar" means "find the nearest vectors." A **vector database** is a specialized storage system built to do exactly that — store millions/billions of these number-lists and find the closest ones to a query *fast*.

> 🧒 **Everyday analogy — a librarian who organizes by *meaning*, not the alphabet.**
> A normal database is like a library sorted by exact title — great if you know the precise name, useless if you ask "find me books *like* this one." A vector database is a librarian who has arranged every book by **what it's about**, so when you say "something similar to this," they instantly walk to the right shelf and hand you the closest matches. It does this using the [ANN indexes](../03_Embeddings_And_Representations/03_Similarity_Search_Algorithms.md) (HNSW/IVF) you already met.

A regular database (Postgres, MongoDB) answers *"find rows where status = 'paid'"* — **exact** matches. A vector database answers *"find the 5 documents most similar in meaning to this query"* — **fuzzy, semantic** matches. That's a fundamentally different operation, which is why a specialized tool exists.

> 💡 **Punchline:** A vector database = storage + a fast nearest-neighbor index + metadata filtering + CRUD, packaged as a production service. It's the "memory" that RAG and semantic search read from.

---

## 1. Why This Matters

Vector databases are the **storage backbone of [RAG](../07_RAG/01_RAG_Architecture.md)** — the #1 backend GenAI skill. Without one, you can't do semantic search at scale.

- 🔍 **Semantic search / RAG retrieval:** fetch the most relevant chunks to feed an LLM.
- ⚡ **Speed at scale:** millisecond search over millions–billions of vectors (a brute-force scan would take seconds).
- 🧩 **Filtered search:** "find similar docs *that belong to this user / are from 2025 / are public*" — combining meaning + metadata.
- 🔄 **Live data:** add/update/delete vectors as your data changes, with the index staying searchable.
- 🏗️ **Production concerns handled:** persistence, scaling, replication, concurrency — so you don't rebuild a FAISS index by hand.

> 🔑 **You *could* hand-roll search with FAISS + a pickle file, but a vector DB gives you CRUD, filtering, persistence, scaling, and reliability out of the box.** That's why they exist.

---

## 2. The Core Concept — What a Vector DB Stores

Each **record** in a vector database typically has three parts:

```text
┌────────────────────────────────────────────────────────┐
│  id:        "doc_42_chunk_3"        ← unique identifier  │
│  vector:    [0.21, -0.7, 0.4, ...]  ← the embedding      │
│  metadata:  {"user_id": 7,          ← filterable fields  │
│              "source": "manual.pdf",                     │
│              "date": "2025-11-02",                       │
│              "text": "To reset..."} ← often store the raw text too │
└────────────────────────────────────────────────────────┘
```

- **id** — to update/delete/reference the record.
- **vector** — the embedding you search over (from [Module 03](../03_Embeddings_And_Representations/02_Text_Embedding_Models.md)).
- **metadata** (a.k.a. payload) — structured fields for **filtering** and the **original text** to return to the LLM.

> 💡 **Store the source text in metadata.** Search returns vectors, but your LLM needs the *text*. Keeping `text` in the payload saves a second lookup to another database.

---

## 3. How It Works — The Architecture

A query flows through four cooperating parts:

```mermaid
graph TD
    Q[Query text] --> E["Embed - query vector"]
    E --> I[ANN index: find nearest vector ids]
    I --> F[Metadata filter: keep only allowed ids]
    F --> S[Storage: fetch vectors + payload]
    S --> R[Return top-k records with text + scores]
```

1. **Storage engine** — persists vectors + metadata to disk/memory; handles durability, replication, sharding.
2. **The ANN index** — the heart: usually **HNSW** (graph) or **IVF/PQ** (clustering+compression), exactly as in [Similarity Search Algorithms](../03_Embeddings_And_Representations/03_Similarity_Search_Algorithms.md). This is what makes search sublinear instead of scanning everything.
3. **Metadata filtering** — restricts results by structured fields (user, date, tags). Critical for multi-tenant apps (don't return other users' data!).
4. **API/query layer** — upsert, query, delete, often with hybrid search and namespaces/collections.

### The filtering challenge (pre- vs post-filtering)

Combining "nearest neighbor" with "where user_id = 7" is surprisingly tricky:

| Strategy | How | Problem |
|----------|-----|---------|
| **Post-filter** | ANN search first, then drop non-matching | may return < k results if matches are sparse |
| **Pre-filter** | filter first, then search only the subset | can be slow / break the ANN graph structure |
| **Single-stage (filtered ANN)** | index-aware filtering during traversal | best; what good vector DBs implement |

> ⚠️ **Filtering quality is a key differentiator between vector DBs.** Naive post-filtering can silently return too few results; well-engineered DBs (Qdrant, Weaviate, Pinecone) do filter-aware traversal. Test filtering on *your* data.

---

## 4. The Math/Mechanism Behind It (recap + what's new)

The core search is the similarity math from [Module 03](../03_Embeddings_And_Representations/01_What_Are_Embeddings.md): cosine / dot product / L2 over an ANN index. The vector DB adds **operational machinery** around it:

- **Distance metric** — you choose `cosine`, `dotproduct`, or `euclidean` at index creation. Must match how your embeddings were trained (usually cosine for text). ⚠️ Can't change it later without re-indexing.
- **Index params** — `M`/`efConstruction`/`efSearch` (HNSW) or `nlist`/`nprobe` (IVF) control the [recall/speed/memory triangle](../03_Embeddings_And_Representations/03_Similarity_Search_Algorithms.md). Most DBs expose these as tunables.
- **Sharding & replication** — split vectors across machines (scale) and copy them (availability) — the DB hides this behind one API.
- **Quantization** — many DBs offer scalar/product quantization to cut memory (trading a little recall), so billions of vectors fit affordably.

> 🔑 **A vector DB is essentially "an ANN library (FAISS-like) + a real database (storage, CRUD, filtering, scaling, auth)."** Understanding both halves tells you what knobs you have and where performance comes from.

---

## 5. Code Example — The Universal Vector DB Workflow

Almost every vector DB follows the same 4 steps. Here it is with **ChromaDB** (runs locally, zero setup — great for learning). `pip install chromadb`.

```python
import chromadb
client = chromadb.Client()                       # in-memory; or PersistentClient(path=...)

# 1) CREATE a collection (choose the distance metric)
col = client.create_collection("docs", metadata={"hnsw:space": "cosine"})

# 2) UPSERT records: ids + documents + metadata (Chroma embeds text for you here)
col.add(
    ids=["1", "2", "3"],
    documents=["How to reset your password", "Refund policy details",
               "The mitochondria is the powerhouse of the cell"],
    metadatas=[{"topic": "account"}, {"topic": "billing"}, {"topic": "science"}],
)

# 3) QUERY by meaning, optionally with a metadata filter
res = col.query(
    query_texts=["change my login credentials"],
    n_results=2,
    where={"topic": "account"},                  # metadata filter
)
print(res["documents"], res["distances"])

# 4) UPDATE / DELETE by id
col.update(ids=["1"], documents=["Steps to reset your account password"])
col.delete(ids=["3"])
```

> 💡 Pinecone, Weaviate, Qdrant, pgvector all mirror this **create → upsert → query(+filter) → update/delete** pattern. Learn it once; the rest is API dialects (next notes). In production you usually embed with your *own* chosen model and pass vectors explicitly, rather than letting the DB embed.

---

## 6. Common Pitfalls

- ⚠️ **Wrong distance metric.** Indexing cosine-style embeddings with L2 (or vice versa) without normalization gives bad results. Match the metric to your model.
- ⚠️ **Mixing embedding models.** All vectors in a collection must come from the *same* model (same space, same dimensions). Switching models = re-embed everything.
- ⚠️ **Ignoring metadata filtering for multi-tenancy.** Returning other users' vectors is a serious data leak. Always filter by tenant/user; test it.
- ⚠️ **Storing only vectors, not the text.** Then you can't give the LLM the content. Keep `text` in metadata (or a reliable id→text map).
- ⚠️ **Post-filter surprises.** Heavy filters + naive post-filtering can return fewer than `k` results. Verify your DB does filter-aware search.
- ⚠️ **Treating it like a SQL DB.** Vector search is *approximate* and *fuzzy* — don't expect exact, deterministic row matches.
- ⚠️ **Over-engineering early.** For a few thousand vectors, in-memory FAISS/Chroma or even pgvector is plenty. You don't need a distributed cluster on day one.

---

## 7. When to Use / When NOT to Use

**Use a vector database when:** ✅ building RAG or semantic search; ✅ you have many vectors (10k → billions) needing fast similarity search; ✅ you need filtered search, live updates, persistence, multi-tenancy.

**You may NOT need one when:**
- ❌ **< ~10k vectors** and a simple app — in-memory [FAISS](../03_Embeddings_And_Representations/03_Similarity_Search_Algorithms.md) or NumPy may be simpler.
- ❌ You already run Postgres and volumes are modest → **[pgvector](04_Pgvector_And_Postgres.md)** avoids a new system.
- ❌ The task is **exact** lookup/filtering (no semantics) → a regular database is the right tool.

> 💡 **Decision preview:** in-memory (FAISS/Chroma) for prototypes → pgvector if you're already on Postgres → dedicated vector DB (Pinecone/Qdrant/Weaviate/Milvus) at scale or for advanced features. Full matrix in [Choosing a Vector DB](06_Choosing_A_Vector_DB.md).

---

## 8. Exercises 🧪

1. **Universal workflow.** Run the §5 Chroma example. Add 10 of your own documents with metadata, then query by meaning and inspect distances.
2. **Filter test.** Add documents for two fake `user_id`s. Query with a `where` filter and prove you never get the other user's documents.
3. **Metric matters.** Create two collections, one cosine and one L2, with the *same* unnormalized vectors. Compare the ranked results for one query. Explain the difference.
4. **Persistence.** Switch to a `PersistentClient`, add data, restart the script, and confirm the data (and index) survived.
5. **Scale intuition.** Time a brute-force NumPy nearest-neighbor over 100k random vectors vs. the vector DB's query. Quantify why the index matters.

---

## 9. Resources 🔗

- 🔗 [Pinecone — What is a Vector Database?](https://www.pinecone.io/learn/vector-database/) (free) — clear conceptual overview.
- 🔗 [ChromaDB Docs](https://docs.trychroma.com/) (free) — the easiest hands-on starting point.
- 🔗 [Qdrant — Vector Search Internals](https://qdrant.tech/articles/vector-search-resource-optimization/) (free) — how filtering + indexing actually work.
- 🔗 [Pinecone Learn — Faiss/HNSW series](https://www.pinecone.io/learn/series/faiss/) (free) — the indexing internals beneath every vector DB.

---

➡️ **Next:** [02 · Pinecone](02_Pinecone.md) — a fully managed, serverless vector database: namespaces, metadata filtering, and hybrid search.
