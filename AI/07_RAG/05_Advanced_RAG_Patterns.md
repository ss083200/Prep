# 05 · Advanced RAG Patterns

> **Goal**: Go beyond basic "retrieve-then-generate." You'll learn the patterns that fix real failure modes — **HyDE** and query expansion (better retrieval), **RAPTOR** (hierarchical summaries), **self-RAG** and **corrective RAG (CRAG)** (the system checks itself), and **graph RAG** (reasoning over connected facts). Knowing these lets you diagnose *why* a RAG fails and pick the right fix.
> **Prerequisites**: [Retrieval & Reranking](04_Retrieval_And_Reranking.md), [RAG Architecture](01_RAG_Architecture.md). Helpful: [Prompt chaining/ReAct](../04_Prompt_Engineering/03_Advanced_Patterns.md).
> **Time**: ~50 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

Basic RAG (retrieve top chunks → answer) works surprisingly often. But it breaks in predictable ways: the query doesn't match the docs well, the answer needs info spread across many chunks, the retriever grabs irrelevant junk, or the question requires *connecting* facts. Each advanced pattern is a **targeted fix** for one of these failures — not magic, just engineering around a specific weakness.

> 🧒 **Everyday analogy — upgrading from "grab a few pages" to a real research method.**
> Basic RAG is a student who grabs the first few pages that look relevant and writes from them. The advanced patterns are study skills: rephrasing the question to find better sources (HyDE), reading chapter summaries before details (RAPTOR), double-checking that sources are actually relevant (CRAG/self-RAG), and following references between sources to connect ideas (graph RAG). Same student, much better research.

> 💡 **Punchline:** Each advanced pattern fixes a specific basic-RAG failure. Don't apply them all — diagnose the failure first ([evaluation](06_RAG_Evaluation.md)), then apply the matching pattern.

---

## 1. Why This Matters

- 🩺 **Basic RAG has known failure modes.** Poor query–document match, multi-hop questions, irrelevant retrievals, no global understanding. Each pattern targets one.
- 🎯 **Targeted, not generic.** Knowing which pattern fixes which failure saves you from blindly stacking complexity.
- 🚀 **These are what "good" RAG systems actually use.** Production systems combine several: query rewriting + hybrid + rerank + a self-check.
- 🧭 **Bridge to agents.** Self-RAG/CRAG add *decision-making* (retrieve again? is this good enough?) — the on-ramp to [agentic RAG](../08_AI_Agents/01_Agent_Fundamentals.md).

> 🔑 **First diagnose, then prescribe.** Adding RAPTOR won't fix a query-matching problem; HyDE won't fix a multi-hop reasoning problem. Match the pattern to the failure.

---

## 2. The Core Concept — Failure Modes → Patterns

```mermaid
graph TD
    A[Basic RAG failing?] --> B{What kind of failure?}
    B -->|Query doesn't match docs| C[HyDE / Query expansion / Multi-query]
    B -->|Answer needs the big picture| D[RAPTOR hierarchical summaries]
    B -->|Retrieved junk / wrong chunks| E[CRAG + Self-RAG self-checks]
    B -->|Needs connected/multi-hop facts| F[Graph RAG]
```

| Failure mode | Symptom | Pattern |
|--------------|---------|---------|
| Query–doc mismatch | short/vague query retrieves poorly | **HyDE, multi-query, query expansion** |
| No global view | "summarize the whole report" fails | **RAPTOR** (tree of summaries) |
| Irrelevant retrievals | confident answer from wrong context | **CRAG / Self-RAG** (grade & correct) |
| Multi-hop / relational | "which suppliers serve customers in region X?" | **Graph RAG** |

---

## 3. How It Works — The Patterns

### 3.1 HyDE (Hypothetical Document Embeddings)
**Problem:** a short query (*"refund window?"*) and a full document chunk live far apart in embedding space — questions and answers are phrased differently.
**Fix:** ask an LLM to *write a hypothetical answer* first, then embed **that** and search with it. The fake answer "looks like" real documents, so it retrieves better.

```text
Query: "refund window?"
 → LLM drafts: "Our refund policy allows returns within 30 days of purchase..."
 → embed the draft → search → matches the real policy chunk
```

### 3.2 Multi-Query / Query Expansion
Generate several reworded versions of the query, retrieve for each, and union the results — covering more phrasings and synonyms. Improves recall, especially for ambiguous questions.

