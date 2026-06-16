# 03 · LangGraph

> **Goal**: Understand LangGraph — the framework for building **stateful, cyclic** agent applications as **graphs**. You'll learn why linear chains ([LCEL](01_LangChain.md)) can't express loops and branching, how LangGraph models your app as **nodes + edges + shared state**, and how built-in **persistence** gives you memory, human-in-the-loop, and resumable runs. This is where the [agent architectures](../08_AI_Agents/03_Agent_Architectures.md) of Module 08 become production code.
> **Prerequisites**: [LangChain](01_LangChain.md), [Agent Fundamentals](../08_AI_Agents/01_Agent_Fundamentals.md), [Agent Architectures](../08_AI_Agents/03_Agent_Architectures.md).
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

A [LangChain LCEL chain](01_LangChain.md) flows in **one direction**: input → step → step → output. But a real **agent** doesn't flow straight — it *loops*: think → use a tool → look at the result → think again → maybe try a different tool → finish. That's a cycle, and you can't draw a cycle with a straight pipe. **LangGraph** lets you draw your app as a **graph** — boxes (steps) connected by arrows (including arrows that loop back) — with a shared notepad (state) that every box can read and write.

> 🧒 **Everyday analogy — a board game with a flowchart of rules.**
> In a board game you move between squares following arrows; some squares say "go back 3 spaces" or "if you rolled doubles, take another turn." There's a shared scoreboard everyone updates. LangGraph is that board: **squares = nodes** (do something), **arrows = edges** (where to go next, possibly conditional), and the **scoreboard = state** that travels with you.

> 💡 **Punchline:** LangGraph models an app as a **state machine**: nodes mutate a shared `State`, edges (including *conditional* ones) decide what runs next, and cycles let the agent loop until done. Built-in **checkpointing** persists that state — giving you memory, pause/resume, and human approval for free.

---

## 1. Why This Matters

- 🔁 **Loops are essential to agents.** The [agent loop](../08_AI_Agents/01_Agent_Fundamentals.md) (reason → act → observe → repeat) is a cycle; linear chains can't express it. Graphs can.
- 🔀 **Conditional control flow.** "If the model called a tool, run the tool; else finish" — branching is first-class via conditional edges.
- 💾 **Persistence = real capabilities.** Checkpointing the state gives you durable **memory**, **human-in-the-loop** pauses, **time-travel** debugging, and crash-resumable runs.
- 🎛️ **Control without losing structure.** You get fine-grained control of the flow while keeping it inspectable — unlike a fully autonomous "black-box" agent.

> 🔑 **LangGraph is the right tool the moment your app needs a *loop*, *branch*, or *durable state*.** For straight-through pipelines, plain LCEL is simpler.

---

## 2. The Core Concept — State, Nodes, Edges

LangGraph has exactly three primitives:

```mermaid
graph TD
    START((START)) --> N1[Node: agent<br/>calls the LLM]
    N1 -->|conditional edge| D{tool call?}
    D -->|yes| N2[Node: tools<br/>execute tool]
    D -->|no| END((END))
    N2 -->|normal edge| N1
```

| Primitive | What it is | Analogy |
|-----------|-----------|---------|
| **State** | a shared, typed data object passed to every node; nodes return *updates* to it | the scoreboard / shared notepad |
| **Node** | a function (or Runnable) that reads State and returns a partial update | a square on the board |
| **Edge** | a connection deciding which node runs next | an arrow between squares |

- **Normal edge** — always go A → B.
- **Conditional edge** — a function inspects State and *chooses* the next node (this is how you branch and loop).
- **START / END** — special entry and exit nodes.

> 💡 **The State is the star.** Everything is "read State → do work → write a State update." Mastering what's in your State (and how updates merge) is mastering LangGraph.

---

## 3. How It Works — State Updates & Reducers

Each node returns a **partial** update; LangGraph merges it into the global State. *How* it merges is controlled by **reducers** declared in the State schema.

```python
from typing import Annotated, TypedDict
from langgraph.graph import add_messages

class State(TypedDict):
    messages: Annotated[list, add_messages]   # reducer: APPEND new messages
    step_count: int                            # default: OVERWRITE
```

