# 01 · RAG Architecture

> **Goal**: Understand Retrieval-Augmented Generation (RAG) end to end — *why* it exists, why it usually beats fine-tuning, and the full pipeline (ingest → chunk → embed → store → retrieve → augment → generate). This is the single most important backend GenAI skill, and the rest of this module zooms into each stage.
> **Prerequisites**: [Vector DB Fundamentals](../06_Vector_Databases/01_Vector_DB_Fundamentals.md), [What Are Embeddings](../03_Embeddings_And_Representations/01_What_Are_Embeddings.md), [Prompting Fundamentals](../04_Prompt_Engineering/01_Prompting_Fundamentals.md).
> **Time**: ~50 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

An LLM only knows what it saw during training. It doesn't know *your* company's docs, *today's* news, or the PDF you uploaded a minute ago. **RAG** fixes this: before the model answers, you **look up** relevant information and **paste it into the prompt**, so the model answers from real, current, specific facts instead of guessing.

> 🧒 **Everyday analogy — open-book vs closed-book exam.**
> A plain LLM is a student taking a **closed-book exam** from memory — confident, but it forgets details and sometimes makes things up. RAG turns it into an **open-book exam**: right before answering, the student flips to the exact relevant page and reads from it. Same student, far better answers — because now they're looking at the source.

> 💡 **Punchline:** RAG = "retrieve the right text, then let the LLM answer using it." It gives the model knowledge it was never trained on, reduces hallucination, and lets you cite sources — without retraining anything.

---

## 1. Why This Matters

RAG is the backbone of almost every real-world GenAI app: chatbots over company docs, customer support, search, research assistants, "chat with your PDF," coding assistants over a codebase.

- 📚 **Knowledge the model lacks.** Private docs, internal wikis, product manuals — none of it is in the base model.
- ⏱️ **Freshness.** Add a document and it's instantly usable; no retraining, no waiting.
- 🎯 **Reduced hallucination.** Grounding answers in retrieved text makes the model far less likely to invent facts.
- 🔗 **Citations & trust.** You know *which* chunks were used, so you can show sources — critical for enterprise trust.
- 💸 **Cheap to update.** Updating knowledge = updating a database row, not running a training job.

> 🔑 **RAG separates *knowledge* (in a database you control) from *reasoning/language* (in the LLM).** Update knowledge anytime without touching the model.

---

## 2. The Core Concept — RAG vs Fine-Tuning vs Long Context

Three ways to give a model new knowledge. They're often confused — here's the distinction:

| Approach | What it changes | Best for | Weakness |
|----------|-----------------|----------|----------|
| **RAG** | adds knowledge *at query time* via retrieval | factual, changing, large knowledge bases | retrieval quality is everything |
| **Fine-tuning** | adjusts the model's *weights* | teaching *style/format/behavior*, narrow skills | static knowledge, costly to update, can hallucinate facts |
| **Long context** | stuffs everything into the prompt | small, one-off document sets | expensive per call; "lost in the middle"; size limits |

> 🔑 **The big rule:** *Use **RAG** for knowledge (facts, documents). Use **fine-tuning** for behavior (tone, format, a skill). They're complementary, not competitors.* Most "the model doesn't know X" problems are **RAG** problems, not fine-tuning problems. (Deep dive: [When To Fine-Tune](../10_Fine_Tuning_Theory/01_When_To_Fine_Tune.md).)

> ⚠️ **Common beginner mistake:** trying to fine-tune a model to "memorize" company documents. Fine-tuning teaches patterns, not reliable facts — it'll blur and hallucinate them. Use RAG instead.

---

## 3. How It Works — The Two Phases

RAG has an **offline (indexing)** phase done ahead of time, and an **online (query)** phase per user question.

