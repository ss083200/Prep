# 05 · Qdrant & Others

> **Goal**: Round out the landscape with the other major vector databases — **Qdrant** (lean, fast, Rust, rich filtering), **Milvus** (massive-scale, distributed), and **ChromaDB** (dead-simple, local-first). You'll know each one's identity and when to reach for it.
> **Prerequisites**: [Vector DB Fundamentals](01_Vector_DB_Fundamentals.md), [Pinecone](02_Pinecone.md), [Weaviate](03_Weaviate.md).
> **Time**: ~35 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

You've met Pinecone (managed), Weaviate (schema + modules), and pgvector (inside Postgres). There are three more names you'll constantly see — and each has a clear personality. This note is a quick tour so no vector DB sounds unfamiliar.

> 🧒 **Everyday analogy — different vehicles for different trips.**
> - **Qdrant** = a fast, efficient sports car: lean, quick, great handling (filtering), you can own it (open source) or rent it (cloud).
> - **Milvus** = a freight train: built to haul *billions* of vectors across many machines; overkill for a grocery run.
> - **Chroma** = a bicycle: grab it instantly, perfect for short local trips (prototypes), not for hauling freight.

> 💡 **Punchline:** Qdrant = fast + great filtering (strong default OSS pick); Milvus = extreme distributed scale; Chroma = the easiest way to start locally.

---

## 1. Why This Matters

You'll see these in tutorials, job posts, and architecture diagrams. Knowing their personalities lets you read any RAG stack and make a sensible default choice instead of cargo-culting one tool everywhere.

> 🔑 **They all do the same core job** (store vectors + ANN search + filtering). They differ in **scale ceiling, ops model, language/runtime, and developer experience.**

---

## 2. Qdrant — Lean, Fast, Filter-First

**Identity:** Open-source, written in **Rust** (fast, memory-efficient), with **advanced payload filtering** as a headline feature. Self-host via Docker or use Qdrant Cloud. A very popular modern default.

- 🦀 **Performance.** Rust + careful engineering → low latency, low memory.
- 🧮 **Filtering done right.** Filter-aware HNSW traversal (avoids the post-filter "too few results" trap from [Note 01](01_Vector_DB_Fundamentals.md)). Rich conditions: match, range, geo, nested, `must`/`should`/`must_not`.
- 🔎 **Hybrid + quantization.** Sparse vectors for hybrid search; built-in scalar/product quantization to shrink memory.

```python
# pip install qdrant-client
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams, PointStruct, Filter, FieldCondition, MatchValue

client = QdrantClient(":memory:")     # or url="http://localhost:6333"
client.create_collection("docs",
    vectors_config=VectorParams(size=1536, distance=Distance.COSINE))

client.upsert("docs", points=[
    PointStruct(id=1, vector=embed("How to reset your password"),
                payload={"topic": "account"}),
    PointStruct(id=2, vector=embed("Refund policy"), payload={"topic": "billing"}),
])

hits = client.query_points("docs",
    query=embed("change my login credentials"), limit=3,
    query_filter=Filter(must=[FieldCondition(key="topic", match=MatchValue(value="account"))]),
).points
for h in hits:
    print(h.score, h.payload)
```

> 💡 **Qdrant is many engineers' favorite open-source default** when they want performance + great filtering without Postgres or a managed service.

---

## 3. Milvus — Built for Massive Scale

**Identity:** Open-source, **distributed**, designed for **billions** of vectors. A graduated CNCF project with a cloud version (Zilliz). The heavy-duty option.

- 🏗️ **Architecture.** Separates compute/storage; scales horizontally across nodes; pluggable index types (HNSW, IVF, DiskANN, GPU indexes).
- ⚙️ **Operational weight.** More moving parts (etcd, object storage, message queue). Powerful but heavier to run yourself — often you'd use **Zilliz Cloud** to avoid the ops.
- 🎯 **When it shines.** Truly large-scale, high-throughput workloads where dedicated, tunable, distributed indexing is required.

```python
# pip install pymilvus  — Milvus Lite runs embedded for learning
from pymilvus import MilvusClient
client = MilvusClient("milvus_demo.db")          # local file; or connect to a server
client.create_collection(collection_name="docs", dimension=1536, metric_type="COSINE")
client.insert("docs", [{"id": 1, "vector": embed("reset password"), "topic": "account"}])
res = client.search("docs", data=[embed("login credentials")], limit=3,
                    output_fields=["topic"])
```

> ⚠️ **Don't reach for distributed Milvus prematurely.** Its scale is wasted (and its ops a burden) unless you're genuinely in the hundreds-of-millions-plus range.

---

## 4. ChromaDB — The Easiest Start

**Identity:** Open-source, **local-first**, minimal API. The "SQLite of vector DBs" — perfect for prototypes, notebooks, and learning (you used it in [Note 01](01_Vector_DB_Fundamentals.md)).