- Default reducer = **overwrite** (new value replaces old).
- `add_messages` (or `operator.add`) = **append** (accumulate a list — crucial for conversation history).

```mermaid
graph LR
    S0["State: messages=[a]"] --> N["node returns messages=[b]"]
    N -->|add_messages reducer| S1["State: messages=[a, b]"]
```

The execution loop: start at START → run a node → merge its update into State → follow edges (conditional edges read the *new* State) → repeat until END. Because edges can point backward, the graph naturally **loops** until a condition routes it to END.

> 🔑 **Reducers decide whether updates *replace* or *accumulate*.** Use `add_messages` for chat history so each turn appends instead of clobbering the last.

---

## 4. The Mechanism — Persistence (Checkpointers)

Attach a **checkpointer** and LangGraph saves a snapshot of State after every step, keyed by a `thread_id`. This unlocks four big features from one mechanism:

```mermaid
graph TD
    A[Run step] --> B[Checkpointer saves State snapshot]
    B --> C{Feature}
    C --> D[Memory: resume same thread_id<br/>= conversation continuity]
    C --> E[Human-in-the-loop: interrupt,<br/>wait for approval, resume]
    C --> F[Time-travel: rewind to a<br/>past checkpoint and re-run]
    C --> G["Durability: crash - resume<br/>from last checkpoint"]
```

| Feature | How persistence enables it |
|---------|---------------------------|
| **Memory** | re-invoke with the same `thread_id` → State (incl. message history) is restored |
| **Human-in-the-loop** | `interrupt` before a sensitive node; State is saved; resume after a human approves ([Agent Safety](../08_AI_Agents/06_Agent_Safety.md)) |
| **Time-travel debugging** | inspect/replay any past checkpoint to see how the agent got somewhere |
| **Fault tolerance** | a crash mid-run resumes from the last saved checkpoint, not the beginning |

Checkpointers range from `InMemorySaver` (dev) to `SqliteSaver` / `PostgresSaver` (production).

> 💡 **One feature — checkpointing — gives you memory, HITL, debugging, and durability.** This is LangGraph's biggest practical advantage over rolling your own agent loop.

---

## 5. Code Example — A ReAct Agent as a Graph

`pip install langgraph langchain-openai`. This is the [ReAct loop](../08_AI_Agents/03_Agent_Architectures.md) as a stateful graph with memory.

```python
from typing import Annotated, TypedDict
from langgraph.graph import StateGraph, START, END, add_messages
from langgraph.checkpoint.memory import InMemorySaver
from langchain_openai import ChatOpenAI
from langchain_core.tools import tool

# --- 1. Define a tool and bind it to the model ---
@tool
def get_weather(city: str) -> str:
    """Return the current weather for a city."""
    return f"It's 22°C and sunny in {city}."

llm = ChatOpenAI(model="gpt-4o-mini").bind_tools([get_weather])

# --- 2. Define the shared State (messages accumulate via reducer) ---
class State(TypedDict):
    messages: Annotated[list, add_messages]

# --- 3. Define nodes ---
def agent(state: State):                       # the "reason" node: call the LLM
    return {"messages": [llm.invoke(state["messages"])]}

def run_tools(state: State):                    # the "act" node: execute tool calls
    last = state["messages"][-1]
    results = []
    for call in last.tool_calls:
        out = get_weather.invoke(call["args"])
        results.append({"role": "tool", "content": out, "tool_call_id": call["id"]})
    return {"messages": results}

# --- 4. Conditional edge: loop to tools, or finish ---
def should_continue(state: State):
    return "tools" if state["messages"][-1].tool_calls else END

# --- 5. Wire the graph ---
g = StateGraph(State)
g.add_node("agent", agent)
g.add_node("tools", run_tools)
g.add_edge(START, "agent")
g.add_conditional_edges("agent", should_continue, {"tools": "tools", END: END})
g.add_edge("tools", "agent")                    # loop back → cyclic!

app = g.compile(checkpointer=InMemorySaver())   # persistence = memory

# --- 6. Run with a thread_id (memory key) ---
cfg = {"configurable": {"thread_id": "user-1"}}
r1 = app.invoke({"messages": [("user", "What's the weather in Paris?")]}, cfg)
print(r1["messages"][-1].content)
# Same thread_id → remembers the prior turn:
r2 = app.invoke({"messages": [("user", "And is that warmer than London?")]}, cfg)
print(r2["messages"][-1].content)
```