### 3.3 RAPTOR (Recursive Abstractive Processing)
**Problem:** "summarize the whole document / what are the themes?" — answers need a *global* view, but chunks are local.
**Fix:** cluster chunks, summarize each cluster with an LLM, cluster the summaries, summarize again — building a **tree**. Retrieval can then hit leaf chunks (details) *or* higher summaries (big picture), depending on the question.

```text
Level 2:            [ Whole-doc summary ]
Level 1:       [ Section summaries ... ]
Level 0:  [ raw chunks ........................ ]   ← retrieve at any level
```

### 3.4 Self-RAG & Corrective RAG (CRAG)
**Problem:** the retriever returns irrelevant chunks and the LLM answers anyway (confidently wrong).
**Fix:** add **self-checking** steps:
- **CRAG** — a lightweight grader scores each retrieved chunk's relevance. If they're poor, it *corrects*: rewrite the query, retrieve again, or fall back to web search.
- **Self-RAG** — the model is trained/prompted to decide *whether* to retrieve, then critique its own answer for support ("is each claim grounded in the context?"), retrieving more if not.

```mermaid
graph LR
    Q[Query] --> R[Retrieve] --> G{Grade relevance}
    G -->|Good| A[Generate]
    G -->|Poor| C[Correct: rewrite query / web search] --> R
    A --> V{Answer grounded?}
    V -->|No| C
    V -->|Yes| O[Return]
```

### 3.5 Graph RAG
**Problem:** multi-hop / relational questions (*"which products from suppliers in Asia had recalls?"*) need to *connect* facts that no single chunk contains.
**Fix:** build a **knowledge graph** (entities + relationships) from the documents, and retrieve by traversing it — or combine graph traversal with vector search. Microsoft's GraphRAG also builds community summaries for global questions.

> 🔑 **Each pattern is a surgical fix.** HyDE/multi-query → better matching; RAPTOR → global understanding; CRAG/self-RAG → self-correction; graph RAG → connected reasoning.

---

## 4. The Mechanism — Why HyDE & Self-Grading Work

**HyDE** closes the **query–document distribution gap**. Embedding models place *similar text* nearby; a question and its answer are textually dissimilar even when topically identical. By generating a pseudo-answer $h$ from query $q$ and searching with $\mathbf{e}(h)$ instead of $\mathbf{e}(q)$, you search with something shaped like the target documents:

$$\text{score}(d) = \cos\big(\mathbf{e}(\underbrace{h}_{\text{hypothetical answer}}),\ \mathbf{e}(d)\big) \;>\; \cos(\mathbf{e}(q), \mathbf{e}(d))$$

⚠️ HyDE can *hallucinate* the pseudo-answer — but that's fine, because you only use it as a **search probe**, never show it to the user. The final answer still comes from *real* retrieved chunks.

**Self-grading (CRAG/self-RAG)** adds a feedback loop: an LLM/classifier judges relevance or groundedness and routes the flow (answer / re-retrieve / abstain). This is the same **reason → act → observe** loop as [ReAct](../04_Prompt_Engineering/03_Advanced_Patterns.md) — which is precisely why these patterns blur into [agents](../08_AI_Agents/01_Agent_Fundamentals.md).

---

## 5. Code Example — HyDE + a CRAG-style Relevance Grader

`pip install openai numpy`. Builds on the basic RAG from [Note 01](01_RAG_Architecture.md).

```python
from openai import OpenAI
oai = OpenAI()

def llm(prompt, system="You are concise.", **kw):
    r = oai.chat.completions.create(model="gpt-4o-mini",
        messages=[{"role": "system", "content": system},
                  {"role": "user", "content": prompt}], **kw)
    return r.choices[0].message.content

# --- HyDE: search with a hypothetical answer instead of the raw query ---
def hyde_query(question):
    draft = llm(f"Write a short, plausible passage answering: {question}")
    return draft            # embed THIS for retrieval (probe only; never shown)

# --- CRAG-style grader: is this chunk actually relevant? ---
def grade(question, chunk):
    verdict = llm(
        f"Question: {question}\nChunk: {chunk}\n"
        "Is the chunk relevant to answering the question? Reply only 'yes' or 'no'.")
    return verdict.strip().lower().startswith("yes")

def corrective_rag(question, retrieve):
    probe = hyde_query(question)               # 1) HyDE-improved retrieval
    chunks = retrieve(probe, k=5)
    good = [c for c in chunks if grade(question, c)]   # 2) grade & filter
    if not good:                               # 3) correct: rewrite & retry
        rewritten = llm(f"Rewrite this query to be clearer for search: {question}")
        good = [c for c in retrieve(rewritten, k=5) if grade(question, c)]
    if not good:
        return "I don't have enough information to answer that."
    context = "\n".join(f"- {c}" for c in good)
    return llm(f"Answer using ONLY:\n{context}\n\nQuestion: {question}")
```

