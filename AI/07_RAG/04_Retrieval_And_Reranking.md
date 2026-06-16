# 04 · Retrieval & Reranking

> **Goal**: Master the retrieval stage — the part that most determines RAG quality. You'll learn dense (vector) vs sparse (keyword/BM25) vs hybrid search, query transformations, and the two-stage **retrieve-then-rerank** pattern with cross-encoders that sharply boosts precision.
> **Prerequisites**: [RAG Architecture](01_RAG_Architecture.md), [Chunking Strategies](03_Chunking_Strategies.md), [Similarity Search Algorithms](../03_Embeddings_And_Representations/03_Similarity_Search_Algorithms.md).
> **Time**: ~50 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

Retrieval is the step where you actually *find* the chunks to show the LLM. Since [RAG quality ≈ retrieval quality](01_RAG_Architecture.md), this is where most of the wins are. The catch: "find similar" isn't one thing. **Meaning-based** search (embeddings) is great at concepts but can miss exact keywords like a product code; **keyword** search nails exact terms but misses paraphrases. The best systems use **both**, then **re-rank** the top candidates with a slower, sharper model.

> 🧒 **Everyday analogy — a librarian + a fact-checker.**
> First, a fast librarian grabs ~50 books that *seem* related to your question (broad recall). Then a careful fact-checker reads the first page of each and reorders them so the truly best ones are on top (precision). Retrieval is the librarian (fast, approximate); reranking is the fact-checker (slow, accurate). Using both beats either alone.

> 💡 **Punchline:** Retrieve broadly with hybrid search (dense + sparse), then rerank the top candidates with a cross-encoder. Cast a wide net, then sharpen.

---

## 1. Why This Matters

- 🎯 **It's the quality ceiling.** The LLM can't use what you didn't retrieve. Better retrieval → better answers, directly.
- 🔍 **Different queries need different search.** "How do I cancel?" (semantic) vs "error code E-4021" (exact keyword) — you need both modes.
- 📈 **Reranking is the cheapest big win.** Adding a reranker over your existing retriever often gives the largest quality jump per hour of effort.
- 🧹 **Precision controls cost & hallucination.** Fewer, more-relevant chunks = cheaper prompts and less noise to mislead the model.

