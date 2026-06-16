# 03 · Chunking Strategies

> **Goal**: Learn how to split documents into the right-sized, semantically coherent pieces ("chunks") for retrieval. You'll understand fixed, recursive, document-based, semantic, and agentic chunking, plus chunk size, overlap, and the new "contextual" trick — one of the highest-leverage knobs in all of RAG.
> **Prerequisites**: [RAG Architecture](01_RAG_Architecture.md), [Data Ingestion Pipeline](02_Data_Ingestion_Pipeline.md).
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

You can't embed a whole 50-page document as one vector — it would blur every topic into mush, and you'd retrieve the entire book to answer one small question. So you **chunk**: cut documents into bite-sized pieces, embed each one, and retrieve only the relevant pieces. *How* you cut matters enormously.

> 🧒 **Everyday analogy — slicing a loaf of bread.**
> One giant uncut loaf is useless for making a sandwich. Slice it too thin and the filling falls through; too thick and you can't bite it. **Chunking is slicing your documents** so each slice is the right size to be useful on its own — not so big it's unwieldy, not so small it loses meaning. And you want to slice *between* sandwiches, not through the middle of one.

> 💡 **Punchline:** Chunking = splitting documents into retrievable units. Cut at natural boundaries (paragraphs, sections), pick a sensible size with a little overlap, and never split mid-idea. It's deceptively impactful — bad chunking is the #2 cause of bad RAG (after bad ingestion).

---

## 1. Why This Matters

- 🎯 **Retrieval granularity.** You retrieve *chunks*, not documents. A chunk is the unit of "relevant context" — its boundaries decide what the LLM sees.
- 🧠 **Semantic coherence.** A chunk that contains one complete idea embeds cleanly; a chunk split across two topics embeds as a muddle and matches poorly.
- 💰 **Cost & focus.** Smaller, on-point chunks mean fewer tokens and less noise in the prompt.
- 📉 **It's a top failure cause.** "Relevant info exists but isn't retrieved" is often a chunking problem — the answer got split across a boundary or buried in a giant chunk.

> 🔑 **A chunk should ideally contain one self-contained idea.** Embeddings represent *meaning*; a chunk mixing two ideas has a fuzzy, unhelpful vector.

---

## 2. The Core Concept — Size & Overlap

Two universal dials, regardless of strategy:

- **Chunk size** — how much text per chunk (measured in **tokens**, not characters). Typical RAG: ~200–800 tokens.
  - Too **big** → dilutes relevance, wastes tokens, "lost in the middle."
  - Too **small** → loses surrounding context, fragments ideas.
- **Overlap** — repeat the last N tokens of one chunk at the start of the next (e.g., 10–20%), so an idea spanning a boundary isn't cut in half.

```text
Document:  [.... sentence A | sentence B | sentence C | sentence D ....]
size=2, overlap=1:
   Chunk 1: [A B]
   Chunk 2:   [B C]      ← B repeated (overlap) preserves continuity
   Chunk 3:     [C D]
```

> 💡 **Sensible defaults to start:** ~300–500 tokens with ~50–100 token overlap. Then *tune by evaluating* ([Note 06](06_RAG_Evaluation.md)) — the best size depends on your documents and questions.

---

## 3. How It Works — The Strategy Ladder

From simplest/crudest to smartest/most expensive:

```mermaid
graph TD
    A[1 Fixed-size: cut every N tokens] --> B[2 Recursive: split on separators, respect structure]
    B --> C[3 Document-based: by headings/sections/code units]
    C --> D[4 Semantic: split where meaning shifts]
    D --> E[5 Agentic/contextual: LLM-assisted boundaries + summaries]
```

