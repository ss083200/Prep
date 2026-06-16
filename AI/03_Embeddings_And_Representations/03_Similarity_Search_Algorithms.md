# 03 · Similarity Search Algorithms

> **Goal**: Understand how to find the nearest vectors among *millions or billions* in milliseconds. Learn why exact search doesn't scale, what **Approximate Nearest Neighbor (ANN)** search is, and how the workhorse algorithms — **HNSW, IVF, and Product Quantization (PQ)** — actually work, with their speed/accuracy/memory trade-offs.
> **Prerequisites**: [What Are Embeddings](01_What_Are_Embeddings.md), [Linear Algebra for AI](../00_Math_Foundations/01_Linear_Algebra_For_AI.md).
> **Time**: ~55 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

You have a million documents, each turned into a vector. A user query arrives, also a vector. You need to find the handful of document vectors **closest** to the query vector — fast. That's **nearest neighbor search**.

The obvious method: compare the query to *all* million vectors and keep the closest. This works but is **slow** at scale — and you'd repeat it for every query. We need shortcuts.

> 🧒 **Everyday analogy — finding a book in a library.**
> *Exact search* = walking past every single shelf, reading every spine, to be 100% sure you found the closest book. Correct, but exhausting.
> *Approximate search (ANN)* = the library is **organized** — by genre, then author. You walk straight to the right section and check only nearby shelves. You might *occasionally* miss a book shelved oddly, but you're 100× faster and almost always right.

That trade — **give up a tiny bit of accuracy for a massive speedup** — is the entire idea behind ANN, and it's what every vector database uses under the hood.

> 💡 **Punchline:** Exact search is simple but slow. ANN algorithms (HNSW, IVF, PQ) pre-organize vectors so each query only checks a *small* fraction of them. You trade a controllable sliver of recall for orders-of-magnitude speed.

---

## 1. Why This Matters

This is the **performance engine** of every semantic search and RAG system. Get it wrong and your product is either slow, inaccurate, or expensive.

- ⚡ **Latency:** users expect search in <100 ms. Exact search over 10M vectors can take seconds.
- 💰 **Cost/Memory:** vectors are big (1536 floats × 4 bytes ≈ 6 KB each → 10M vectors ≈ 60 GB RAM). Compression (PQ) decides whether it fits in memory.
- 🎯 **Recall:** ANN can miss true neighbors. You must understand the knobs that trade recall for speed.

> 🔑 **Even though a vector database hides these algorithms behind an API, the *parameters you set* (M, efSearch, nlist, nprobe) directly control your latency/recall/memory.** Understanding them is what separates a working system from a great one.

---

## 2. The Core Concept — Exact vs. Approximate

### 2.1 Exact search (brute force / flat / kNN)

Compute the distance from the query to **every** vector, sort, take top-$k$.

