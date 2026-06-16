# 04 · pgvector & Postgres

> **Goal**: Learn how to add vector search to **PostgreSQL** — the database you probably already run — using the `pgvector` extension. You'll understand setup, the `vector` type, distance operators, HNSW/IVFFlat indexes, and the killer advantage: keeping vectors *and* your relational data in one queryable system.
> **Prerequisites**: [Vector DB Fundamentals](01_Vector_DB_Fundamentals.md). Basic SQL.
> **Time**: ~40 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

Dedicated vector DBs (Pinecone, Weaviate, Qdrant) are *new systems* to learn, run, and pay for. But if your app already uses **Postgres** (most backends do), you can teach it to do vector search by installing one extension — **pgvector**. Now your embeddings live right next to your users, orders, and documents, and you query them with plain SQL.

> 🧒 **Everyday analogy — a new attachment for a tool you already own.**
> Buying a dedicated vector DB is like buying a whole new power tool. pgvector is like a **drill bit that snaps into the drill you already have** — suddenly your trusty Postgres can also "find similar," no new machine to maintain.

> 💡 **Punchline:** pgvector = vector search inside Postgres. One database for relational data *and* embeddings, one backup, one set of `JOIN`s, real transactions. Perfect until you reach very large scale.

---

## 1. Why This Matters

- 🏠 **No new infrastructure.** You already run Postgres → add an extension instead of adopting/operating a whole new system.
- 🔗 **JOIN vectors with relational data.** "Find docs similar to X **that belong to user 7 and are not archived**" is a single SQL query mixing vector + relational filters — no syncing two databases.
- 🔒 **ACID transactions.** Insert a document row and its embedding atomically; no eventual-consistency drift between two stores.
- 💸 **Cost-effective & familiar.** Reuse existing ops, backups, replication, and your team's SQL skills.

> 🔑 **The single biggest pgvector advantage: your embeddings and your business data live in ONE database.** No dual-write, no sync jobs, no consistency headaches.

---

## 2. The Core Concept — A `vector` Column

pgvector adds a new column type, `vector(N)`, and distance **operators**. An embedding is just another column on your existing table:

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE documents (
    id        bigserial PRIMARY KEY,
    user_id   bigint,
    title     text,
    body      text,
    embedding vector(1536)          -- dimension = your embedding model
);
```

Distance operators (you pick the one matching your model):

| Operator | Distance | Use when embeddings trained for |
|----------|----------|----------------------------------|
| `<=>` | cosine distance | cosine similarity (most text models) |
| `<#>` | negative inner product | dot-product models |
| `<->` | Euclidean (L2) | L2 / geometric |

> 💡 `<=>` (cosine) is the usual choice for text embeddings. `ORDER BY embedding <=> query` returns nearest-first.

---

## 3. How It Works — Search & Indexing

A similarity search is ordinary SQL — `ORDER BY` the distance operator, `LIMIT k`:

```sql
SELECT id, title, 1 - (embedding <=> '[...]') AS cosine_similarity
FROM documents
WHERE user_id = 7                      -- relational filter, fully integrated!
ORDER BY embedding <=> '[...]'         -- nearest neighbor
LIMIT 5;
```

Without an index this is an **exact** but linear scan (fine for small tables). For scale you add an **ANN index**:

```mermaid
graph TD
    Q[Query vector] --> X{Index exists?}
    X -->|No| L[Sequential scan: exact, slow on big tables]
    X -->|HNSW| H[Graph traversal: fast, high recall, more memory]
    X -->|IVFFlat| I[Probe nearest lists: fast, needs training data]
```

| Index | Build | Query speed | Recall | Notes |
|-------|-------|-------------|--------|-------|
| **HNSW** | slower, more memory | excellent | high | best default; no training needed |
| **IVFFlat** | fast, less memory | good | tunable | needs `lists` set & data present before building |

```sql
-- HNSW (recommended default)
CREATE INDEX ON documents USING hnsw (embedding vector_cosine_ops);

-- IVFFlat alternative (set lists ≈ rows/1000; build AFTER loading data)
CREATE INDEX ON documents USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);
```

> ⚠️ **The index `*_ops` must match your query operator.** `vector_cosine_ops` ↔ `<=>`, `vector_ip_ops` ↔ `<#>`, `vector_l2_ops` ↔ `<->`. Mismatch = the index is ignored.

---

## 4. The Mechanism — Tuning Recall vs Speed

Both indexes are **approximate** (ANN), so they trade recall for speed via runtime knobs:

```sql
-- HNSW: higher = better recall, slower search
SET hnsw.ef_search = 100;        -- default 40

-- IVFFlat: how many lists to probe; higher = better recall, slower
SET ivfflat.probes = 10;         -- default 1
```

This is the same **[recall/speed/memory triangle](../03_Embeddings_And_Representations/03_Similarity_Search_Algorithms.md)** from Module 03 — `ef_search`/`probes` are pgvector's `efSearch`/`nprobe`. Measure recall against an exact scan on a sample, then pick the smallest value that meets your quality bar.

> 🔑 **Build the index, then tune `ef_search`/`probes` per query for the recall you need.** Start with exact (no index) to get a ground-truth baseline.

---

## 5. Code Example — pgvector from Python

`pip install pgvector psycopg openai`. Assumes Postgres with the extension available.

