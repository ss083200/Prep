# 05 · Memory for Agents

> **Goal**: Understand how agents *remember* — within a single task (short-term/working memory) and across sessions (long-term, episodic, semantic, procedural). You'll learn why the context window isn't enough, how RAG becomes an agent's long-term memory, and patterns like summarization, scratchpads, and memory writing/retrieval.
> **Prerequisites**: [Agent Fundamentals](01_Agent_Fundamentals.md), [RAG Architecture](../07_RAG/01_RAG_Architecture.md), [Embeddings](../03_Embeddings_And_Representations/01_What_Are_Embeddings.md).
> **Time**: ~40 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

An LLM is **stateless** — it forgets everything the moment a call ends, and even within a call it can only "see" what fits in its context window. For an agent that runs many steps or talks to a user over days, that's a problem: it would forget what it just did, or who it's talking to. **Memory** is the machinery we bolt on so an agent can remember the relevant past — both the last few steps and facts from weeks ago.

> 🧒 **Everyday analogy — your desk vs your filing cabinet.**
> Your **desk** (short-term/working memory) holds the few papers you're actively using — limited space, cleared each day. Your **filing cabinet** (long-term memory) stores everything important, far more than fits on the desk; you pull out the relevant folder when you need it. An agent works the same way: keep the active task on the "desk" (context window), and file/retrieve the rest from a "cabinet" (a database, often via RAG).

