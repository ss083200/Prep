# 01 · LangChain

> **Goal**: Understand what LangChain is, the problem it solves, and its modern core — **LCEL** (LangChain Expression Language) and **Runnables** — so you can compose prompts, models, retrievers, and parsers into pipelines (chains) with streaming, batching, and async for free. You'll also see the wider ecosystem (LangChain, LangGraph, LangSmith) and when *not* to reach for it.
> **Prerequisites**: [LLM APIs](../05_LLM_APIs_And_Integration/01_OpenAI_API_Mastery.md), [Prompt Engineering](../04_Prompt_Engineering/01_Prompting_Fundamentals.md), [RAG Architecture](../07_RAG/01_RAG_Architecture.md).
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

When you build LLM apps, you keep wiring the same pieces together: take some input → format a prompt → call a model → parse the output → maybe feed it to the next step. Doing this by hand for every app means lots of repetitive glue code. **LangChain** is a library of standard, swappable building blocks (prompts, models, retrievers, parsers) plus a way to **snap them together into a pipeline** — so you write the *recipe*, not the plumbing.

> 🧒 **Everyday analogy — LEGO for LLM apps.**
> Instead of carving each toy part from scratch, LEGO gives you standard bricks that all click together the same way. LangChain gives you standard "bricks" (a prompt brick, a model brick, a parser brick) that all share the same connectors, so you can click them into a pipeline — and swap one model brick for another without rebuilding the whole toy.

> 💡 **Punchline:** LangChain's modern heart is the **Runnable** interface and **LCEL**: every component speaks the same `invoke / stream / batch` language, and you compose them with the pipe operator `|` — e.g. `prompt | model | parser`. Compose once, get streaming, batching, and async automatically.

---

## 1. Why This Matters

- 🔌 **Standard interfaces.** Swap OpenAI for Claude, or Chroma for Pinecone, by changing one line — components share a common API.
- 🧱 **Composability.** Build complex flows (RAG, agents, multi-step chains) by piping small pieces, instead of bespoke glue.
- 🎁 **Free cross-cutting features.** Compose with LCEL and you get **streaming**, **batching**, **async**, and **retries** without extra code.
- 🌐 **Huge ecosystem.** Hundreds of integrations (models, vector stores, loaders, tools) + sibling tools [LangGraph](03_LangGraph.md) (stateful agents) and LangSmith (tracing/eval).

> 🔑 **LangChain's value is standardization + composition.** Its biggest risk is the same as any framework: extra abstraction layers you must learn and debug (covered in [Building Without Frameworks](04_Building_Without_Frameworks.md)).

---

## 2. The Core Concept — The Runnable

Everything composable in modern LangChain implements the **`Runnable`** interface. A Runnable is any object with a standard set of methods:

| Method | Does | Use when |
|--------|------|----------|
| `invoke(input)` | run once, return output | single request |
| `stream(input)` | yield output tokens as they arrive | streaming UIs |
| `batch([inputs])` | run many in parallel | bulk processing |
| `ainvoke` / `astream` / `abatch` | async versions | concurrent servers |

Because **prompts, chat models, output parsers, retrievers, and tools are all Runnables**, they share this interface — and anything you compose from them is *also* a Runnable with all the same methods.

```text
PromptTemplate  ─┐
ChatModel       ─┼─ all implement Runnable (invoke/stream/batch/async)
OutputParser    ─┤
Retriever       ─┘
   ↓ compose with |
   chain          ─ also a Runnable
```

> 💡 **One interface to learn.** Master `invoke / stream / batch` once and you know how to drive *every* LangChain component and every chain you build.

---

## 3. How It Works — LCEL & The Pipe Operator

**LCEL (LangChain Expression Language)** lets you compose Runnables with the pipe `|`, just like Unix pipes: the output of the left becomes the input of the right.

```mermaid
graph LR
    I[input dict] --> P[PromptTemplate]
    P --> M[ChatModel]
    M --> O[OutputParser]
    O --> R[final result]
```

```python
chain = prompt | model | parser
chain.invoke({"topic": "vector databases"})
```

This reads top-to-bottom: fill the prompt → send to model → parse the reply. The composed `chain` is itself a Runnable, so `chain.stream(...)` streams and `chain.batch([...])` parallelizes — **for free**.

Two helpers make non-linear flows possible:
- **`RunnableParallel`** (or a plain dict) — run several Runnables on the same input simultaneously and collect results into a dict.
- **`RunnablePassthrough`** — pass the input through unchanged (or augment it), useful for carrying the original question alongside retrieved context.

```mermaid
graph LR
    Q[question] --> PAR{RunnableParallel}
    PAR -->|context| RET[retriever]
    PAR -->|question| PASS[passthrough]
    RET --> PR[prompt]
    PASS --> PR
    PR --> LLM[model] --> ANS[answer]
```

> 🔑 **LCEL = declarative dataflow.** You describe *what flows where* with `|` and parallel blocks; LangChain handles execution, streaming, batching, and async under the hood.

---

## 4. The Mechanism — Anatomy of an LCEL RAG Chain

A retrieval chain shows why parallel + passthrough matter: the prompt needs **both** retrieved context **and** the original question.

```text
{"question": "..."}
        │
        ├──────────────► retriever ──► docs ──► (format) ──► context ─┐
        │                                                             ├─► prompt ─► model ─► parser ─► answer
        └──────────────► passthrough ──────────────► question ───────┘
```

