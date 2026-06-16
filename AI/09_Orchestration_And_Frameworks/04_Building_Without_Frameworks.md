# 04 · Building Without Frameworks

> **Goal**: Learn when **raw API calls + your own thin abstractions** beat frameworks like [LangChain](01_LangChain.md), [LlamaIndex](02_LlamaIndex.md), or [LangGraph](03_LangGraph.md) — and how to build a clean, framework-free RAG and agent loop. The point isn't anti-framework dogma; it's *informed choice*: knowing what frameworks hide so you can decide when that abstraction helps and when it hurts.
> **Prerequisites**: [OpenAI API](../05_LLM_APIs_And_Integration/01_OpenAI_API_Mastery.md), [RAG Architecture](../07_RAG/01_RAG_Architecture.md), [Agent Fundamentals](../08_AI_Agents/01_Agent_Fundamentals.md).
> **Time**: ~40 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

Frameworks are like a meal-kit delivery: ingredients pre-measured, recipe simplified — fast and convenient. But sometimes you just want to fry an egg, and unboxing a meal kit for that is *more* work, not less. Under the hood, an LLM app is shockingly simple: it's **HTTP calls to an API** that returns text. A RAG system is "search, then call the API with the results in the prompt." An agent is "call the API in a loop and run the tools it asks for." You can write all of that yourself in surprisingly little code — and sometimes that's the *better* engineering choice.

> 🧒 **Everyday analogy — cooking from scratch vs a meal kit.**
> A meal kit (framework) saves time when the dish is complex and you're new to it. But for a simple dish, or when you want exact control over every ingredient, cooking from scratch (raw API) is faster, cheaper, and you understand exactly what's in it. A good cook knows *when* to use each.

> 💡 **Punchline:** Under every framework is just `client.chat.completions.create(...)` in a loop. Frameworks trade **control and transparency** for **convenience and integrations**. When the convenience isn't worth the hidden complexity, build it yourself.

---

## 1. Why This Matters

- 🔍 **Frameworks hide complexity — including bugs.** When something breaks five abstraction layers deep, you debug *their* code, not yours.
- 🪶 **Dependencies are liabilities.** Large frameworks pull in many packages, churn their APIs, and bloat your install — risky in production-critical paths.
- 🎛️ **Full control = full understanding.** Raw code means you know exactly what prompt is sent, what's retried, and what it costs — no surprises.
- 🧠 **It demystifies AI.** Once you build RAG and an agent loop by hand, frameworks stop being magic; you can read their source and use them *better*.

> 🔑 **You can't make a good build-vs-buy decision until you know what "build" actually costs.** Spoiler: for the common cases, it's less code than you'd think.

---

## 2. The Core Concept — Frameworks Are Just Glue

Strip away the marketing and a framework provides three things:

```text
1. INTEGRATIONS  — adapters for many models / vector stores / loaders
2. ABSTRACTIONS  — Chain / Agent / Index classes that wrap common patterns
3. UTILITIES     — retries, streaming, parsing, tracing helpers
```

None of these are *fundamentally hard* — they're conveniences. The question for any project is whether those conveniences outweigh the **costs**:

| Framework gives you | Framework costs you |
|---------------------|---------------------|
| fast prototyping | a learning curve (their concepts) |
| many integrations | extra dependencies + version churn |
| pre-built patterns | abstraction you must debug through |
| community/examples | less control over exact behavior |

> 💡 **The hidden cost is *cognitive*:** to fix or extend framework behavior you must understand the framework's model *plus* the underlying API — two mental models instead of one.

---

## 3. How It Works — RAG From Scratch

A complete RAG system without any framework is four functions you already understand from [Module 07](../07_RAG/01_RAG_Architecture.md):

```mermaid
graph LR
    Q[question] --> E[embed query]
    E --> S[vector search]
    S --> P[build prompt with context]
    P --> L[call LLM API]
    L --> A[answer]
```

```python
from openai import OpenAI
import numpy as np
oai = OpenAI()

def embed(texts):
    r = oai.embeddings.create(model="text-embedding-3-small", input=texts)
    return np.array([d.embedding for d in r.data])

# tiny in-memory store (swap for a real vector DB in production)
docs = ["LangChain composes Runnables.", "Pinecone is a managed vector DB.",
        "RAG retrieves context before generating."]
doc_vecs = embed(docs)

def retrieve(query, k=2):
    qv = embed([query])[0]
    sims = doc_vecs @ qv                              # cosine (vectors are ~normalized)
    return [docs[i] for i in sims.argsort()[::-1][:k]]

def rag(question):
    context = "\n".join(retrieve(question))
    prompt = f"Answer using only this context:\n{context}\n\nQ: {question}"
    return oai.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}]).choices[0].message.content

print(rag("What is RAG?"))
```

That's a working RAG system in ~20 lines, with **zero** framework dependencies and total transparency into the prompt and cost.

> 🔑 **RAG = embed → search → stuff into prompt → call.** No framework is *required*; one only helps if you need many loaders, advanced retrieval, or rapid swapping.

---

## 4. The Mechanism — An Agent Loop From Scratch

The [agent loop](../08_AI_Agents/01_Agent_Fundamentals.md) is equally demystifiable: a `while` loop around the API's tool-calling.

```mermaid
graph TD
    A[Send messages + tool schemas] --> B{Model returns tool call?}
    B -->|yes| C[Run the tool]
    C --> D[Append result to messages]
    D --> A
    B -->|no| E[Return final answer]
```