```python
import psycopg
from pgvector.psycopg import register_vector
from openai import OpenAI

oai = OpenAI()
def embed(text):
    return oai.embeddings.create(model="text-embedding-3-small", input=text).data[0].embedding

conn = psycopg.connect("postgresql://localhost/mydb", autocommit=True)
conn.execute("CREATE EXTENSION IF NOT EXISTS vector")
register_vector(conn)        # lets psycopg pass Python lists as vectors

conn.execute("""CREATE TABLE IF NOT EXISTS documents (
    id bigserial PRIMARY KEY, user_id bigint, body text, embedding vector(1536))""")

# INSERT a document + its embedding atomically
body = "How to reset your password"
conn.execute("INSERT INTO documents (user_id, body, embedding) VALUES (%s, %s, %s)",
             (7, body, embed(body)))

# Build an ANN index once you have data
conn.execute("CREATE INDEX IF NOT EXISTS docs_emb_idx "
             "ON documents USING hnsw (embedding vector_cosine_ops)")

# SEARCH: semantic + relational filter in ONE query
qvec = embed("change my login credentials")
rows = conn.execute("""
    SELECT body, 1 - (embedding <=> %s) AS similarity
    FROM documents
    WHERE user_id = %s
    ORDER BY embedding <=> %s
    LIMIT 3
""", (qvec, 7, qvec)).fetchall()
for body, sim in rows:
    print(round(sim, 3), body)
```

> 💡 The query mixes a **relational filter** (`user_id = 7`) and **vector search** (`ORDER BY <=>`) seamlessly — the thing no dedicated vector DB does as naturally. This is pgvector's superpower.

---

## 6. Common Pitfalls

- ⚠️ **Operator/ops mismatch.** Using `<=>` in queries but `vector_l2_ops` in the index → Postgres can't use the index (silent slow scans). Keep them consistent.
- ⚠️ **Building IVFFlat on an empty table.** IVFFlat needs existing rows to learn its lists. Load data *first*, then create the index.
- ⚠️ **Forgetting `register_vector`.** Without it, psycopg sends vectors as strings and inserts/queries break.
- ⚠️ **No index on a big table.** Exact scan is O(n) — fine for thousands, painful for millions. Add HNSW.
- ⚠️ **Dimension mismatch.** `vector(1536)` must match your model's output size exactly.
- ⚠️ **Index memory at scale.** HNSW indexes can be large in RAM. Monitor `maintenance_work_mem` during builds and server memory.
- ⚠️ **Assuming it scales infinitely.** pgvector is excellent into the millions, but at hundreds of millions/billions a dedicated DB may win on latency and ops.

---

## 7. When to Use / When NOT to Use

**Use pgvector when:** ✅ you **already run Postgres**; ✅ you want vectors + relational data + transactions in one place; ✅ scale is up to ~low-tens-of-millions of vectors; ✅ you value SQL familiarity and one fewer system to operate.

**Consider a dedicated vector DB when:**
- ❌ **Hundreds of millions / billions of vectors** with strict low-latency, high-QPS needs → [Pinecone](02_Pinecone.md)/[Qdrant/Milvus](05_Qdrant_And_Others.md).
- ❌ You need **advanced vector features** (sophisticated hybrid fusion, built-in vectorizers, sharding for vectors) out of the box → [Weaviate](03_Weaviate.md)/Qdrant.
- ❌ You **don't** already run Postgres and don't want to.

> 💡 **Rule of thumb:** *"Already on Postgres + reasonable scale? Start with pgvector."* It's often the pragmatic, low-cost default. Move to a dedicated DB when you actually hit its limits. See [Choosing a Vector DB](06_Choosing_A_Vector_DB.md).

---

## 8. Exercises 🧪

1. **Setup.** Install pgvector (Docker image `pgvector/pgvector` is easiest), create the `documents` table, and run the §5 script.
2. **Hybrid query.** Add `user_id` and a `created_at` column. Write one SQL query that returns semantically similar docs for a user, newest first among ties.
3. **Index impact.** Load 50k embeddings. Time a query with no index, then with HNSW. Then sweep `hnsw.ef_search` and record recall vs latency.
4. **IVFFlat vs HNSW.** Build both on the same data; compare build time, query speed, and recall. Note when each wins.
5. **Atomicity.** In a transaction, insert a document row and its embedding; roll back; confirm neither persisted — something two separate stores can't guarantee.

---

## 9. Resources 🔗

- 🔗 [pgvector GitHub](https://github.com/pgvector/pgvector) (free) — authoritative README: operators, indexes, tuning.
- 🔗 [Supabase — pgvector / AI guide](https://supabase.com/docs/guides/ai) (free) — practical, beginner-friendly walkthroughs.
- 🔗 [pgvector Python (`pgvector-python`)](https://github.com/pgvector/pgvector-python) (free) — psycopg/SQLAlchemy integration.
- 🔗 [Crunchy Data — HNSW in pgvector](https://www.crunchydata.com/blog/hnsw-indexes-with-postgres-and-pgvector) (free) — index tuning explained.

---

➡️ **Next:** [05 · Qdrant & Others](05_Qdrant_And_Others.md) — Qdrant, Milvus, and ChromaDB compared, so you know the rest of the landscape.