1. **Fixed-size** — cut every N tokens. Simple, fast, structure-blind; happily slices mid-sentence. Baseline only.
2. **Recursive character/token splitting** — try to split on a hierarchy of separators (`\n\n` → `\n` → `. ` → ` `) so chunks end at paragraph/sentence boundaries when possible. **The pragmatic default** (LangChain's `RecursiveCharacterTextSplitter`).
3. **Document-based** — split along the document's own structure: Markdown headings, HTML sections, slides, or **code** by function/class (using `tree-sitter`). Respects natural units.
4. **Semantic chunking** — embed sentences and start a new chunk where the topic *shifts* (a drop in similarity between consecutive sentences). Boundaries follow meaning, not characters.
5. **Agentic / contextual** — use an LLM to decide boundaries and/or prepend a short context blurb to each chunk (e.g., "This is from the refund policy section of..."). Best quality, highest cost.

> 🔑 **Start with recursive splitting; reach for document-based when your docs have clear structure (Markdown, code); try semantic/contextual when evaluation shows retrieval is missing.** Don't jump to fancy methods before measuring.

---

## 4. The Mechanism — Semantic & Contextual Chunking

**Semantic chunking** uses embedding similarity to find topic boundaries. For consecutive sentences $s_i, s_{i+1}$:

$$\text{break here if } \cos(\mathbf{e}_i, \mathbf{e}_{i+1}) < \tau$$

i.e., when the meaning between adjacent sentences diverges past a threshold $\tau$ (often set at a percentile of all adjacent similarities), start a new chunk. Boundaries land where the subject actually changes.

**Contextual retrieval** (Anthropic, 2024) tackles a key flaw: a chunk like *"It must be at least 12 characters."* is useless out of context — *what* must be? The fix: prepend an LLM-generated context line to each chunk **before embedding**:

```text
Original chunk:   "It must be at least 12 characters."
Contextualized:   "From the Account Security section about passwords:
                   It must be at least 12 characters."
```

Now the chunk embeds (and retrieves) correctly because the missing subject is restored. This measurably cuts retrieval failures.

> 🔑 **The "orphan chunk" problem** — pronouns/references that point outside the chunk ("it", "this", "the above") — is one of chunking's biggest hidden failures. Overlap helps a little; contextual chunking helps a lot.

---

## 5. Code Example — Recursive + Semantic-ish Chunking

`pip install langchain-text-splitters tiktoken`.

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

text = open("user_manual.txt").read()

# --- Recursive splitting (the pragmatic default) ---
splitter = RecursiveCharacterTextSplitter(
    chunk_size=400, chunk_overlap=60,            # measured in characters here
    separators=["\n\n", "\n", ". ", " ", ""],    # try paragraph → sentence → word
)
chunks = splitter.split_text(text)
print(len(chunks), "chunks; first:", chunks[0][:120])
```

A minimal **semantic** splitter from scratch (split where adjacent sentences diverge):

```python
import numpy as np
from openai import OpenAI
oai = OpenAI()

def embed(texts):
    r = oai.embeddings.create(model="text-embedding-3-small", input=texts)
    return np.array([d.embedding for d in r.data])

def semantic_chunks(sentences, pct=20):
    e = embed(sentences)
    sims = [float(e[i] @ e[i+1] /                       # cosine (vectors ~unit norm)
            (np.linalg.norm(e[i]) * np.linalg.norm(e[i+1])))
            for i in range(len(sentences) - 1)]
    threshold = np.percentile(sims, pct)               # break at low-similarity points
    chunks, cur = [], [sentences[0]]
    for i, s in enumerate(sims):
        if s < threshold:                              # topic shift → new chunk
            chunks.append(" ".join(cur)); cur = []
        cur.append(sentences[i + 1])
    chunks.append(" ".join(cur))
    return chunks
```

> 💡 The recursive splitter covers 80% of real projects with near-zero cost. Add semantic/contextual chunking only when [evaluation](06_RAG_Evaluation.md) shows retrieval is missing relevant content.

---

## 6. Common Pitfalls

- ⚠️ **Measuring size in characters, not tokens.** Models and costs are token-based. A "1000-char" chunk varies wildly in tokens across languages/code.
- ⚠️ **No overlap.** An idea split exactly at a boundary becomes unretrievable. Add 10–20% overlap.
- ⚠️ **Chunks too large.** Stuffing a whole page per chunk dilutes the embedding and buries the answer. Smaller + focused usually wins.
- ⚠️ **Ignoring document structure.** Fixed-size cutting through Markdown headings or mid-function (code) destroys meaning. Use structure-aware splitting.
- ⚠️ **Orphan chunks.** Chunks full of "it/this/the above" with no antecedent retrieve poorly. Consider contextual chunking.
- ⚠️ **One size for all content.** Code, prose, tables, and chat logs want different strategies. Route by type.
- ⚠️ **Never re-tuning.** Chunking isn't set-and-forget; revisit it when adding new document types.

---

## 7. When to Use / When NOT to Use (Strategy Picker)

| Situation | Strategy |
|-----------|----------|
| Quick baseline / mixed unknown docs | **Recursive** (default) |
| Markdown / HTML with clear headings | **Document-based** (split on headings) |
| Source code | **Document-based** by function/class (`tree-sitter`) |
| Long prose where topics drift | **Semantic** chunking |
| High-value corpus, retrieval still missing | **Contextual / agentic** (LLM-assisted) |
| Tables | keep each table (or row group) intact; don't split mid-table |

**Don't bother with fancy chunking when:** ❌ documents are short and uniform; ❌ you haven't measured retrieval yet (tune the simple knobs first); ❌ the corpus is tiny (just retrieve whole docs).

> 💡 **Order of operations:** recursive split → evaluate → tune size/overlap → upgrade strategy only if evaluation demands it. Chunking is empirical; let metrics, not vibes, drive it.

---

## 8. Exercises 🧪

1. **Size sweep.** Chunk one document at sizes 128/256/512/1024 tokens (overlap 10%). Run the same 5 questions through RAG and compare answer quality.
2. **Overlap test.** Pick a fact that sits near a chunk boundary. Chunk with 0% vs 20% overlap and show how retrieval changes.
3. **Structure-aware.** Split a Markdown doc with a recursive splitter vs a heading-based one. Compare chunk coherence.
4. **Semantic boundaries.** Run the §5 `semantic_chunks` on a multi-topic article. Do the breaks land at real topic shifts?
5. **Contextual fix.** Find an "orphan chunk" (full of unresolved "it/this"). Manually prepend a context line, re-embed, and show retrieval improves for a relevant query.

---

## 9. Resources 🔗

- 🔗 [Pinecone — Chunking Strategies](https://www.pinecone.io/learn/chunking-strategies/) (free) — practical overview of approaches.
- 🔗 [LangChain Text Splitters](https://python.langchain.com/docs/concepts/text_splitters/) (free) — recursive, token, code, semantic splitters.
- 🔗 [Anthropic — Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval) (free) — the contextual-chunk technique with results.
- 🔗 [Greg Kamradt — 5 Levels of Text Splitting](https://github.com/FullStackRetrieval-com/RetrievalTutorials) (free) — excellent hands-on notebook.

---

➡️ **Next:** [04 · Retrieval & Reranking](04_Retrieval_And_Reranking.md) — dense vs sparse vs hybrid search, and using cross-encoders to reorder results for precision.
