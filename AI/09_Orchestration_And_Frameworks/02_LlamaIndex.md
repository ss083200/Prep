# 02 · LlamaIndex

> **Goal**: Understand LlamaIndex — the **data-centric** framework purpose-built for RAG. You'll learn its mental model (Documents → Nodes → Index → Query Engine), how its high-level API gets you a working RAG system in ~5 lines, and how its ingestion pipeline, retrievers, and query engines give you fine control. Then see how it compares to (and complements) [LangChain](01_LangChain.md).
> **Prerequisites**: [RAG Architecture](../07_RAG/01_RAG_Architecture.md), [Chunking Strategies](../07_RAG/03_Chunking_Strategies.md), [Vector DB Fundamentals](../06_Vector_Databases/01_Vector_DB_Fundamentals.md).
> **Time**: ~40 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

If [LangChain](01_LangChain.md) is "LEGO for *any* LLM app," **LlamaIndex** is the specialist toolkit for **one job done extremely well: connecting your data to an LLM** (i.e., RAG). It takes care of the whole pipeline — load your files, split them, embed them, store them, retrieve them, and answer questions over them — with sensible defaults so you can get a working "chat with your documents" system almost immediately, then peel back layers when you need control.

> 🧒 **Everyday analogy — a research librarian who builds you a custom card catalog.**
> Hand a librarian a pile of documents. They read and organize everything into an index (a card catalog), and when you ask a question they know exactly which cards to pull and summarize an answer. LlamaIndex *is* that librarian: it ingests your documents, builds the index, and answers queries over them.

> 💡 **Punchline:** LlamaIndex's mental model is a short pipeline — **Documents → Nodes (chunks) → Index → Query Engine**. The high-level API does all four in a few lines; the low-level API lets you customize every stage.

---

## 1. Why This Matters

- 📚 **RAG-first by design.** Where LangChain is general-purpose, LlamaIndex is optimized end-to-end for retrieval over your data — great defaults, less glue.
- ⚡ **Fast to a working system.** `VectorStoreIndex.from_documents(docs)` + `index.as_query_engine()` = a RAG app in ~5 lines.
- 🔌 **LlamaHub connectors.** Hundreds of data loaders (PDF, Notion, Slack, SQL, APIs) so ingestion isn't your problem.
- 🎚️ **Progressive disclosure.** Simple by default, deeply configurable (custom node parsers, retrievers, rerankers, response synthesizers) when you outgrow defaults.

> 🔑 **LlamaIndex trades generality for a polished RAG happy-path.** If your core problem is "answer questions over my documents," it's often the fastest route to quality.

---

## 2. The Core Concept — The Four Building Blocks

```mermaid
graph LR
    A[Documents<br/>raw files] --> B[Nodes<br/>chunks + metadata]
    B --> C[Index<br/>structure over nodes]
    C --> D[Query Engine<br/>retrieve + synthesize]
    D --> E[Answer]
```

| Concept | What it is | Maps to (Module 07) |
|---------|-----------|---------------------|
| **Document** | a loaded source file (text + metadata) | raw input to [ingestion](../07_RAG/02_Data_Ingestion_Pipeline.md) |
| **Node** | a chunk of a Document (+ metadata, relationships) | a [chunk](../07_RAG/03_Chunking_Strategies.md) |
| **Index** | a structure over Nodes enabling retrieval | the [vector store](../06_Vector_Databases/01_Vector_DB_Fundamentals.md) |
| **Query Engine** | retrieves relevant Nodes + synthesizes an answer | [retrieval](../07_RAG/04_Retrieval_And_Reranking.md) + generation |

The most common index is the **`VectorStoreIndex`** (embeddings + ANN search), but LlamaIndex also offers `SummaryIndex`, `KeywordTableIndex`, `PropertyGraphIndex` (graph RAG), and more — each a different way to organize Nodes for different query patterns.

> 💡 **Everything is Nodes under the hood.** Indices are just different ways to organize and retrieve the same Node objects.

---

## 3. How It Works — High-Level vs Low-Level API

