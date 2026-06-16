# 03 · Agent Architectures

> **Goal**: Learn the main ways to *structure* the agent loop — **ReAct**, **Plan-and-Execute**, **Reflexion** (self-critique), and tree-search agents like **LATS** — plus the crucial "workflows vs agents" distinction. Knowing these lets you pick the right control flow for a task instead of defaulting to one pattern.
> **Prerequisites**: [Agent Fundamentals](01_Agent_Fundamentals.md), [Tool Use & Function Calling](02_Tool_Use_And_Function_Calling.md). Helpful: [Advanced Prompt Patterns](../04_Prompt_Engineering/03_Advanced_Patterns.md).
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

The [agent loop](01_Agent_Fundamentals.md) (perceive→reason→act→observe) is the skeleton. **Architectures** are different *styles* of running that loop — like different ways a person tackles a project. Some people figure it out one step at a time (ReAct). Some plan the whole thing first, then execute (plan-and-execute). Some do the work, then review and redo the weak parts (reflexion). Some explore several approaches and keep the best (tree search). Same goal, different strategies — each better for different tasks.

> 🧒 **Everyday analogy — ways to cook a new dish.**
> - **ReAct**: improvise — taste, adjust, taste again, one step at a time.
> - **Plan-and-Execute**: write the full recipe first, then follow it.
> - **Reflexion**: cook it, taste the final dish, note what went wrong, cook a better version.
> - **Tree search (LATS)**: try three seasoning approaches in parallel, keep the tastiest.
> The "best" depends on the dish: a simple omelette wants improvisation; a five-course dinner wants a plan.

> 💡 **Punchline:** Agent architectures are control-flow patterns over the same loop. ReAct = step-by-step; Plan-and-Execute = plan first; Reflexion = self-critique and retry; LATS = search many paths. Match the pattern to task complexity — and prefer the *simplest* one that works.

---

## 1. Why This Matters

- 🎛️ **Control flow determines reliability and cost.** The same model can be flaky or solid depending on how you structure its loop.
- 🧭 **Different tasks need different structures.** Quick tool-use tasks suit ReAct; long multi-step projects suit planning; error-prone tasks benefit from reflection.
- 💸 **More structure = more LLM calls.** Tree search can be 10–100× the cost of one ReAct pass. You're trading money/latency for quality.
- 🧱 **It's what frameworks encode.** [LangGraph](../09_Orchestration_And_Frameworks/03_LangGraph.md) and others exist to express these patterns as state machines. Understanding the patterns demystifies the tools.

> 🔑 **First decide: do you even need an agent, or just a fixed workflow? Then pick the *simplest* architecture that meets the task's complexity.**

---

## 2. The Core Concept — Workflows vs Agents

Anthropic draws a vital line (worth internalizing before any architecture):

- **Workflow** — LLM steps wired in **predefined code paths** *you* control. Predictable, testable, cheap. (E.g., "extract → classify → route → summarize.")
- **Agent** — the **LLM dynamically directs its own process**, choosing steps and tools at runtime. Flexible, but less predictable and more expensive.

```mermaid
graph LR
    subgraph Workflow[Workflow - you control the path]
        A1[Step 1] --> A2[Step 2] --> A3[Step 3]
    end
    subgraph Agent[Agent - model controls the path]
        B[LLM] -->|decides| T1[Tool A]
        B -->|or| T2[Tool B]
        T1 --> B
        T2 --> B
    end
```

> 🔑 **"Find the simplest solution possible, and only increase complexity when needed."** Many "agent" problems are actually *workflows*. Use a deterministic workflow when the steps are known; use an agent only when the path must be decided at runtime. (Foreshadows [Building Without Frameworks](../09_Orchestration_And_Frameworks/04_Building_Without_Frameworks.md).)

---

## 3. How It Works — The Four Architectures

### 3.1 ReAct (Reason + Act) — the default
Interleave **Thought → Action → Observation**, one step at a time, until done. The model reasons about what to do, acts (tool call), observes the result, and repeats. Simple, transparent, great for tool-use tasks. (This is the [Note 01 loop](01_Agent_Fundamentals.md).)