> 💡 This is "agentic RAG" in miniature: the system *transforms the query*, *grades its own retrievals*, and *retries or abstains*. Frameworks like LangGraph/LlamaIndex implement these loops robustly — see [Module 09](../09_Orchestration_And_Frameworks/01_Framework_Landscape.md).

---

## 6. Common Pitfalls

- ⚠️ **Pattern soup.** Stacking HyDE + RAPTOR + graph + self-RAG without diagnosing inflates cost/latency for little gain. Add one fix per identified failure.
- ⚠️ **HyDE on factual-precision queries.** A hallucinated probe can drift for exact-fact lookups; pair with hybrid/keyword search and never expose the draft.
- ⚠️ **Self-grading cost.** Every grade/critique is an extra LLM call. Budget latency and money; use a small/cheap grader model.
- ⚠️ **RAPTOR build cost.** Summarizing recursively over a huge corpus is expensive and must be rebuilt on updates. Worth it mainly for global-understanding needs.
- ⚠️ **Graph RAG complexity.** Extracting a quality knowledge graph is hard and costly. Use only when questions are genuinely relational/multi-hop.
- ⚠️ **No evaluation.** You can't tell if a pattern helped without measuring ([Note 06](06_RAG_Evaluation.md)). Always A/B against basic RAG.

---

## 7. When to Use / When NOT to Use

| Use this pattern... | ...when you see this failure |
|---------------------|------------------------------|
| **HyDE / multi-query** | short/vague queries retrieve poorly; recall is low |
| **RAPTOR** | "summarize / overall themes / cross-section" questions fail |
| **CRAG / Self-RAG** | confident answers from irrelevant context; need to abstain safely |
| **Graph RAG** | multi-hop, relational questions spanning many docs |

**Stick with basic RAG when:** ❌ it already passes your evals; ❌ corpus is small/clean; ❌ you haven't measured a specific failure. **Simplicity is a feature** — most apps never need graph RAG.

> 💡 **Golden rule:** measure → identify the failure mode → apply the *one* matching pattern → re-measure. Resist adding complexity that your evaluations don't justify.

---

## 8. Exercises 🧪

1. **HyDE A/B.** Retrieve for 10 short queries with raw-query vs HyDE-probe. Compare whether the gold chunk is retrieved.
2. **Multi-query.** Generate 3 paraphrases per query, union the retrievals, and measure recall improvement.
3. **CRAG loop.** Implement the §5 `corrective_rag`. Feed it a question your corpus *can't* answer and confirm it abstains instead of hallucinating.
4. **RAPTOR-lite.** Cluster 50 chunks, summarize each cluster, and answer a "what are the main themes?" question from summaries vs raw chunks. Compare.
5. **Diagnose-then-fix.** Take 10 failing questions, label each failure mode (match / global / irrelevant / multi-hop), and pick the right pattern for each.

---

## 9. Resources 🔗

- 🔗 [HyDE paper (Gao et al., 2022)](https://arxiv.org/abs/2212.10496) (free) — precise hypothetical-document method.
- 🔗 [RAPTOR paper (2024)](https://arxiv.org/abs/2401.18059) (free) — recursive summary trees.
- 🔗 [Self-RAG](https://arxiv.org/abs/2310.11511) & [CRAG](https://arxiv.org/abs/2401.15884) (free) — self-checking RAG.
- 🔗 [Microsoft GraphRAG](https://github.com/microsoft/graphrag) (free, OSS) — graph-based RAG implementation.

---

➡️ **Next:** [06 · RAG Evaluation](06_RAG_Evaluation.md) — how to measure whether any of this actually works: faithfulness, answer relevance, context precision/recall.
