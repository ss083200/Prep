# 01 · Project: RAG Chatbot

> **Goal**: Build a complete, working **RAG chatbot** end to end — ingest your own documents, chunk and embed them, store them in a vector DB, retrieve relevant context per question, generate grounded answers with citations, and wrap it in a deployable API + chat UI. This is the capstone of everything in [Module 06 (Vector DBs)](../06_Vector_Databases/01_Vector_DB_Fundamentals.md) and [Module 07 (RAG)](../07_RAG/01_RAG_Architecture.md).
> **Prerequisites**: [RAG Architecture](../07_RAG/01_RAG_Architecture.md), [Chunking Strategies](../07_RAG/03_Chunking_Strategies.md), [Vector DB Fundamentals](../06_Vector_Databases/01_Vector_DB_Fundamentals.md), [Streaming](../05_LLM_APIs_And_Integration/04_Streaming_And_Realtime.md).
> **Time**: ~90 min (build-along)

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

A RAG chatbot is a chatbot that answers questions **using your documents** instead of only what the model memorized during training. You give it a folder of PDFs/markdown/web pages; it reads them, remembers where everything is, and when a user asks a question it looks up the most relevant passages and writes an answer based on them — with links back to the source so you can trust it.

> 🧒 **Everyday analogy — an open-book exam helper.**
> Imagine a smart friend taking an open-book exam *with your textbook*. They don't memorize the book; instead, for each question they flip to the right pages, read them, and answer in their own words — then point at the page so you can check. That "flip to the right pages, then answer" is exactly RAG: **retrieve, then generate.**

> 💡 **Punchline:** We'll build two halves — an **offline ingestion pipeline** (documents → chunks → embeddings → vector DB, run once/when docs change) and an **online query path** (question → retrieve → augment prompt → generate → cite, run every request). Then wrap the query path in a FastAPI endpoint with streaming and a simple UI.

---

## 1. Why This Matters

- 📚 **The #1 GenAI use case.** "Chat with your docs/knowledge base/support tickets" is the most-requested business application — this is the project you'll be asked to build.
- 🧩 **It integrates everything.** Embeddings, chunking, vector search, prompt design, streaming, deployment — one project exercises the whole stack.
- ✅ **Grounded + cited = trustworthy.** Unlike a raw LLM, answers are tied to real sources, which is what makes it usable in production.
- 🚀 **A strong portfolio piece.** A deployed "chat with X" demo is the clearest proof you can ship GenAI.

> 🔑 **RAG quality ≈ retrieval quality.** Most of the effort (and most of the bugs) live in ingestion and retrieval, not in the final LLM call.

---

## 2. The Core Concept — Two Pipelines

```mermaid
graph TD
    subgraph Offline["🏗️ Offline: Ingestion (run when docs change)"]
        D[Documents<br/>PDF/MD/HTML] --> L[Load & parse]
        L --> C["Chunk<br/>~500 tokens, overlap"]
        C --> E[Embed each chunk]
        E --> V[(Vector DB<br/>+ metadata)]
    end
    subgraph Online["💬 Online: Query (run every request)"]
        Q[User question] --> QE[Embed question]
        QE --> R[Retrieve top-k similar chunks]
        V -.-> R
        R --> A[Augment prompt:<br/>context + question]
        A --> G[LLM generates<br/>grounded answer + citations]
        G --> U[Stream to user]
    end
```