```text
Thought: I need the weather. Action: get_weather("Tokyo")
Observation: 18°C, rain.
Thought: Now I can answer. → Final answer.
```
✅ Flexible, debuggable. ⚠️ Can wander on long-horizon tasks (no global plan); errors compound.

### 3.2 Plan-and-Execute — plan first, then do
A **planner** breaks the goal into an explicit multi-step plan up front; an **executor** carries out each step (often with its own tool calls); optionally a **replanner** revises the plan as results arrive.

```mermaid
graph TD
    G[Goal] --> P[Planner: make step list]
    P --> E[Execute step i]
    E --> C{More steps / replan?}
    C -->|yes| E
    C -->|no| F[Done]
```
✅ Better for **long, multi-step** tasks; the plan keeps it on track and is auditable. ⚠️ A bad initial plan derails everything (mitigate with replanning).

### 3.3 Reflexion — act, critique, retry
The agent produces an attempt, then **reflects** on it ("did this work? what went wrong?"), stores that feedback, and **retries** improved. Self-criticism turns a one-shot into an iterative improver.

```text
Attempt → Evaluate/criticize → Reflection ("I forgot to check the date") → Retry better
```
✅ Boosts quality on tasks with **checkable outcomes** (tests pass? answer verified?). ⚠️ Extra calls; can rationalize rather than truly fix without an objective signal.

### 3.4 Tree-of-Thought / LATS — search many paths
Instead of one trajectory, **explore a tree** of possible action sequences, evaluate branches, and keep the best (LATS = Language Agent Tree Search, combining ReAct + reflection + Monte-Carlo-style search).
✅ Highest quality on **hard reasoning/decision** tasks. ⚠️ **Very expensive** (many model calls); overkill for most real apps.

---

## 4. The Mechanism — Choosing & The Cost/Quality Trade-off

Each added structure spends more compute to buy more reliability:

$$\text{cost} \;\propto\; \text{LLM calls per task}: \quad \underbrace{\text{ReAct}}_{\sim N} \;<\; \underbrace{\text{Plan+Execute}}_{\sim N{+}\text{plan}} \;<\; \underbrace{\text{Reflexion}}_{\times \text{retries}} \;\ll\; \underbrace{\text{LATS}}_{\times \text{branches}}$$

| Architecture | Best for | LLM calls | Failure risk |
|--------------|----------|-----------|--------------|
| **ReAct** | tool-use, short dynamic tasks | low | wanders on long tasks |
| **Plan-and-Execute** | long, multi-step, auditable goals | medium | bad plan derails |
| **Reflexion** | tasks with verifiable success | medium-high | rationalizes without a signal |
| **LATS / ToT** | hard reasoning, high-stakes | very high | cost/latency explosion |

**Decision flow:**
```mermaid
graph TD
    A[Task] --> W{Steps known in advance?}
    W -->|Yes| WF[Workflow - not an agent]
    W -->|No| RA{Long-horizon / multi-step?}
    RA -->|No| R[ReAct]
    RA -->|Yes| PE[Plan-and-Execute]
    PE --> RF{Verifiable outcome + quality critical?}
    R --> RF
    RF -->|Yes| REF[Add Reflexion]
    RF -->|Still failing + high stakes| L[Consider LATS - expensive]
```

> 🔑 **Climb the ladder only as needed:** workflow → ReAct → +planning → +reflection → (rarely) tree search. Each rung costs more; stop at the first that meets your quality bar.

---

## 5. Code Example — ReAct vs a Reflexion Wrapper

Building on the [Note 01](01_Agent_Fundamentals.md) loop. The base agent is ReAct; we add a reflection retry.

```python
from openai import OpenAI
oai = OpenAI()

def llm(messages, **kw):
    return oai.chat.completions.create(model="gpt-4o-mini", messages=messages, **kw)

# --- ReAct agent (simplified; reuse the tool loop from Note 01/02) ---
def react_agent(goal):
    # ... perceive → reason → act → observe loop returning an answer ...
    return run_agent(goal)              # from Note 01

# --- Reflexion: attempt → critique → retry ---
def reflexion_agent(goal, check, max_tries=3):
    feedback = ""
    for attempt in range(max_tries):
        prompt = goal + (f"\n\nPrevious attempt feedback:\n{feedback}" if feedback else "")
        answer = react_agent(prompt)
        ok, critique = check(answer)            # objective check (tests pass? verifier?)
        if ok:
            return answer                       # success → stop
        feedback = critique                     # 🔁 reflect, then retry improved
    return answer                               # best effort after max_tries

# Example objective check: does the answer contain a verifiable result?
def check_answer(ans):
    if "ERROR" in ans or len(ans) < 5:
        return False, "Answer was empty or errored; be specific and use a tool."
    return True, ""

print(reflexion_agent("Compute 23*19+100 and state the result clearly.", check_answer))
```