LlamaIndex exposes the same pipeline at two altitudes:

**High-level (3 steps, great defaults):**
```mermaid
graph LR
    L[SimpleDirectoryReader<br/>load] --> I[VectorStoreIndex<br/>.from_documents]
    I --> Q[.as_query_engine<br/>.query]
```

**Low-level (explicit control of each stage):**
```mermaid
graph TD
    L[Loader] --> NP[Node Parser / Splitter]
    NP --> EM[Embedding model]
    EM --> VS[Vector store]
    VS --> RT[Retriever]
    RT --> RR[Node postprocessors / reranker]
    RR --> RS[Response synthesizer]
    RS --> A[Answer]
```

Key low-level objects you'll customize:
- **Node parsers / splitters** — `SentenceSplitter`, `SemanticSplitterNodeParser` (controls [chunking](../07_RAG/03_Chunking_Strategies.md)).
- **`IngestionPipeline`** — a reusable sequence of transformations (parse → metadata → embed) with caching and dedup.
- **Retrievers** — vector, BM25, or hybrid; tune `similarity_top_k`.
- **Node postprocessors** — rerankers (cross-encoder), similarity cutoffs, metadata filters.
- **Response synthesizers** — strategies to turn retrieved Nodes into an answer (`compact`, `refine`, `tree_summarize`).

> 🔑 **Start high-level to ship; drop to low-level to tune retrieval quality.** The response synthesizer choice (`refine` vs `tree_summarize`) and the reranker are where quality is won.

---

## 4. The Mechanism — Response Synthesis Strategies

A subtle LlamaIndex strength: how it turns *multiple* retrieved Nodes into *one* answer when they don't all fit in context.

| Synthesizer | How it works | Best for |
|-------------|-------------|----------|
| **`compact`** (default) | stuff as many Nodes as fit per LLM call, then combine | most cases — fewest LLM calls |
| **`refine`** | answer from Node 1, then iteratively *refine* with each next Node | high accuracy over many Nodes |
| **`tree_summarize`** | summarize Nodes in a bottom-up tree | summarization / "what does this corpus say about X" |

```text
refine:   [Node1]→draft → +[Node2]→refined → +[Node3]→final
tree:     N1 N2 N3 N4 → s(N1,N2) s(N3,N4) → s(s,s) → answer
```

This directly addresses the context-window limit from [Module 07](../07_RAG/04_Retrieval_And_Reranking.md): when retrieved context exceeds the window, the synthesizer decides *how* to combine it rather than silently truncating.

> 💡 **The synthesizer is the "generation" half of RAG made configurable.** Choosing `refine` over `compact` can rescue answers that need many sources; `tree_summarize` excels at whole-corpus questions.

---

## 5. Code Example — 5-Line RAG, Then Customized

`pip install llama-index llama-index-vector-stores-chroma`.

```python
# --- HIGH-LEVEL: a working RAG system in ~5 lines ---
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader

docs   = SimpleDirectoryReader("./my_docs").load_data()   # load every file in a folder
index  = VectorStoreIndex.from_documents(docs)            # chunk + embed + store (defaults)
engine = index.as_query_engine()                          # retriever + synthesizer
print(engine.query("What does the handbook say about refunds?"))

# --- LOW-LEVEL: control chunking, top_k, reranking, synthesis ---
from llama_index.core import Settings
from llama_index.core.node_parser import SentenceSplitter
from llama_index.core.postprocessor import SentenceTransformerRerank
from llama_index.embeddings.openai import OpenAIEmbedding
from llama_index.llms.openai import OpenAI

Settings.llm = OpenAI(model="gpt-4o-mini")
Settings.embed_model = OpenAIEmbedding(model="text-embedding-3-small")
Settings.node_parser = SentenceSplitter(chunk_size=512, chunk_overlap=50)  # chunking

index = VectorStoreIndex.from_documents(docs)             # uses Settings above

engine = index.as_query_engine(
    similarity_top_k=10,                                   # retrieve 10 candidates
    node_postprocessors=[                                  # then rerank to the best 3
        SentenceTransformerRerank(model="cross-encoder/ms-marco-MiniLM-L-6-v2", top_n=3)
    ],
    response_mode="refine",                                # synthesis strategy
)
resp = engine.query("Summarize the refund policy.")
print(resp)
for node in resp.source_nodes:                             # inspect which chunks were used
    print(node.score, node.text[:80])
```