- **Complexity:** $O(N \cdot d)$ per query ($N$ = number of vectors, $d$ = dimensions).
- **Recall:** 100% (it's the ground truth, by definition).
- **Problem:** linear in $N$ — doubling your data doubles query time.

> 💡 **Exact search is the right choice when $N$ is small** (say < 10k–100k vectors). Don't add ANN complexity you don't need. Libraries like FAISS `IndexFlatIP` are heavily optimized and fine for small corpora.

### 2.2 Approximate Nearest Neighbor (ANN)

Pre-build an **index** (a smart data structure) so each query inspects only a fraction of vectors. You accept **recall < 100%** in exchange for sublinear query time.

```mermaid
graph LR
    Q[Query vector] --> E["Exact: check ALL N vectors<br/>100% recall, slow"]
    Q --> A["ANN: check a smart SUBSET<br/>~95-99% recall, 10-1000x faster"]
```

**Recall@k** is how we measure ANN quality:

$$
\text{Recall@}k = \frac{|\text{ANN top-}k \cap \text{true top-}k|}{k}
$$

If the true 10 nearest are $\{A..J\}$ and ANN returns 9 of them, Recall@10 = 0.9. The art of ANN is tuning to, say, 0.98 recall while staying fast.

---

## 3. How It Works — The Three Workhorse Algorithms

### 3.1 HNSW — Hierarchical Navigable Small World (graph-based)

The most popular ANN algorithm (used by Qdrant, Weaviate, Milvus, pgvector, Elasticsearch, FAISS). It builds a **multi-layer graph** where each vector is a node connected to its near neighbors.

```mermaid
graph TD
    subgraph "Layer 2 (sparse, long hops)"
        A2((entry)) --- B2(( ))
    end
    subgraph "Layer 1 (medium)"
        A1(( )) --- B1(( )) --- C1(( ))
    end
    subgraph "Layer 0 (all nodes, dense)"
        A0(( )) --- B0(( )) --- C0(( )) --- D0((target))
    end
    A2 -.descend.-> A1 -.descend.-> A0
```

**The idea (like a skip list for geometry):** Start at an entry point in the **top, sparse layer** and greedily hop toward nodes closer to the query. When you can't get closer, **drop down a layer** (denser) and continue. The top layers give big "express-train" jumps across the space; the bottom layer does fine-grained local search.

**Key parameters:**
- **`M`** — number of neighbor links per node. Higher = better recall, more memory, slower build. (Typical 16–64.)
- **`efConstruction`** — how hard it searches while *building* the graph. Higher = better quality index, slower build.
- **`efSearch`** (a.k.a. `ef`) — how many candidates to explore *at query time*. **The main recall/speed dial:** higher `efSearch` = higher recall, slower queries.

**Trade-offs:** ⭐ excellent recall and speed; ❌ high memory (stores the graph + full vectors), slower to build, harder to update/delete in place.

### 3.2 IVF — Inverted File Index (clustering-based)

Partition the space into **`nlist`** clusters using k-means (each cluster has a **centroid**). To search, find the nearest centroids and only scan vectors in those clusters.

```mermaid
graph TD
    Q[Query] --> C[Find nearest centroids]
    C --> P1["Cluster 7 ✅ scan"]
    C --> P2["Cluster 12 ✅ scan"]
    C --> X1["Cluster 1 ❌ skip"]
    C --> X2["Cluster 99 ❌ skip"]
```

**Key parameters:**
- **`nlist`** — number of clusters (e.g., $\sqrt{N}$ as a rule of thumb). More clusters = finer partitions.
- **`nprobe`** — how many nearby clusters to actually scan at query time. **The recall/speed dial:** higher `nprobe` = more clusters searched = higher recall, slower.

**Trade-offs:** ⭐ lower memory than HNSW, fast build, simple; ❌ recall drops near cluster *boundaries* (a true neighbor in an unscanned cluster is missed). Needs a "training" step (k-means) before adding vectors.

### 3.3 Product Quantization (PQ) — compression, not just search

PQ attacks the **memory** problem. It **compresses** each vector so billions fit in RAM, at the cost of approximate distances.

**How:** split each $d$-dim vector into $m$ sub-vectors; run k-means on each sub-space to build a small codebook (e.g., 256 centroids = 1 byte each). Replace each sub-vector with the **ID of its nearest centroid**.

```
Original: 1536 floats × 4 bytes        = 6144 bytes
PQ (m=96 subvectors, 1 byte each)      =   96 bytes   → ~64× smaller!
```

Distances are then estimated from precomputed centroid-distance tables (fast, approximate).

**Trade-offs:** ⭐ massive memory savings (fit billions in RAM), fast; ❌ lossy — lower recall; usually combined with a re-ranking step on exact vectors.

> 🔑 **These compose.** Real systems combine them: **`IVF + PQ`** (FAISS `IVFPQ`) = cluster to narrow the search *and* compress for memory — the classic billion-scale recipe. **`HNSW + PQ`** (or scalar quantization) trades a little recall for big memory savings on graph indexes.

### 3.4 Others worth knowing

- **ScaNN** (Google) — anisotropic quantization + partitioning; very strong speed/recall, used at Google scale.
- **DiskANN / Vamana** — graph index that lives on **SSD**, not just RAM — for billion-scale on a single machine cheaply.
- **LSH (Locality-Sensitive Hashing)** — older; hashes so similar vectors collide. Largely superseded by HNSW/IVF for accuracy but conceptually important.
- **Scalar Quantization (SQ)** — simpler than PQ: store each dimension as int8 instead of float32 (4× smaller, small recall loss). A common default in modern vector DBs.

---

## 4. The Math Behind It — The Three-Way Trade-off

Every ANN choice balances a triangle:

```mermaid
graph TD
    S["⚡ Speed (QPS / latency)"]
    R["🎯 Recall (accuracy)"]
    M["💾 Memory (RAM/cost)"]
    S --- R --- M --- S
```

> ⚠️ **You can optimize any two at the expense of the third.** Want high recall *and* high speed? Pay in memory (HNSW with big `M`). Want low memory *and* speed? Sacrifice recall (aggressive PQ). There is no free lunch.

**Build-time vs. query-time complexity (rough):**

| Method | Memory | Query time | Build time | Recall control |
|--------|--------|-----------|------------|----------------|
| Flat (exact) | $O(Nd)$ | $O(Nd)$ | none | always 100% |
| HNSW | high ($O(NdM)$-ish) | $O(\log N)$-ish | slow | `efSearch` |
| IVF | medium | $\sim O(\frac{N}{nlist}\,nprobe \cdot d)$ | medium (k-means) | `nprobe` |
| IVF+PQ | low | fast | medium | `nprobe` + re-rank |

The practical workflow: **tune the dial (`efSearch`/`nprobe`) until you hit your recall target (e.g., 0.95), then measure latency.** If too slow or too memory-hungry, change algorithm or add quantization.

---

## 5. Code Example — FAISS: Flat vs. HNSW vs. IVF

`pip install faiss-cpu numpy`

```python
import numpy as np
import faiss

d, N = 128, 100_000
rng = np.random.default_rng(0)
data = rng.standard_normal((N, d)).astype("float32")
faiss.normalize_L2(data)                 # cosine via inner product
query = data[:5].copy()                  # 5 queries we know the answers to

# --- 1) Exact baseline (ground truth) ---
flat = faiss.IndexFlatIP(d)
flat.add(data)
_, true_ids = flat.search(query, 10)

# --- 2) HNSW (graph) ---
hnsw = faiss.IndexHNSWFlat(d, 32)        # M = 32
hnsw.hnsw.efConstruction = 200
hnsw.add(data)
hnsw.hnsw.efSearch = 64                  # the recall/speed dial
_, hnsw_ids = hnsw.search(query, 10)

# --- 3) IVF (clustering) ---
quantizer = faiss.IndexFlatIP(d)
ivf = faiss.IndexIVFFlat(quantizer, d, 256)   # nlist = 256
ivf.train(data)                               # k-means step (required!)
ivf.add(data)
ivf.nprobe = 16                               # the recall/speed dial
_, ivf_ids = ivf.search(query, 10)

def recall_at_10(approx, truth):
    return np.mean([len(set(a) & set(t)) / 10 for a, t in zip(approx, truth)])

print("HNSW recall@10:", recall_at_10(hnsw_ids, true_ids))
print("IVF  recall@10:", recall_at_10(ivf_ids, true_ids))
# Try raising efSearch / nprobe and watch recall climb toward 1.0 (but slower).
```

> 💡 **Run this and turn the dials.** Set `efSearch = 8` then `256`; set `nprobe = 1` then `64`. Watching recall move with each knob is the single best way to *feel* the trade-off.

---

## 6. Common Pitfalls

- ⚠️ **Forgetting to `train()` an IVF/PQ index.** These need a k-means training pass on representative data *before* adding vectors. Skipping it (or training on too little data) wrecks recall.
- ⚠️ **Metric mismatch.** If your embeddings are meant for cosine but the index uses L2 (or vice versa) without normalization, results are wrong. **Normalize and use inner product for cosine.**
- ⚠️ **Default `efSearch`/`nprobe` too low.** Many "ANN is inaccurate!" complaints are just an untuned dial. Measure recall and raise it.
- ⚠️ **Assuming ANN is always needed.** Under ~100k vectors, exact `Flat` is often fast enough and simpler. Don't prematurely optimize.
- ⚠️ **Ignoring updates/deletes.** HNSW handles inserts but deletes are tricky (tombstones); IVF clusters drift as data changes. Plan for periodic re-indexing.
- ⚠️ **Measuring recall against the wrong ground truth.** Recall is relative to *exact* nearest neighbors — compute the true top-$k$ with a Flat index on a sample to evaluate.

---

## 7. When to Use Which

| Situation | Recommended |
|-----------|-------------|
| < ~100k vectors, simplicity matters | **Flat (exact)** — fast enough, 100% recall |
| Need best recall + speed, RAM available | **HNSW** — the default for most vector DBs |
| Memory-constrained, large $N$ | **IVF + PQ** (or scalar quantization) |
| Billions of vectors, single box, budget | **DiskANN** (SSD-resident) |
| Frequent inserts, moderate scale | **HNSW** (good incremental inserts) |

> 💡 **In practice you rarely implement these yourself** — you pick a [vector database](../06_Vector_Databases/01_Vector_DB_Fundamentals.md) that implements HNSW/IVF/PQ and you *tune its parameters*. This note exists so those parameters (and their failure modes) make sense.

---

## 8. Exercises 🧪

1. **Turn the dials.** Run the §5 code. Plot Recall@10 vs. `efSearch` ∈ {8,16,32,64,128,256} and vs. `nprobe` ∈ {1,4,16,64}. Where does recall plateau?
2. **Speed vs. recall curve.** For each setting above, also time the query. Plot recall (x) vs. queries-per-second (y). This is *the* chart engineers use to pick a config.
3. **Compression cost.** Build an `IndexIVFPQ` (e.g., `faiss.IndexIVFPQ(quantizer, d, 256, 16, 8)`). Compare its memory footprint and Recall@10 to plain IVF. Quantify the trade.
4. **Scaling test.** Repeat the Flat (exact) search with N = 10k, 100k, 1M. Time each. Confirm it scales *linearly* — then explain in one sentence why ANN is needed.
5. **Boundary problem.** Construct a query that sits exactly between two IVF clusters. Show that low `nprobe` misses the true neighbor and higher `nprobe` recovers it. Explain why.

---

## 9. Resources 🔗

- 🔗 [FAISS Wiki — Guidelines & Index Choice](https://github.com/facebookresearch/faiss/wiki/Guidelines-to-choose-an-index) (free) — the canonical "which index should I use" guide.
- 🔗 [HNSW Paper (Malkov & Yashunin, 2016)](https://arxiv.org/abs/1603.09320) (free) — the algorithm behind most vector DBs.
- 🔗 [Pinecone Learning Center — Faiss / HNSW / PQ series](https://www.pinecone.io/learn/series/faiss/) (free) — outstanding visual explanations of each algorithm.
- 🔗 [ann-benchmarks.com](https://ann-benchmarks.com/) (free) — head-to-head recall vs. speed benchmarks across libraries.

---

➡️ **Next:** [04 · Multimodal Embeddings](04_Multimodal_Embeddings.md) — extend the "meaning is geometry" idea beyond text to images, audio, and joint spaces (CLIP) where a photo and its caption land in the same place.