> 💡 The key to useful reflexion is an **objective `check`** (unit tests, a verifier, a rubric) — otherwise the agent just *says* "looks good." Plan-and-execute and LATS are usually expressed as **graphs/state machines**; that's exactly what [LangGraph](../09_Orchestration_And_Frameworks/03_LangGraph.md) is built for.

---

## 6. Common Pitfalls

- ⚠️ **Building an agent when a workflow would do.** Dynamic control adds cost and unpredictability. If steps are known, hard-code them.
- ⚠️ **Reflexion without an objective signal.** Self-critique with no ground truth → the model rationalizes its mistakes. Give it a real checker.
- ⚠️ **Reaching for LATS/tree search by default.** It's rarely worth the 10–100× cost. Exhaust simpler patterns first.
- ⚠️ **No global plan on long tasks.** Pure ReAct drifts over many steps. Add planning for long horizons.
- ⚠️ **Unbounded retries/branches.** Reflexion and tree search must cap attempts/depth or they explode in cost.
- ⚠️ **Confusing "more steps" with "more correct."** Each step can introduce error; longer trajectories aren't automatically better. Keep them as short as the task allows.

---

## 7. When to Use / When NOT to Use

| Use... | When... |
|--------|---------|
| **Workflow (no agent)** | steps are known and fixed — most production tasks |
| **ReAct** | dynamic, tool-using, short-horizon tasks |
| **Plan-and-Execute** | long multi-step goals needing structure/auditability |
| **Reflexion** | outcomes are *verifiable* and quality is critical (coding, math) |
| **LATS / ToT** | hard reasoning, high stakes, cost is no object — rare |

**Don't add an architecture when:** ❌ a single call or fixed pipeline suffices; ❌ you haven't measured where the agent fails; ❌ latency/cost budgets are tight and quality is already acceptable.

> 💡 Real systems **combine** patterns: a plan-and-execute agent whose executor steps are ReAct loops, with reflexion on the steps that have checkable outcomes. Compose deliberately, guided by where it actually fails.

---

## 8. Exercises 🧪

1. **Workflow vs agent.** Take a task you'd reflexively make an agent for. Re-express it as a fixed workflow. Which is simpler/more reliable?
2. **ReAct trace.** Run a ReAct agent on a 3-tool task and annotate each Thought/Action/Observation. Find where it could wander.
3. **Add reflexion.** Wrap a code-generation task with the §5 reflexion loop using "does the test pass?" as `check`. Measure success rate vs plain ReAct.
4. **Plan first.** For a long task ("research 3 competitors and compare"), have the model produce an explicit plan, then execute. Compare to letting ReAct improvise.
5. **Cost ladder.** Estimate LLM calls for solving the same task with ReAct, reflexion (3 tries), and a 3-branch tree. Quantify the cost/quality trade-off.

---

## 9. Resources 🔗

- 🔗 [Anthropic — Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) (free) — workflows vs agents; the canonical guide.
- 🔗 [ReAct](https://arxiv.org/abs/2210.03629) & [Reflexion](https://arxiv.org/abs/2303.11366) papers (free) — the foundational patterns.
- 🔗 [Plan-and-Solve / Plan-and-Execute (LangChain)](https://blog.langchain.dev/planning-agents/) (free) — planning agents explained.
- 🔗 [LATS paper](https://arxiv.org/abs/2310.04406) (free) — language agent tree search.

---

➡️ **Next:** [04 · Multi-Agent Systems](04_Multi_Agent_Systems.md) — when one agent isn't enough: orchestrator, supervisor, debate, and swarm patterns.