```mermaid
graph TD
    subgraph Offline[Indexing - done once / on update]
        A[Raw documents: PDF, HTML, DB] --> B[Load & parse]
        B --> C[Chunk into pieces]
        C --> D[Embed each chunk]
        D --> E[(Vector DB)]
    end
    subgraph Online[Query - per question]
        Q[User question] --> R[Embed question]
        R --> S[Search vector DB: top-k chunks]
        E --> S
        S --> T[Build augmented prompt:<br/>context + question]
        T --> U[LLM generates grounded answer]
        U --> V[Answer + citations]
    end
```

**Offline (indexing)** — the subject of notes [02](02_Data_Ingestion_Pipeline.md)–[03](03_Chunking_Strategies.md):
1. **Load & parse** raw sources into clean text.
2. **Chunk** long text into retrievable pieces.
3. **Embed** each chunk with an [embedding model](../03_Embeddings_And_Representations/02_Text_Embedding_Models.md).
4. **Store** vectors + text + metadata in a [vector DB](../06_Vector_Databases/01_Vector_DB_Fundamentals.md).

**Online (query)** — notes [04](04_Retrieval_And_Reranking.md)–[05](05_Advanced_RAG_Patterns.md):
5. **Embed** the user's question with the *same* model.
6. **Retrieve** the top-k most similar chunks.
7. **Augment** — build a prompt that includes the retrieved chunks as context.
8. **Generate** — the LLM answers using that context, ideally with citations.

> 💡 **"Same embedding model for indexing and querying"** is non-negotiable — query and chunk vectors must live in the same space to be comparable.

---

## 4. The Mechanism — The Augmented Prompt

The "magic" is mostly a well-structured prompt. Retrieval finds the text; the prompt tells the model to *use only that text*:

```text
SYSTEM: You are a helpful assistant. Answer ONLY using the context below.
        If the answer isn't in the context, say "I don't know." Cite sources by [n].

CONTEXT:
[1] (manual.pdf, p.4) To reset your password, go to Settings → Security...
[2] (faq.html) Passwords must be at least 12 characters...

QUESTION: How do I reset my password and what are the requirements?
```

Two things make this work:
- **Grounding instruction** — "answer only from context, else say you don't know" sharply cuts hallucination.
- **Citations** — numbering chunks lets the model (and you) attribute claims to sources.

The quality ceiling is set by retrieval: **garbage retrieved → garbage answer.** That's why most of this module is about retrieving the *right* chunks.

> 🔑 **RAG quality ≈ retrieval quality.** The LLM can only be as right as the context you hand it. "RAG isn't working" almost always means "retrieval isn't working."

---

## 5. Code Example — Minimal End-to-End RAG

A complete, runnable RAG in ~30 lines. `pip install openai chromadb`.

```python
import chromadb
from openai import OpenAI

oai = OpenAI()
def embed(texts):
    r = oai.embeddings.create(model="text-embedding-3-small", input=texts)
    return [d.embedding for d in r.data]

# ---------- OFFLINE: index some documents ----------
docs = [
    "To reset your password, go to Settings → Security → Reset Password.",
    "Passwords must be at least 12 characters and include a number.",
    "Our refund policy allows returns within 30 days of purchase.",
]
col = chromadb.Client().create_collection("kb", metadata={"hnsw:space": "cosine"})
col.add(ids=[str(i) for i in range(len(docs))], documents=docs,
        embeddings=embed(docs))

# ---------- ONLINE: answer a question ----------
def rag_answer(question, k=2):
    # 1) retrieve
    hits = col.query(query_embeddings=embed([question]), n_results=k)
    context = "\n".join(f"[{i+1}] {d}" for i, d in enumerate(hits["documents"][0]))
    # 2) augment + 3) generate
    resp = oai.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content":
             "Answer ONLY from the context. If absent, say 'I don't know.' Cite [n]."},
            {"role": "user", "content": f"CONTEXT:\n{context}\n\nQUESTION: {question}"},
        ],
    )
    return resp.choices[0].message.content

print(rag_answer("How do I reset my password and what are the rules?"))
# → grounded answer citing [1] and [2]
```