```python
tools = [{"type": "function", "function": {
    "name": "get_weather", "description": "Weather for a city",
    "parameters": {"type": "object", "properties": {"city": {"type": "string"}},
                   "required": ["city"]}}}]

def get_weather(city): return f"22°C, sunny in {city}"

def agent(question, max_steps=5):
    messages = [{"role": "user", "content": question}]
    for _ in range(max_steps):                          # ← hard loop limit (safety)
        resp = oai.chat.completions.create(
            model="gpt-4o-mini", messages=messages, tools=tools)
        msg = resp.choices[0].message
        if not msg.tool_calls:                          # no tool → done
            return msg.content
        messages.append(msg)
        for call in msg.tool_calls:                     # run requested tools
            import json
            args = json.loads(call.function.arguments)
            result = get_weather(**args)
            messages.append({"role": "tool", "tool_call_id": call.id,
                             "content": result})
    return "Stopped: step limit reached."

print(agent("What's the weather in Tokyo?"))
```

That `while` loop with a step cap **is** a ReAct agent — the same thing [LangGraph](03_LangGraph.md) builds, minus the persistence layer. You'd add a framework when you need that persistence, branching, or many integrations — not for the loop itself.

> 💡 **Build it once by hand and the framework stops being magic.** You'll know exactly what LangGraph's nodes/edges buy you (durable state, HITL) — and what they don't.

---

## 5. Code Example — A Thin, Reusable Abstraction

The middle ground: write your *own* tiny abstractions tailored to your app, no framework needed.

```python
class LLM:
    """A 30-line wrapper giving you retries + a clean call interface."""
    def __init__(self, model="gpt-4o-mini"):
        self.client, self.model = OpenAI(), model

    def __call__(self, prompt, system="You are helpful.", **kw):
        import time
        for attempt in range(3):                        # your own retry logic
            try:
                return self.client.chat.completions.create(
                    model=self.model,
                    messages=[{"role": "system", "content": system},
                              {"role": "user", "content": prompt}],
                    **kw).choices[0].message.content
            except Exception:
                if attempt == 2: raise
                time.sleep(2 ** attempt)                 # backoff

llm = LLM()
print(llm("Summarize RAG in one line."))
# You control every line: the prompt, the retries, the cost. No hidden layers.
```

> 💡 This is often the sweet spot for production: a **handful of small, purpose-built classes** you fully understand, instead of importing a large framework for two features. You get reuse *without* the cognitive tax.

---

## 6. Common Pitfalls

- ⚠️ **Reinventing too much.** Don't hand-roll a full vector DB, a token-accurate splitter, or an eval framework — use libraries for the genuinely hard parts; build only the glue.
- ⚠️ **Skipping the boring stuff.** Frameworks handle retries, rate limits, streaming, and pagination. If you build raw, *you* must implement these ([Module 05](../05_LLM_APIs_And_Integration/06_Cost_Rate_Limits_Caching.md)).
- ⚠️ **No observability.** Frameworks bundle tracing. Rolling your own means adding logging/metrics yourself (cf. [Observability](../11_LLMOps_And_Production/02_Observability_And_Tracing.md)).
- ⚠️ **Dogmatic "no frameworks ever."** Frameworks are great for prototyping and integration-heavy apps. The goal is *informed choice*, not purity.
- ⚠️ **Copy-pasting glue everywhere.** If you find yourself repeating the same raw code, that's the signal to write a small abstraction (§5) — or adopt a framework.

---

## 7. When to Use / When NOT to Use (Build vs Buy)

**Build raw / thin abstractions when:** ✅ the app is **simple** (a few prompts, basic RAG); ✅ you need **maximum control / minimal deps** in a critical path; ✅ you want to **deeply understand** the system; ✅ framework abstractions keep **fighting** your use case.

**Use a framework when:** ✅ you need **many integrations** fast (loaders, vector stores, models); ✅ **prototyping** speed matters most; ✅ you want **pre-built complex patterns** (advanced RAG, stateful agents via [LangGraph](03_LangGraph.md)); ✅ the team already knows it.

> 🔑 **Decision rule:** start raw to learn and for simple apps; adopt a framework when integration breadth or pattern complexity makes raw code *more* work than the framework's learning curve. Many mature systems are **hybrid** — raw API calls in hot paths, a framework where its integrations genuinely save time.

```mermaid
graph TD
    A[New LLM feature] --> B{Simple? few deps?}
    B -->|yes| C[Build raw / thin wrapper]
    B -->|no| D{Need many integrations<br/>or complex patterns?}
    D -->|yes| E[Use a framework]
    D -->|no| C
```

---

## 8. Exercises 🧪

1. **Raw RAG.** Run the §3 RAG with your own documents. Print the exact prompt sent — appreciate the transparency.
2. **Raw agent.** Run the §4 agent loop. Add a second tool and confirm the loop handles multiple tool calls.
3. **Add resilience.** Extend the §5 `LLM` wrapper to also handle rate-limit (429) errors with longer backoff.
4. **Compare.** Build the *same* simple RAG in raw code and in LangChain. Compare lines of code, dependencies, and debuggability.
5. **Decide.** For a hypothetical "chat over 10k PDFs with reranking and citations" app, argue build-vs-buy using §7's rule. What would you choose and why?

---

## 9. Resources 🔗

- 🔗 [Anthropic — Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) (free) — explicitly recommends starting simple, frameworks only when they help.
- 🔗 [OpenAI API Reference](https://platform.openai.com/docs/api-reference) (free) — the primitives every framework wraps.
- 🔗 [Hamel Husain — Building LLM apps without frameworks](https://hamel.dev/) (free) — pragmatic essays on minimalism.
- 🔗 [Your own code] — re-read the framework source for the one feature you need; often you can copy just that.

---

➡️ **Next:** [05 · MCP Protocol](05_MCP_Protocol.md) — a framework-agnostic *standard* for connecting LLMs to tools and data, so integrations work across any app or framework.