The two branches run in parallel (`RunnableParallel`): one fetches context, the other carries the question forward. Their outputs merge into the prompt's two variables. Everything after is a straight pipe. This single declarative object then supports `.invoke`, `.stream`, `.batch`, and async — the same RAG pipeline you built by hand in [Module 07](../07_RAG/01_RAG_Architecture.md), expressed as composable bricks.

> 💡 **The same dataflow you'd write manually, but reusable and instrumented.** Swap the retriever or model and the rest is untouched.

---

## 5. Code Example — LCEL Chain + RAG

`pip install langchain langchain-openai langchain-chroma`.

```python
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnableParallel, RunnablePassthrough
from langchain_chroma import Chroma

# --- 1. Basic LCEL chain: prompt | model | parser ---
model  = ChatOpenAI(model="gpt-4o-mini")
prompt = ChatPromptTemplate.from_template("Explain {topic} in one sentence.")
chain  = prompt | model | StrOutputParser()      # composed Runnable

print(chain.invoke({"topic": "embeddings"}))      # run once
for tok in chain.stream({"topic": "RAG"}):         # streaming — free!
    print(tok, end="", flush=True)
print(chain.batch([{"topic": "ANN"}, {"topic": "BM25"}]))  # parallel — free!

# --- 2. RAG chain with parallel context + passthrough ---
store = Chroma(embedding_function=OpenAIEmbeddings(model="text-embedding-3-small"))
store.add_texts(["LangChain composes Runnables with the pipe operator."])
retriever = store.as_retriever(search_kwargs={"k": 2})

def format_docs(docs):                              # join retrieved chunks
    return "\n\n".join(d.page_content for d in docs)

rag_prompt = ChatPromptTemplate.from_template(
    "Answer using only this context:\n{context}\n\nQuestion: {question}")

rag_chain = (
    RunnableParallel(                               # two branches run together
        context=retriever | format_docs,           #   fetch + format docs
        question=RunnablePassthrough(),             #   carry the question
    )
    | rag_prompt | model | StrOutputParser()        # then a straight pipe
)

print(rag_chain.invoke("How does LangChain compose components?"))
```

> 💡 Note the pattern: a **dict/`RunnableParallel`** builds the prompt's inputs, then `| prompt | model | parser` finishes the flow. This is the canonical LCEL RAG shape you'll see everywhere.

---

## 6. Common Pitfalls

- ⚠️ **Confusing legacy `Chain` classes with LCEL.** Old `LLMChain` / `RetrievalQA` are deprecated; build with **LCEL + Runnables**. Tutorials online are often outdated.
- ⚠️ **Over-abstracting simple tasks.** For one prompt→model call, the framework adds little. Don't reach for LangChain just to call an API once.
- ⚠️ **Debugging opacity.** When something breaks deep in a chain, stack traces span many layers. Use **LangSmith tracing** (or `.invoke` on sub-parts) to see intermediate values.
- ⚠️ **Version churn.** LangChain's API moves fast; pin versions and check the docs match your installed version (`langchain-core` vs `langchain`).
- ⚠️ **Forgetting outputs are Runnables too.** People rebuild streaming/batching by hand — the composed chain already supports `.stream`/`.batch`.
- ⚠️ **Mismatched input/output shapes.** A parser expecting a string but fed a message object errors. Know what each Runnable consumes and emits.

---

## 7. When to Use / When NOT to Use

**Use LangChain when:** ✅ you want **swappable** model/vector-store integrations; ✅ you're composing **multi-step** flows (RAG, tool chains); ✅ you value the **ecosystem** (loaders, LangSmith tracing, LangGraph); ✅ prototyping fast across providers.

**Reach for less when:** ❌ a **single API call** does the job — raw SDK is clearer; ❌ you need **full control / minimal dependencies** in production-critical paths (see [Building Without Frameworks](04_Building_Without_Frameworks.md)); ❌ the abstraction obscures more than it saves.

> 🔑 **LangChain shines for composition and integration breadth; it costs you an abstraction layer.** Use it where composition pays off, drop to raw SDKs where it doesn't. For **stateful, cyclic agents**, graduate to [LangGraph](03_LangGraph.md); for **data-centric RAG**, compare [LlamaIndex](02_LlamaIndex.md).

---

## 8. Exercises 🧪

1. **Pipe basics.** Build `prompt | model | StrOutputParser()` and call `.invoke`, `.stream`, and `.batch`. Confirm streaming and batching work with no extra code.
2. **Swap the model.** Change `ChatOpenAI` to `ChatAnthropic` (`pip install langchain-anthropic`). Note how little else changes.
3. **RAG chain.** Reproduce the §5 RAG chain with your own 3–4 documents. Inspect intermediate context by invoking `retriever | format_docs` alone.
4. **Parallel outputs.** Use `RunnableParallel` to get *both* a summary and a translation of the same input in one call.
5. **Trace it.** Sign up for LangSmith (free tier), set the env vars, and view a trace of your RAG chain's intermediate steps.

---

## 9. Resources 🔗

- 🔗 [LangChain Docs — Introduction](https://python.langchain.com/docs/introduction/) (free) — official, covers LCEL & Runnables.
- 🔗 [LCEL Conceptual Guide](https://python.langchain.com/docs/concepts/lcel/) (free) — why and how the pipe composition works.
- 🔗 [LangChain Academy](https://academy.langchain.com/) (free) — short courses including LangGraph.
- 🔗 [Runnable Interface Reference](https://python.langchain.com/docs/concepts/runnables/) (free) — invoke/stream/batch/async in depth.

---

➡️ **Next:** [02 · LlamaIndex](02_LlamaIndex.md) — the data-centric framework built around indices and query engines, optimized for RAG over your documents.