> 💡 This tiny example *is* RAG. Everything else in this module makes each step better: cleaner ingestion ([02](02_Data_Ingestion_Pipeline.md)), smarter chunking ([03](03_Chunking_Strategies.md)), stronger retrieval + reranking ([04](04_Retrieval_And_Reranking.md)), advanced patterns ([05](05_Advanced_RAG_Patterns.md)), evaluation ([06](06_RAG_Evaluation.md)), and production hardening ([07](07_Production_RAG.md)).

---

## 6. Common Pitfalls

- ⚠️ **Blaming the LLM for retrieval failures.** If the right chunk wasn't retrieved, no model can answer. Debug retrieval first.
- ⚠️ **Different embedding models for index vs query.** Vectors won't be comparable → garbage results.
- ⚠️ **No grounding instruction.** Without "answer only from context," the model reverts to its memory and hallucinates.
- ⚠️ **Chunks too big or too small.** Huge chunks dilute relevance and cost tokens; tiny chunks lose context. (See [03](03_Chunking_Strategies.md).)
- ⚠️ **Stuffing too many chunks.** More context isn't always better — "lost in the middle" and cost. Tune `k`.
- ⚠️ **Trying to fine-tune in facts.** Wrong tool; use RAG for knowledge.
- ⚠️ **No evaluation.** "Looks fine on 3 questions" isn't enough. Measure faithfulness/relevance ([06](06_RAG_Evaluation.md)).

---

## 7. When to Use / When NOT to Use

**Use RAG when:** ✅ the model needs knowledge it wasn't trained on (private/fresh/large); ✅ you need citations/traceability; ✅ knowledge changes often; ✅ you want to avoid retraining costs.

**RAG may be overkill / wrong when:**
- ❌ The knowledge is **small and static** and fits in the prompt → just include it (long context).
- ❌ You need to change **behavior/format/tone**, not knowledge → that's [fine-tuning](../10_Fine_Tuning_Theory/01_When_To_Fine_Tune.md).
- ❌ The task needs **multi-step actions/tools**, not just lookup → that's [agents](../08_AI_Agents/01_Agent_Fundamentals.md) (which often *use* RAG as one tool).
- ❌ A plain database/keyword search fully answers the need → don't add an LLM for its own sake.

> 💡 RAG, fine-tuning, and agents combine: an **agent** can call a **RAG** tool, and a **fine-tuned** model can make the generation step better. They solve different problems.

---

## 8. Exercises 🧪

1. **Run it.** Execute the §5 example. Add 10 of your own facts and ask 5 questions — including one *not* covered, and confirm it says "I don't know."
2. **Retrieval is the ceiling.** Deliberately break retrieval (`k=0` or a bad query). Watch the answer degrade. Explain why in terms of §4.
3. **RAG vs no-RAG.** Ask the same question with and without context. Compare accuracy and confidence.
4. **Decision drill.** For five scenarios (company FAQ bot; make the model write in our brand voice; chat with a 5-page PDF once; book-a-meeting assistant; answer over 1M support tickets), choose RAG / fine-tune / long-context / agent and justify.
5. **Citations.** Modify the prompt so the answer must quote the exact source line for each claim. Test that it attributes correctly.

---

## 9. Resources 🔗

- 🔗 [Original RAG paper (Lewis et al., 2020)](https://arxiv.org/abs/2005.11401) (free) — where the term comes from.
- 🔗 [Pinecone — RAG Learning Series](https://www.pinecone.io/learn/retrieval-augmented-generation/) (free) — clear, practical.
- 🔗 [LangChain RAG Tutorial](https://python.langchain.com/docs/tutorials/rag/) (free) — end-to-end with code.
- 🔗 [Anthropic — Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval) (free) — a modern technique to improve retrieval.

---

➡️ **Next:** [02 · Data Ingestion Pipeline](02_Data_Ingestion_Pipeline.md) — getting clean text out of PDFs, HTML, and code, the unglamorous step that makes or breaks RAG.