> 💡 **Punchline:** Agent memory = short-term (what's in the context window right now) + long-term (facts stored externally and *retrieved* when relevant). Long-term memory is essentially [RAG](../07_RAG/01_RAG_Architecture.md) pointed at the agent's own past.

---

## 1. Why This Matters

- 🧠 **LLMs are stateless and context-limited.** Without memory, agents repeat work, lose the thread on long tasks, and can't personalize across sessions.
- 📏 **Context windows fill up.** Long tasks and conversations overflow even large windows — and stuffing everything in is expensive and degrades quality ("[lost in the middle](../07_RAG/04_Retrieval_And_Reranking.md)").
- 👤 **Personalization needs persistence.** "Remember I'm vegetarian / my project uses Postgres" only works if the agent stores and recalls facts across sessions.
- 🔁 **Learning from experience.** Episodic memory (past attempts/outcomes) lets agents avoid repeating mistakes — the basis of [reflexion](03_Agent_Architectures.md).

> 🔑 **The context window is the agent's only "live" memory. Everything else must be stored externally and *retrieved back into the window* at the right moment.**

---

## 2. The Core Concept — Types of Memory

Borrowing from human cognition, agent memory splits into:

```text
SHORT-TERM (working)         LONG-TERM (persistent, external)
─────────────────────        ──────────────────────────────────
In the context window        Stored in a DB / vector store
Cleared each session         Survives across sessions
  • running scratchpad         • Semantic: facts ("user likes Python")
  • recent messages            • Episodic: past events ("last time, X failed")
  • current observations       • Procedural: how-to / learned skills & rules
```

| Type | Holds | Lives in | Example |
|------|-------|----------|---------|
| **Short-term / working** | the active task context | context window | the last 10 steps, current tool outputs |
| **Semantic** | facts & knowledge | vector DB / KV store | "user's company uses AWS" |
| **Episodic** | specific past experiences | vector DB | "the SQL agent failed on JOINs before" |
| **Procedural** | how to do things / rules | prompt / rules store | "always confirm before deleting" |

> 💡 **Most practical agents need two things: a managed short-term context and a semantic long-term store.** Episodic and procedural memory are powerful refinements you add as needs grow.

---

## 3. How It Works — Managing Short-Term Memory

The context window is finite, so as an agent runs you must **curate** what stays:

```mermaid
graph TD
    A[New step / message] --> B[Append to working memory]
    B --> C{Context getting full?}
    C -->|No| D[Keep full history]
    C -->|Yes| E[Compress: summarize old turns]
    E --> F[Keep: summary + recent turns + key facts]
    F --> D
```

Common strategies:
- **Full history** — keep everything (simple; only works for short tasks).
- **Sliding window** — keep the last N turns; drop the oldest (cheap; loses early context).
- **Summarization / compaction** — periodically replace old turns with an LLM-generated summary, preserving gist while freeing tokens. (This is what long-running coding agents do.)
- **Scratchpad** — a dedicated running notes area the agent reads/writes ("facts established so far"), kept across steps.

> 🔑 **Summarization is the workhorse of long-running agents:** compress the old, keep the recent verbatim, and never lose the critical facts. It trades a little detail for staying within the window.

---

## 4. The Mechanism — Long-Term Memory = RAG on the Agent's Past

Long-term memory has the same two operations as RAG, plus a *write* step:

```mermaid
graph LR
    subgraph Write[Remember]
        E1[Notable fact/event] --> E2[Embed] --> E3[(Memory store)]
    end
    subgraph Read[Recall]
        Q[Current situation] --> Q2[Embed] --> S[Search memory store]
        E3 --> S
        S --> R["Relevant memories into context"]
    end
```

1. **Write (remember)** — when something notable happens (a user preference, an outcome), store it: text + embedding + metadata (timestamp, user, type) in a [vector DB](../06_Vector_Databases/01_Vector_DB_Fundamentals.md).
2. **Read (recall)** — at each step, embed the current situation and **retrieve** the most relevant memories, injecting them into the prompt — exactly [retrieval](../07_RAG/04_Retrieval_And_Reranking.md).

The hard parts are *what* to write and *when* to forget:
- **What to store** — not every token; store salient facts/outcomes (often an LLM decides "is this worth remembering?").
- **Relevance + recency** — rank memories by similarity *and* freshness; old facts may be stale.
- **Consolidation & conflict** — merge duplicates; when a new fact contradicts an old one ("now I use Postgres, not MySQL"), update/supersede it.
- **Forgetting** — prune or down-weight stale/irrelevant memories so the store stays useful.

> 🔑 **Long-term agent memory is RAG with a write path.** If you know [Module 07](../07_RAG/01_RAG_Architecture.md), you know the retrieval half; the new skills are deciding *what to remember* and *how to forget*.

---

## 5. Code Example — Short-Term Summarization + Long-Term Vector Memory

`pip install openai chromadb`. Combines a summarizing working memory with a semantic store.

```python
import chromadb, time
from openai import OpenAI
oai = OpenAI()

def llm(msg, system="Be concise."):
    return oai.chat.completions.create(model="gpt-4o-mini",
        messages=[{"role": "system", "content": system},
                  {"role": "user", "content": msg}]).choices[0].message.content

def embed(texts):
    r = oai.embeddings.create(model="text-embedding-3-small", input=texts)
    return [d.embedding for d in r.data]

class AgentMemory:
    def __init__(self):
        self.working = []                                  # short-term: recent turns
        self.store = chromadb.Client().create_collection("ltm")  # long-term: semantic

    # --- SHORT-TERM: append, and summarize when it grows ---
    def add_turn(self, text):
        self.working.append(text)
        if len(self.working) > 8:                          # window full → compress
            summary = llm("Summarize these notes, keep key facts:\n" +
                          "\n".join(self.working[:-4]))
            self.working = [f"[summary] {summary}"] + self.working[-4:]

    # --- LONG-TERM: remember a salient fact ---
    def remember(self, fact):
        self.store.add(ids=[str(time.time())], documents=[fact],
                       embeddings=embed([fact]),
                       metadatas=[{"ts": time.time()}])

    # --- LONG-TERM: recall relevant memories for the current situation ---
    def recall(self, query, k=3):
        if self.store.count() == 0:
            return []
        return self.store.query(query_embeddings=embed([query]),
                                n_results=min(k, self.store.count()))["documents"][0]

    def context(self, query):
        mems = self.recall(query)
        return ("Relevant memories:\n" + "\n".join(f"- {m}" for m in mems) +
                "\n\nWorking notes:\n" + "\n".join(self.working))

# Usage
mem = AgentMemory()
mem.remember("The user prefers Python and uses Postgres.")
mem.add_turn("User asked to design a database schema.")
print(mem.context("What database should I use for the user's project?"))
# → recalls the Postgres preference + recent working notes, ready to prepend to a prompt
```

> 💡 This is the essence of agent memory: **summarize short-term to fit the window**, and **embed→store→retrieve long-term facts**. Libraries like Mem0, Zep, LangMem, and LangGraph's persistence layer productionize this (consolidation, recency weighting, forgetting), but the moving parts are exactly these.

---

## 6. Common Pitfalls

- ⚠️ **Stuffing everything into context.** More context isn't better — it's costly and degrades quality ("lost in the middle"). Curate; summarize; retrieve selectively.
- ⚠️ **Never summarizing.** Long tasks overflow the window and the agent loses early context. Compact old turns.
- ⚠️ **Remembering everything.** A bloated memory store retrieves noise. Store only salient facts/outcomes; prune stale ones.
- ⚠️ **No conflict resolution.** Contradictory memories ("uses MySQL" + "uses Postgres") confuse the agent. Update/supersede on conflict.
- ⚠️ **Ignoring recency.** Old memories can be stale. Weight by freshness, not just similarity.
- ⚠️ **Privacy blind spots.** Long-term memory persists user data — handle PII, consent, deletion ([GDPR](../07_RAG/07_Production_RAG.md)). A memory store is real user data.
- ⚠️ **Confusing memory with RAG knowledge.** Memory = the agent's *own* past/experience; RAG knowledge base = external *documents*. Often separate stores.

---

## 7. When to Use / When NOT to Use

| Need | Memory to add |
|------|---------------|
| Multi-step task within one run | **short-term** working memory (history/scratchpad) |
| Long task that overflows context | short-term + **summarization/compaction** |
| Personalization across sessions | **semantic** long-term (user facts/preferences) |
| Learn from past attempts | **episodic** long-term (outcomes) + [reflexion](03_Agent_Architectures.md) |
| Enforce learned rules/procedures | **procedural** (rules in prompt/store) |

**Keep memory minimal when:** ❌ the task is **single-shot** (no memory needed); ❌ a **stateless** Q&A bot suffices; ❌ persisting user data adds **privacy/compliance** burden you don't need.

> 💡 **Add the simplest memory that solves the problem.** Most agents start with just a managed context window; add a semantic store when cross-session recall or personalization becomes a real requirement.

---

## 8. Exercises 🧪

1. **Summarization window.** Run the §5 `AgentMemory`, push 20 turns, and watch compaction trigger. Verify key facts survive in the summary.
2. **Recall test.** Store 10 user preferences, then query with a related-but-not-identical situation. Did the right memories surface?
3. **Conflict.** Store "uses MySQL", later store "now uses Postgres". Add logic so `recall` prefers the newer fact. Test it.
4. **Memory vs RAG.** Build an agent with a *document* RAG store and a *separate* memory store. Show a query that needs both.
5. **Forgetting.** Add recency-weighted ranking (combine similarity with a time-decay). Compare retrieval before/after on a mix of old and new memories.

---

## 9. Resources 🔗

- 🔗 [Lilian Weng — LLM Powered Autonomous Agents (Memory)](https://lilianweng.github.io/posts/2023-06-23-agent/) (free) — memory taxonomy for agents.
- 🔗 [LangGraph Memory](https://langchain-ai.github.io/langgraph/concepts/memory/) (free) — short- vs long-term memory patterns with code.
- 🔗 [Mem0](https://github.com/mem0ai/mem0) & [Zep](https://www.getzep.com/) (free/OSS tiers) — purpose-built agent memory layers.
- 🔗 [Generative Agents paper (Park et al., 2023)](https://arxiv.org/abs/2304.03442) (free) — memory stream, reflection, retrieval by relevance+recency+importance.

---

➡️ **Next:** [06 · Agent Safety](06_Agent_Safety.md) — sandboxing, human-in-the-loop, budget/permission limits, and testing to keep autonomous agents from causing harm.
