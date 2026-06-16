# 03 · Weaviate

> **Goal**: Learn Weaviate — an open-source vector database with a *schema-first* model, built-in vectorizer modules, first-class hybrid search, and a generative (RAG-in-the-database) feature. You'll see how its "batteries-included" approach differs from Pinecone's pure-storage model.
> **Prerequisites**: [Vector DB Fundamentals](01_Vector_DB_Fundamentals.md), [Pinecone](02_Pinecone.md).
> **Time**: ~40 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

Pinecone is "bring your own vectors, we store them." **Weaviate** can go further: you can hand it *raw text* and it will embed it for you (using a module), store it, search it, **and even ask an LLM to answer using the results** — all inside the database. It's open source, so you can run it free on your own machine or pay for their cloud.

> 🧒 **Everyday analogy — a self-checkout that also cooks.**
> Pinecone is a fridge: you store prepared meals (vectors) and grab them later. Weaviate is a fridge with a **built-in chef**: you can put in raw ingredients (text), and it will prep (embed), organize (index), retrieve, and even cook a finished dish (generate an answer) for you. More moving parts, but a lot done in one place.

> 💡 **Punchline:** Weaviate = open-source vector DB with a typed schema, optional built-in embedding + generation modules, and excellent hybrid search. "Batteries included," self-hostable.

---

## 1. Why This Matters

- 🆓 **Open source + self-hostable.** Run it free via Docker, or use Weaviate Cloud. No hard lock-in — your data, your servers if you want.
- 🧬 **Schema-first & typed.** You define classes/collections with typed properties — closer to how backend engineers think (like an ORM model).
- 🔌 **Modules.** Pluggable **vectorizers** (OpenAI, Cohere, HuggingFace, local) and **generative** modules (RAG built into the query) reduce glue code.
- 🔎 **Best-in-class hybrid search.** Dense + BM25 keyword fusion is a core, well-tuned feature.

> 🔑 **Weaviate's identity: open-source, schema-driven, and "do more inside the DB" (embed + retrieve + generate).**

---

## 2. The Core Concept — Collections & Schema

Unlike Pinecone's schemaless records, Weaviate uses **collections** (formerly "classes") with **typed properties** and a configured **vectorizer**:

```text
Weaviate instance
└── Collection "Article"
    ├── vectorizer:  text2vec-openai          ← how to embed objects
    ├── generative:  generative-openai        ← optional: LLM for RAG answers
    └── properties:
        ├── title    : text
        ├── body     : text
        ├── category : text   (filterable)
        └── year     : int    (filterable)
    objects:
        { title:"...", body:"...", category:"news", year:2025 }   ← Weaviate auto-embeds
```

- **Collection** — a typed group of objects (think a table/model).
- **Vectorizer module** — tells Weaviate how to turn an object into a vector. With it configured, you insert *text* and Weaviate embeds automatically. (You can also `bring your own vectors`.)
- **Properties** — typed, filterable fields (the metadata).

> 💡 **The schema is the big mental shift from Pinecone.** You declare structure up front, gaining type safety and auto-vectorization at the cost of a little more setup.

---

## 3. How It Works — Modules Pipeline

```mermaid
graph LR
    A[Insert object: raw text] --> B[Vectorizer module: text2vec-openai]
    B --> C[Store vector + properties in HNSW index]
    D[Query: text or vector] --> E[Hybrid: dense + BM25]
    E --> F[Filter by properties]
    F --> G[top-k objects]
    G --> H{generative module?}
    H -->|yes| I["LLM reads results - answer"]
    H -->|no| J[Return objects]
```

The **module system** is Weaviate's defining feature: vectorization and even the final LLM generation step can run *inside* the query. One `.generate.near_text(...)` call can retrieve **and** produce a grounded answer — a complete mini-RAG without separate orchestration code.

---

## 4. The Mechanism — Hybrid Search Fusion

Weaviate fuses dense (vector) and sparse (BM25 keyword) results, typically with **Reciprocal Rank Fusion (RRF)**:

$$\text{RRF\_score}(d) = \sum_{r \in \{dense, sparse\}} \frac{1}{k + \text{rank}_r(d)}$$

where `rank_r(d)` is the document's rank in each result list and `k` is a constant (~60). An `alpha` parameter lets you weight toward vector (`alpha=1`) or keyword (`alpha=0`). This catches both *meaning* (dense) and *exact terms* like product codes (sparse) — the same hybrid idea you'll deepen in [Retrieval & Reranking](../07_RAG/04_Retrieval_And_Reranking.md).

> 🔑 **RRF needs no score normalization** — it merges by *rank position*, which is why it's robust across very different scoring scales.

---

## 5. Code Example — Weaviate (v4 Python client)

`pip install weaviate-client`. Run Weaviate locally with Docker, or use Weaviate Cloud.