> 💡 The retrieve-10-then-rerank-to-3 pattern is exactly the [retrieve-then-rerank](../07_RAG/04_Retrieval_And_Reranking.md) strategy — LlamaIndex makes it a one-liner via `node_postprocessors`.

---

## 6. Common Pitfalls

- ⚠️ **Staying on defaults for hard corpora.** The 5-line version is a demo, not production. Tune chunk size, `top_k`, add a reranker for real quality.
- ⚠️ **Ignoring `source_nodes`.** Always inspect which Nodes fed an answer — it's your debugging and citation handle.
- ⚠️ **Re-embedding every run.** Persist the index (`index.storage_context.persist(...)`) or use a real vector store; don't rebuild from scratch each start.
- ⚠️ **Wrong synthesizer for the task.** `compact` can miss info spread across many Nodes; use `refine`/`tree_summarize` for multi-source or summarization queries.
- ⚠️ **Mixing LlamaIndex and LangChain blindly.** They can interoperate, but pick one as the backbone to avoid confusion.
- ⚠️ **Forgetting metadata filters.** For multi-tenant or scoped retrieval, attach and filter on Node metadata (cf. [Production RAG](../07_RAG/07_Production_RAG.md)).

---

## 7. When to Use / When NOT to Use

**Use LlamaIndex when:** ✅ your app is **fundamentally RAG** (chat over docs, knowledge base Q&A); ✅ you want the **fastest path** to a tuned retrieval system; ✅ you need **many data connectors** (LlamaHub); ✅ you want built-in advanced retrieval (auto-merging, recursive, graph indices).

**Prefer alternatives when:** ❌ your app is **agent/workflow-centric**, not data-centric → [LangChain](01_LangChain.md)/[LangGraph](03_LangGraph.md); ❌ you want **minimal dependencies** and full control → [raw build](04_Building_Without_Frameworks.md); ❌ retrieval is trivial and you just need one embedding lookup.

> 🔑 **LlamaIndex = best-in-class RAG ergonomics; LangChain = broader app composition; LangGraph = stateful agents.** They overlap and interoperate — choose by where your app's center of gravity is. Many teams use LlamaIndex for retrieval *inside* a LangGraph agent.

---

## 8. Exercises 🧪

1. **5-line RAG.** Point `SimpleDirectoryReader` at a folder of your own PDFs/markdown and query it. How good are the default answers?
2. **Tune chunking.** Re-run with `chunk_size=256` vs `1024`. Compare answer quality and `source_nodes`.
3. **Add a reranker.** Insert `SentenceTransformerRerank` with `top_n=3` over `similarity_top_k=10`. Did precision improve?
4. **Synthesis modes.** Ask a question whose answer spans several documents using `compact`, then `refine`, then `tree_summarize`. Compare.
5. **Persist.** Persist the index to disk, restart your script, and load it without re-embedding.

---

## 9. Resources 🔗

- 🔗 [LlamaIndex Docs — Starter Tutorial](https://docs.llamaindex.ai/en/stable/getting_started/starter_example/) (free) — the 5-line RAG and beyond.
- 🔗 [LlamaIndex Concepts](https://docs.llamaindex.ai/en/stable/understanding/) (free) — Documents, Nodes, Indices, Query Engines explained.
- 🔗 [LlamaHub](https://llamahub.ai/) (free) — the data loader & tool registry.
- 🔗 [Response Modes Guide](https://docs.llamaindex.ai/en/stable/module_guides/deploying/query_engine/response_modes/) (free) — compact/refine/tree_summarize in depth.

---

➡️ **Next:** [03 · LangGraph](03_LangGraph.md) — when your flow needs *loops, state, and control* (real agents), graph-based orchestration beats linear chains.