> 🔑 **Two goals, two stages: maximize *recall* first (don't miss the answer), then maximize *precision* (put the best on top). Retrieval does recall; reranking does precision.**

---

## 2. The Core Concept — Dense vs Sparse vs Hybrid

| Type | How it matches | Strengths | Weaknesses |
|------|----------------|-----------|------------|
| **Dense (vector)** | embedding cosine similarity | meaning, paraphrase, synonyms | may miss exact keywords, codes, rare terms |
| **Sparse (BM25/keyword)** | term overlap (TF-IDF family) | exact words, names, IDs, jargon | no semantics ("car" ≠ "automobile") |
| **Hybrid** | combine both scores | best of both | a little more complexity |

- **Dense** is what you've built so far: embed query, find nearest chunk vectors. Great at *concepts*.
- **Sparse** (e.g., **BM25**) scores by how many query terms appear, weighted by rarity. Great at *exact terms* — exactly where dense fails.
- **Hybrid** runs both and fuses the results, covering each other's blind spots.

> 💡 **Hybrid search is the modern default for serious RAG.** Dense alone reliably whiffs on part numbers, error codes, names, and acronyms — precisely the things users search for.

---

## 3. How It Works — The Retrieve-then-Rerank Pipeline

```mermaid
graph TD
    Q[User query] --> QT[Query transform: rewrite / expand / HyDE]
    QT --> D["Dense search - top 50"]
    QT --> S["Sparse BM25 - top 50"]
    D --> F[Fuse: RRF / weighted]
    S --> F
    F --> C["Candidates (50-100)"]
    C --> R["Cross-encoder reranker - reorder"]
    R --> K["Top-k (3-8 best chunks)"]
    K --> G[LLM generates answer]
```

1. **Query transformation** (optional but powerful) — rewrite the raw query for better matching (expand acronyms, add context from chat history, generate a hypothetical answer — *HyDE*, see [Note 05](05_Advanced_RAG_Patterns.md)).
2. **First-stage retrieval (recall)** — dense + sparse, each returning *many* candidates (e.g., 50 each). Fast and approximate; the goal is to *not miss* the answer.
3. **Fusion** — merge the two lists (Reciprocal Rank Fusion is the robust default).
4. **Reranking (precision)** — a **cross-encoder** scores each (query, chunk) pair accurately and reorders. Slow per pair, but only run on the ~50–100 candidates.
5. **Select top-k** — pass the best 3–8 chunks to the LLM.

> 🔑 **"Wide then narrow":** retrieve many cheaply (recall), then rerank precisely (precision). This two-stage design is the workhorse of production RAG.

---

## 4. The Mechanism — Fusion Math & Bi- vs Cross-Encoders

**Reciprocal Rank Fusion (RRF)** merges ranked lists without needing comparable scores — it uses *rank position*:

$$\text{RRF}(d) = \sum_{r \in \{\text{dense}, \text{sparse}\}} \frac{1}{k + \text{rank}_r(d)}, \quad k \approx 60$$

A document ranked high in *either* list bubbles up; appearing in *both* compounds. Robust because it ignores raw score scales.

**Bi-encoder vs cross-encoder** — the key reranking insight:

```text
Bi-encoder (retrieval):     [query] → vecA      [chunk] → vecB     score = cos(vecA, vecB)
   → encodes separately, precomputable, FAST, approximate

Cross-encoder (reranking):  [query + chunk together] → Transformer → relevance score
   → reads both jointly with full attention, ACCURATE, slow, not precomputable
```

- **Bi-encoder** (your embedding model) encodes query and chunk *independently*, so chunk vectors are precomputed → millisecond search over millions. But it never sees query and chunk *together*.
- **Cross-encoder** feeds query+chunk *jointly* through a Transformer, with full cross-attention between them → much more accurate relevance, but you must run it per pair at query time (can't precompute). Hence: only rerank the small candidate set.

$$\underbrace{\text{millions of chunks}}_{\text{bi-encoder, fast}} \;\to\; \underbrace{\text{50–100 candidates}}_{\text{cross-encoder, accurate}} \;\to\; \text{top 3–8}$$

> 🔑 **Bi-encoder for recall (scales to millions), cross-encoder for precision (only the shortlist).** This division of labor is *why* reranking works without being prohibitively slow.

---

## 5. Code Example — Hybrid Retrieve + Cross-Encoder Rerank

`pip install sentence-transformers rank-bm25 numpy`.

```python
import numpy as np
from rank_bm25 import BM25Okapi
from sentence_transformers import SentenceTransformer, CrossEncoder

chunks = [
    "To reset your password go to Settings then Security.",
    "Passwords must be at least 12 characters with a number.",
    "Error code E-4021 means the session token expired.",
    "Refunds are available within 30 days of purchase.",
]

# --- First-stage retrieval: dense + sparse ---
bi = SentenceTransformer("all-MiniLM-L6-v2")
chunk_emb = bi.encode(chunks, normalize_embeddings=True)
bm25 = BM25Okapi([c.lower().split() for c in chunks])

def retrieve(query, n=4):
    q = bi.encode(query, normalize_embeddings=True)
    dense_rank = np.argsort(-(chunk_emb @ q))                 # cosine, high→low
    sparse_rank = np.argsort(-bm25.get_scores(query.lower().split()))
    # Reciprocal Rank Fusion
    scores = {}
    for rank_list in (dense_rank, sparse_rank):
        for r, idx in enumerate(rank_list):
            scores[idx] = scores.get(idx, 0) + 1 / (60 + r)
    return [i for i, _ in sorted(scores.items(), key=lambda x: -x[1])][:n]

# --- Second-stage: cross-encoder rerank ---
reranker = CrossEncoder("cross-encoder/ms-marco-MiniLM-L-6-v2")
def search(query, k=2):
    cands = retrieve(query, n=4)
    pairs = [(query, chunks[i]) for i in cands]
    rerank_scores = reranker.predict(pairs)                   # joint query+chunk scoring
    order = np.argsort(-rerank_scores)
    return [chunks[cands[i]] for i in order[:k]]

print(search("what does E-4021 mean?"))      # sparse catches the code; reranker confirms
print(search("how do I change my login?"))   # dense catches the paraphrase
```

> 💡 Notice each query exercises a different strength: the **error-code** query is rescued by **sparse** BM25 (dense alone might miss "E-4021"), while the **paraphrase** query relies on **dense**. The cross-encoder then sharpens the final order. In production, use a hosted reranker (Cohere Rerank, Jina, Voyage) or a vector DB's built-in hybrid + rerank.

---

## 6. Common Pitfalls

- ⚠️ **Dense-only retrieval.** Reliably misses exact terms (codes, names, acronyms). Add BM25/hybrid.
- ⚠️ **Skipping reranking.** First-stage similarity is approximate; a cross-encoder often delivers the biggest quality jump for the least effort.
- ⚠️ **Reranking too many candidates.** Cross-encoders are slow per pair — rerank ~50–100, not thousands.
- ⚠️ **Tiny first-stage `k`.** If recall is too low, the answer never reaches the reranker. Retrieve wide first.
- ⚠️ **Forgetting query transformation.** Raw user queries (typos, pronouns, acronyms) retrieve poorly. Rewrite/expand them.
- ⚠️ **Mismatched fusion.** Naively averaging dense+sparse scores (different scales) breaks; use RRF or normalize.
- ⚠️ **Ignoring metadata filters.** Combine semantic search with `where user_id=...` for correctness and multi-tenancy.

---

## 7. When to Use / When NOT to Use

**Use hybrid + reranking when:** ✅ quality matters and queries include exact terms *and* concepts; ✅ you have many chunks where precision is hard; ✅ you've confirmed retrieval is the bottleneck.

**Keep it simple when:**
- ❌ **Tiny corpus** (a few dozen chunks) → dense-only, or even pass everything, may suffice.
- ❌ **Latency-critical** path where an extra rerank hop is too slow → cache or use a fast reranker, or skip.
- ❌ You **haven't measured** yet → add complexity guided by [evaluation](06_RAG_Evaluation.md), not by default.

> 💡 **Upgrade path:** dense-only → add BM25 (hybrid) → add a cross-encoder reranker → add query transforms. Add each stage when evaluation shows it's needed. Reranking is usually the highest ROI addition.

---

## 8. Exercises 🧪

1. **Dense vs sparse.** Build a query that dense wins (paraphrase) and one that sparse wins (an exact code/name). Show each method's ranking.
2. **Hybrid fusion.** Run the §5 code. Compare dense-only, sparse-only, and RRF hybrid on 10 mixed queries.
3. **Rerank impact.** For 10 queries, record top-3 before vs after the cross-encoder. Count how often reranking promotes the truly best chunk.
4. **Candidate count.** Sweep first-stage `n` (5, 20, 50). Measure recall (does the gold chunk appear?) vs rerank latency.
5. **Query rewrite.** Add a step that uses an LLM to expand acronyms / resolve pronouns before retrieval. Measure the improvement.

---

## 9. Resources 🔗

- 🔗 [Pinecone — Rerankers and Two-Stage Retrieval](https://www.pinecone.io/learn/series/rag/rerankers/) (free) — clear bi- vs cross-encoder explanation.
- 🔗 [BM25 explained (Pinecone)](https://www.pinecone.io/learn/series/nlp/bm25/) (free) — how sparse scoring works.
- 🔗 [Sentence-Transformers Cross-Encoders](https://www.sbert.net/examples/applications/cross-encoder/README.html) (free) — reranking with code.
- 🔗 [Cohere Rerank docs](https://docs.cohere.com/docs/rerank-overview) (free tier) — a production hosted reranker.

---

➡️ **Next:** [05 · Advanced RAG Patterns](05_Advanced_RAG_Patterns.md) — HyDE, RAPTOR, self-RAG, corrective RAG, and graph RAG for when basic RAG isn't enough.