> 💡 The `tools → agent` edge is the **cycle** that makes it an agent; the conditional edge is the **stop condition**; the checkpointer + `thread_id` is the **memory**. (For quick agents, `langgraph.prebuilt.create_react_agent` builds this whole graph in one call.)

---

## 6. Common Pitfalls

- ⚠️ **Forgetting the reducer.** Without `add_messages`, each node *overwrites* `messages` and you lose history. Annotate accumulating fields.
- ⚠️ **Infinite loops.** A cycle with no reachable END runs forever. Always have a conditional edge that can route to END; set a `recursion_limit`.
- ⚠️ **Reusing a `thread_id` unintentionally.** Same `thread_id` = same memory. Use distinct IDs per conversation/user, or you'll cross-contaminate state.
- ⚠️ **Bloated State.** Putting huge blobs in State makes every checkpoint heavy. Keep State lean; store large artifacts externally and reference them.
- ⚠️ **InMemorySaver in production.** It's lost on restart. Use `SqliteSaver`/`PostgresSaver` for durable memory.
- ⚠️ **Overusing LangGraph.** For a straight prompt→model→parse flow, plain [LCEL](01_LangChain.md) is simpler. Reach for LangGraph when you genuinely need loops/branches/state.

---

## 7. When to Use / When NOT to Use

**Use LangGraph when:** ✅ you're building an **agent** (reason-act loop); ✅ you need **branching / cycles / retries**; ✅ you need **durable memory, human-in-the-loop, or resumable** runs; ✅ you want **fine control** over multi-step flows while keeping them inspectable.

**Prefer simpler when:** ❌ the flow is **linear** (no loops/branches) → [LCEL](01_LangChain.md); ❌ it's **pure RAG** over docs → [LlamaIndex](02_LlamaIndex.md); ❌ you want **zero framework deps** and the agent loop is small → [build it yourself](04_Building_Without_Frameworks.md).

> 🔑 **LCEL is for pipelines; LangGraph is for state machines.** When you catch yourself wanting a loop, a branch, or "remember where we were," that's the signal to move from LCEL to LangGraph. It's the production home for [Module 08](../08_AI_Agents/03_Agent_Architectures.md)'s architectures.

---

## 8. Exercises 🧪

1. **Run the graph.** Execute the §5 agent. Confirm the second turn (same `thread_id`) remembers the first.
2. **Break memory.** Remove the `add_messages` annotation and observe history being clobbered. Restore it.
3. **Add a tool.** Add a `calculator` tool. The conditional edge should route to `tools` whenever *any* tool is called.
4. **Human-in-the-loop.** Add an `interrupt_before=["tools"]` so the graph pauses before executing tools; resume after a manual "approve."
5. **Persist for real.** Swap `InMemorySaver` for `SqliteSaver`. Restart your script and continue the same `thread_id`.

---

## 9. Resources 🔗

- 🔗 [LangGraph Docs](https://langchain-ai.github.io/langgraph/) (free) — concepts, tutorials, prebuilt agents.
- 🔗 [LangGraph Concepts: Low-Level](https://langchain-ai.github.io/langgraph/concepts/low_level/) (free) — State, nodes, edges, reducers.
- 🔗 [Persistence & Checkpointers](https://langchain-ai.github.io/langgraph/concepts/persistence/) (free) — memory, HITL, time-travel.
- 🔗 [LangChain Academy — Intro to LangGraph](https://academy.langchain.com/courses/intro-to-langgraph) (free) — hands-on course.

---

➡️ **Next:** [04 · Building Without Frameworks](04_Building_Without_Frameworks.md) — when raw API calls and your own small abstractions beat any framework, and how to decide.