```python
import weaviate
from weaviate.classes.config import Property, DataType, Configure

client = weaviate.connect_to_local()    # or connect_to_weaviate_cloud(...)

# 1) CREATE a collection with a vectorizer + generative module
client.collections.create(
    name="Article",
    vectorizer_config=Configure.Vectorizer.text2vec_openai(),     # auto-embeds text
    generative_config=Configure.Generative.openai(),              # enables RAG answers
    properties=[
        Property(name="title", data_type=DataType.TEXT),
        Property(name="body", data_type=DataType.TEXT),
        Property(name="category", data_type=DataType.TEXT),
    ],
)
articles = client.collections.get("Article")

# 2) INSERT objects (Weaviate embeds them automatically)
articles.data.insert_many([
    {"title": "Reset password", "body": "Go to settings...", "category": "account"},
    {"title": "Refund policy", "body": "30 day window...", "category": "billing"},
])

# 3) HYBRID QUERY with a filter
from weaviate.classes.query import Filter
res = articles.query.hybrid(
    query="change my login credentials",
    alpha=0.5,                                   # 0=keyword, 1=vector
    filters=Filter.by_property("category").equal("account"),
    limit=3,
)
for o in res.objects:
    print(o.properties["title"])

# 4) GENERATIVE search — retrieve AND let the LLM answer, in one call
gen = articles.generate.near_text(
    query="how do I reset my password?",
    limit=2,
    grouped_task="Answer the user's question using only these articles.",
)
print(gen.generated)        # grounded answer produced inside Weaviate

client.close()
```

> 💡 The `generate.near_text(...)` call is **RAG inside the database** — retrieval + LLM generation without writing a separate pipeline. Handy for prototypes; you'll often still want explicit control in production (see [Module 07](../07_RAG/01_RAG_Architecture.md)).

---

## 6. Common Pitfalls

- ⚠️ **Forgetting to configure the vectorizer.** No vectorizer = you must supply vectors yourself; otherwise inserts won't be searchable by text.
- ⚠️ **API key for modules.** `text2vec-openai`/`generative-openai` need an OpenAI key passed to Weaviate (header/env). Missing it = errors at insert/query time.
- ⚠️ **Schema rigidity.** Changing a property's type after creation is painful. Plan your schema; add new properties rather than mutating old ones.
- ⚠️ **Client version confusion.** The v3 and v4 Python clients have very different APIs. Use v4 (shown here) and match docs to your version.
- ⚠️ **Not calling `client.close()`.** The v4 client holds a connection; leaking it causes resource warnings.
- ⚠️ **Over-relying on in-DB generation.** Great for demos, but production RAG usually needs explicit chunking, reranking, and prompt control outside the DB.

---

## 7. When to Use / When NOT to Use

**Use Weaviate when:** ✅ you want **open source + self-host** option (no lock-in); ✅ you like a **typed schema**; ✅ you want **built-in vectorization/generation** to cut glue code; ✅ hybrid search is a priority.

**Consider alternatives when:**
- ❌ You want **zero ops, fully managed** with minimal concepts → [Pinecone](02_Pinecone.md).
- ❌ You already run **Postgres**, modest scale → [pgvector](04_Pgvector_And_Postgres.md).
- ❌ You want a **lean, ultra-fast** Rust engine with rich filtering → [Qdrant](05_Qdrant_And_Others.md).
- ❌ Tiny prototype → Chroma.

> 💡 Weaviate vs Pinecone: Weaviate = open-source, schema + modules, more in-DB power; Pinecone = managed simplicity. See [Choosing a Vector DB](06_Choosing_A_Vector_DB.md).

---

## 8. Exercises 🧪

1. **Run it.** Start Weaviate via Docker, create the `Article` collection, and insert your own documents with auto-vectorization.
2. **Hybrid sweep.** Run the same query with `alpha` = 0, 0.5, and 1. Observe how results shift from keyword to semantic.
3. **In-DB RAG.** Use `generate.near_text` to answer a question from your data. Then build the same with manual retrieval + an LLM call and compare control/quality.
4. **Filtering.** Add an `int` property (e.g., `year`) and filter with greater-than. Verify type-aware filtering works.
5. **BYO vectors.** Disable the vectorizer, embed with your own model, and insert explicit vectors. Confirm search still works.

---

## 9. Resources 🔗

- 🔗 [Weaviate Documentation](https://weaviate.io/developers/weaviate) (free) — quickstart, schema, modules.
- 🔗 [Weaviate Python Client (v4)](https://weaviate.io/developers/weaviate/client-libraries/python) (free) — current API reference.
- 🔗 [Weaviate Hybrid Search](https://weaviate.io/developers/weaviate/search/hybrid) (free) — alpha, fusion, examples.
- 🔗 [Weaviate Quickstart Tutorial](https://weaviate.io/developers/weaviate/quickstart) (free) — end-to-end in minutes.

---

➡️ **Next:** [04 · pgvector & Postgres](04_Pgvector_And_Postgres.md) — add vector search to the Postgres database you probably already run.