- 🪶 **Zero friction.** `pip install chromadb`, in-memory or a local file, no server.
- 🧑‍🎓 **Great DX for learning/small apps.** Optional built-in embedding so you can pass raw text.
- 📈 **Scale ceiling.** Aimed at small/medium workloads; not for billions or heavy concurrent production traffic.

```python
import chromadb
col = chromadb.Client().create_collection("docs")
col.add(ids=["1"], documents=["How to reset your password"], metadatas=[{"topic": "account"}])
print(col.query(query_texts=["login credentials"], n_results=1))
```

> 💡 **Start here to learn, then graduate** to Qdrant/pgvector/Pinecone when you outgrow it.

---

## 5. Side-by-Side Comparison

```mermaid
graph LR
    Chroma[Chroma: prototype/local] --> Qdrant[Qdrant: fast OSS default]
    PG[pgvector: already on Postgres] --> Qdrant
    Qdrant --> Pinecone[Pinecone: managed, zero-ops]
    Qdrant --> Milvus[Milvus: billions, distributed]
```

| DB | Open source | Best for | Ops burden | Scale ceiling | Standout |
|----|-------------|----------|------------|---------------|----------|
| **Chroma** | ✅ | prototypes, local, learning | none | small/medium | simplest DX |
| **Qdrant** | ✅ | fast OSS production | low (self-host) / none (cloud) | very high | filtering + Rust speed |
| **Milvus** | ✅ | massive distributed scale | high (or use Zilliz) | billions | horizontal scale |
| **Weaviate** | ✅ | schema + modules + hybrid | medium | high | in-DB embed/generate |
| **pgvector** | ✅ | already on Postgres | reuse Postgres | tens of millions | one DB for all data |
| **Pinecone** | ❌ | zero-ops managed | none | very high | fully managed |

> 🔑 **No single "best."** Match the tool to scale, ops appetite, existing stack, and feature needs. The decision framework is the next note.

---

## 6. Common Pitfalls

- ⚠️ **Choosing by hype.** Picking Milvus for a 50k-vector app adds huge ops cost for zero benefit. Match scale to tool.
- ⚠️ **Self-host ops underestimated.** "Free" open source still means *you* run, monitor, back up, and upgrade it. Cloud versions trade money for that effort.
- ⚠️ **Client/server version drift.** Qdrant/Milvus clients must match server versions; APIs evolve. Pin versions.
- ⚠️ **Chroma in heavy production.** Convenient for dev, but don't push it to large-scale, high-QPS production without validation.
- ⚠️ **Skipping filtering tests.** Each engine implements filtering differently. Verify filter correctness *and* that you still get `top_k` results.

---

## 7. When to Use / When NOT to Use

- **Qdrant** — ✅ open-source production default; want speed + advanced filtering; happy to self-host or use their cloud. ❌ if you specifically want managed-only with zero concepts (→ Pinecone) or you're already on Postgres at modest scale (→ pgvector).
- **Milvus** — ✅ genuinely massive scale, distributed, high throughput. ❌ small/medium apps (overkill) — its ops weight isn't worth it.
- **Chroma** — ✅ prototypes, notebooks, learning, small apps. ❌ large-scale or high-concurrency production.

> 💡 A common journey: **Chroma (learn) → Qdrant or pgvector (production) → Pinecone or Milvus (scale/ops trade-offs)**. Decide deliberately in [Choosing a Vector DB](06_Choosing_A_Vector_DB.md).

---

## 8. Exercises 🧪

1. **Qdrant hands-on.** Run the §2 example with `:memory:`, then with a Docker server. Build a filter using `must` + `must_not` and verify results.
2. **Milvus Lite.** Use the embedded `MilvusClient` to insert and search. Note how the API differs from Qdrant.
3. **Same task, three DBs.** Index the same 1k documents in Chroma, Qdrant, and pgvector. Compare lines of code, setup effort, and query latency.
4. **Filtering correctness.** In Qdrant, create selective filters and confirm you still get the requested `limit` of results (filter-aware search).
5. **Decision memo.** Pick a hypothetical app (scale, team, stack) and write 5 sentences arguing for one of these DBs. You'll formalize this next note.

---

## 9. Resources 🔗

- 🔗 [Qdrant Documentation](https://qdrant.tech/documentation/) (free) — filtering, quantization, hybrid search.
- 🔗 [Milvus Documentation](https://milvus.io/docs) (free) — architecture and index types.
- 🔗 [ChromaDB Docs](https://docs.trychroma.com/) (free) — the quickest start.
- 🔗 [Qdrant vs alternatives benchmarks](https://qdrant.tech/benchmarks/) (free) — read critically, but useful performance context.

---

➡️ **Next:** [06 · Choosing a Vector DB](06_Choosing_A_Vector_DB.md) — a decision matrix to pick the right one for *your* project.