> 💡 Build and test these **separately**. Get ingestion right (inspect what's stored), then build the query path against it. Debugging a mixed pipeline is much harder.

---

## 3. How It Works — Project Structure & Steps

```
rag_chatbot/
├── ingest.py        # offline: docs → vector DB
├── rag.py           # online: retrieve + generate
├── app.py           # FastAPI endpoint + streaming
├── ui.html          # minimal chat UI (optional)
├── data/            # your source documents
├── .env             # OPENAI_API_KEY
└── requirements.txt
```

**Build order:**
1. **Ingest** — load `data/`, chunk, embed, store in Chroma (local, zero-setup). Verify by running a test query and printing retrieved chunks.
2. **Retrieve + generate** — embed the question, fetch top-k, build the augmented prompt, call the LLM, return answer + sources.
3. **API** — wrap the query path in FastAPI with a streaming endpoint.
4. **UI** — a tiny HTML page that streams tokens.
5. **Deploy** — containerize and ship ([Deployment Patterns](../11_LLMOps_And_Production/03_Deployment_Patterns.md)).

We'll use **ChromaDB** (local persistent vector store) + **OpenAI** embeddings/chat to keep setup to zero infra. Swap either later behind the same interface.

> ⚠️ **Most common beginner mistake:** skipping step 1's verification. If retrieval returns junk, the LLM can't fix it. Always print the retrieved chunks first.

---

## 4. The Mechanism — The Augmented Prompt

The heart of RAG is one prompt template that injects retrieved context and instructs the model to answer **only from it** and **cite**:

```
System: You are a helpful assistant. Answer the user's question using ONLY the
context below. If the answer isn't in the context, say "I don't know." Cite
sources as [n].

Context:
[1] (source: handbook.pdf, p.3) <chunk text>
[2] (source: faq.md) <chunk text>
...

User question: <the question>
```

> 📐 **Why "only from context" matters:** it converts the model from a *memory* (which hallucinates) into a *reasoner over provided text* (which stays grounded). The "say I don't know" clause is your hallucination safety valve. Citations come free because we number the chunks and ask the model to reference them.

The retrieval step uses cosine similarity between the question embedding and chunk embeddings (see [Embeddings](../03_NLP_And_Embeddings/03_Embeddings_Deep_Dive.md)); top-k (e.g., k=4) chunks become the context.

---

## 5. Code Example — The Full Build

**`requirements.txt`**
```
openai  chromadb  fastapi  uvicorn  python-dotenv  pypdf  tiktoken
```

**`ingest.py`** — offline pipeline
```python
import os, glob, chromadb
from openai import OpenAI
from pypdf import PdfReader
oai = OpenAI()

def load_docs(folder="data"):
    docs = []
    for path in glob.glob(f"{folder}/**/*", recursive=True):
        if path.endswith(".pdf"):
            text = "\n".join(p.extract_text() or "" for p in PdfReader(path).pages)
        elif path.endswith((".md", ".txt")):
            text = open(path, encoding="utf-8").read()
        else:
            continue
        docs.append({"source": os.path.basename(path), "text": text})
    return docs

def chunk(text, size=500, overlap=50):           # ~words; use tokens in real builds
    words, out, i = text.split(), [], 0
    while i < len(words):
        out.append(" ".join(words[i:i + size]))
        i += size - overlap
    return out

def embed(texts):                                 # batch embed
    r = oai.embeddings.create(model="text-embedding-3-small", input=texts)
    return [d.embedding for d in r.data]

def main():
    client = chromadb.PersistentClient(path="./chroma_db")
    col = client.get_or_create_collection("docs")
    ids, embs, metas, txts = [], [], [], []
    for doc in load_docs():
        for j, ch in enumerate(chunk(doc["text"])):
            ids.append(f"{doc['source']}-{j}")
            txts.append(ch); metas.append({"source": doc["source"]})
    for i in range(0, len(txts), 100):            # batch to respect limits
        batch = txts[i:i+100]
        col.upsert(ids=ids[i:i+100], embeddings=embed(batch),
                   documents=batch, metadatas=metas[i:i+100])
    print(f"Ingested {len(txts)} chunks.")

if __name__ == "__main__":
    main()
```

**`rag.py`** — online retrieve + generate (with streaming)
```python
import chromadb
from openai import OpenAI
oai = OpenAI()
col = chromadb.PersistentClient(path="./chroma_db").get_or_create_collection("docs")

def retrieve(question, k=4):
    q_emb = oai.embeddings.create(model="text-embedding-3-small",
                                  input=[question]).data[0].embedding
    res = col.query(query_embeddings=[q_emb], n_results=k)
    return list(zip(res["documents"][0], res["metadatas"][0]))

def build_prompt(question, chunks):
    context = "\n".join(f"[{i+1}] (source: {m['source']}) {d}"
                        for i, (d, m) in enumerate(chunks))
    return [
        {"role": "system", "content":
         "Answer using ONLY the context. If not present, say \"I don't know.\" "
         "Cite sources as [n]."},
        {"role": "user", "content": f"Context:\n{context}\n\nQuestion: {question}"},
    ]

def answer(question, stream=True):
    chunks = retrieve(question)
    s = oai.chat.completions.create(model="gpt-4o-mini",
            messages=build_prompt(question, chunks), stream=stream)
    if stream:
        for part in s:
            tok = part.choices[0].delta.content or ""
            print(tok, end="", flush=True)
        print("\n\nSources:", {m["source"] for _, m in chunks})
    return chunks

if __name__ == "__main__":
    answer("What is the refund policy?")
```

**`app.py`** — FastAPI streaming endpoint
```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
from openai import OpenAI
from rag import retrieve, build_prompt
app, oai = FastAPI(), OpenAI()

@app.get("/chat")
def chat(q: str):
    chunks = retrieve(q)
    def gen():
        s = oai.chat.completions.create(model="gpt-4o-mini",
                messages=build_prompt(q, chunks), stream=True)
        for part in s:
            yield part.choices[0].delta.content or ""
    return StreamingResponse(gen(), media_type="text/plain")
# run:  uvicorn app:app --reload   →  GET /chat?q=your+question
```

> 💡 That's a complete RAG chatbot: `python ingest.py` once, then hit `/chat?q=...`. Add a [vector DB](../06_Vector_Databases/06_Choosing_A_Vector_DB.md) swap, [reranking](../07_RAG/04_Retrieval_And_Reranking.md), and [evaluation](../07_RAG/06_RAG_Evaluation.md) as you harden it.

---

## 6. Common Pitfalls

- ⚠️ **Garbage retrieval, blamed on the LLM.** If answers are wrong, print the retrieved chunks first — the problem is almost always upstream (chunking/embedding), not generation.
- ⚠️ **Chunks too big or too small.** Huge chunks dilute relevance; tiny chunks lose context. Start ~300–500 tokens with overlap ([Chunking](../07_RAG/03_Chunking_Strategies.md)).
- ⚠️ **No "I don't know" clause.** Without it, the model invents answers when context is missing.
- ⚠️ **Forgetting to re-ingest.** Changed docs but didn't re-run ingestion → stale answers. Automate [incremental indexing](../07_RAG/07_Production_RAG.md).
- ⚠️ **No citations.** Users can't verify; trust collapses. Always surface sources.
- ⚠️ **Stuffing too many chunks.** More context isn't better — it adds noise and cost. Tune k (often 3–6) and consider reranking.
- ⚠️ **PDF parsing assumed perfect.** Tables/columns/scans break naive extraction; inspect parsed text ([Data Ingestion](../07_RAG/02_Data_Ingestion_Pipeline.md)).

---

## 7. When to Use / When NOT to Use

| Use RAG chatbot when… | Reconsider when… |
|-----------------------|------------------|
| answers must come from *your* documents | the task is pure reasoning/creativity (no external facts) |
| the knowledge base changes often | facts are tiny & static (just put them in the prompt) |
| you need citations / auditability | you need the model to *learn a behavior/style* → [fine-tuning](../10_Fine_Tuning_Theory/01_When_To_Fine_Tune.md) |
| docs are too large to fit in context | a few pages fit in the context window → long-context prompt |

> 🔑 **Reach for RAG whenever the answer lives in a corpus too big or too fresh to memorize — and you want sources.** For everything else, simpler approaches may win.

---

## 8. Exercises 🧪

1. **Build it.** Run `ingest.py` on 3–5 of your own PDFs/markdown, then ask 5 questions via `rag.py`. Inspect the retrieved chunks each time.
2. **Add reranking.** Insert a cross-encoder reranker between retrieve and generate ([Retrieval & Reranking](../07_RAG/04_Retrieval_And_Reranking.md)). Compare answer quality.
3. **Tune k & chunk size.** Try k ∈ {2, 4, 8} and chunk sizes {200, 500, 1000}. Note the quality/cost trade-off.
4. **Conversation memory.** Add chat history so follow-ups ("what about for enterprise?") work — rewrite the follow-up into a standalone query before retrieval.
5. **Evaluate.** Build a 10-question test set with expected answers and score faithfulness + relevance ([RAG Evaluation](../07_RAG/06_RAG_Evaluation.md)).
6. **Deploy.** Containerize `app.py` and deploy it ([Deployment Patterns](../11_LLMOps_And_Production/03_Deployment_Patterns.md)); share the `/chat` link.

---

## 9. Resources 🔗

- 🔗 [LangChain — RAG tutorial](https://python.langchain.com/docs/tutorials/rag/) (free) — official build-along with retrievers and chains.
- 🔗 [ChromaDB docs](https://docs.trychroma.com/) (free) — the local vector store used here.
- 🔗 [OpenAI — Embeddings guide](https://platform.openai.com/docs/guides/embeddings) (free) — models, batching, best practices.
- 🔗 [FreeCodeCamp — Build a RAG app](https://www.freecodecamp.org/news/build-a-rag-app/) (free) — end-to-end walkthrough.

---

➡️ **Next:** [02 · Project: AI Agent](02_Project_AI_Agent.md) — go beyond Q&A to an agent that uses tools, plans multi-step tasks, and remembers across turns.
