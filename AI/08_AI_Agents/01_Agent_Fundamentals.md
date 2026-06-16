# 01 · Agent Fundamentals

> **Goal**: Understand what an "AI agent" actually *is* — the perception → reasoning → action loop that turns a passive text-predictor into something that can pursue a goal, use tools, observe results, and decide its own next step. This is the conceptual foundation for the whole module.
> **Prerequisites**: [Advanced Prompt Patterns (ReAct)](../04_Prompt_Engineering/03_Advanced_Patterns.md), [LLM APIs / function calling](../05_LLM_APIs_And_Integration/01_OpenAI_API_Mastery.md), [RAG Architecture](../07_RAG/01_RAG_Architecture.md).
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

So far, an LLM has been a **one-shot text machine**: you ask, it answers, done. An **agent** wraps that same LLM in a *loop* and gives it *tools* (search the web, run code, query a database, call an API). Now, instead of just answering, the model can **decide to act**, *see what happened*, and *keep going* until the goal is met — like the difference between asking someone for directions versus handing them the keys and letting them drive there.

> 🧒 **Everyday analogy — a chef vs a recipe.**
> A plain LLM is a **recipe**: fixed text you read once. An agent is a **chef**: they look at the situation (perception), decide the next step (reasoning), do it — chop, taste, adjust (action), then look again. They loop — taste, fix the seasoning, taste again — until the dish is right. The chef *uses tools* (knife, stove, thermometer) and *reacts to what they observe*. That loop is the whole idea of an agent.

> 💡 **Punchline:** Agent = LLM + tools + a loop + memory, all driving toward a goal. The LLM is the "brain" that decides; the loop lets it act, observe, and adapt instead of answering once and stopping.

---

## 1. Why This Matters

Agents are the frontier of applied GenAI — the step beyond chat and RAG. They power coding assistants (like the one writing these notes), research assistants, automated workflows, customer-support resolvers, and "computer use" tools.

- 🔁 **From answering to *doing*.** Agents complete multi-step tasks ("research X, summarize, email it") rather than producing a single reply.
- 🧰 **Tools break the model's limits.** The LLM can't do math reliably or know today's news — but it can *call a calculator* and *search*. Tools extend it past its training.
- 🧭 **Self-directed.** The agent decides *which* steps to take and *when it's done* — you specify the goal, not the procedure.
- 🏗️ **They compose everything you've learned.** Prompting, function calling, RAG, and memory all become *components* an agent orchestrates.

> 🔑 **The leap: a normal LLM call is a *function* (input → output). An agent is a *process* (a loop that takes actions, observes results, and decides what to do next).**

---

## 2. The Core Concept — The Agent Loop

Every agent, however fancy, is a variation of one loop:

```mermaid
graph TD
    G[Goal / task] --> P[Perceive: read goal + current state + observations]
    P --> R[Reason: LLM decides next action]
    R --> D{Done?}
    D -->|No| A[Act: call a tool / take an action]
    A --> O[Observe: get the tool's result]
    O --> P
    D -->|Yes| F[Final answer / outcome]
```

- **Perceive** — gather the current context: the goal, history so far, and the latest observation.
- **Reason** — the LLM thinks about what to do next (often "thought: I need today's weather → I should call the weather tool").
- **Act** — execute the chosen action: call a tool, run code, query RAG, ask the user.
- **Observe** — capture the result (the API response, the error, the search hits).
- **Loop** — feed the observation back in and repeat, until the model decides the goal is achieved.

> 🔑 **This is exactly the [ReAct](../04_Prompt_Engineering/03_Advanced_Patterns.md) pattern (Reason + Act) you met in prompting — now formalized as a running system with real tools.** Agents are ReAct grown up.

---

## 3. How It Works — The Anatomy of an Agent

Four components, each covered deeply later in this module:

```text
┌─────────────────────────────────────────────────────────┐
│  AGENT                                                   │
│                                                          │
│   🧠 LLM (the reasoner)      ← decides next action       │
│   🧰 Tools                   ← things it can DO  (Note 02)│
│   🔁 Control loop / arch.    ← how it iterates   (Note 03)│
│   💾 Memory                  ← what it remembers (Note 05)│
│                                                          │
│   + a goal, and a stopping condition                     │
└─────────────────────────────────────────────────────────┘
```

1. **The LLM brain** — the decision-maker. Its quality (reasoning ability) largely caps the agent's competence. Reasoning-focused models often make better agents.
2. **Tools** — functions the agent can call: web search, code execution, RAG retrieval, calculators, APIs, file I/O. Defined by schemas the model understands ([Note 02](02_Tool_Use_And_Function_Calling.md)).
3. **The control loop / architecture** — how perceive→reason→act→observe is structured: simple ReAct, plan-then-execute, reflection, multi-agent ([Note 03](03_Agent_Architectures.md), [04](04_Multi_Agent_Systems.md)).
4. **Memory** — short-term (the running scratchpad/context) and long-term (persistent facts across sessions) ([Note 05](05_Memory_For_Agents.md)).

Plus a **goal** (what success looks like) and a **stopping condition** (final answer reached, max steps, or budget exhausted).

> 💡 **An agent is mostly orchestration around an LLM.** The model provides reasoning; *you* provide the loop, the tools, the memory, and the guardrails. Frameworks ([Module 09](../09_Orchestration_And_Frameworks/01_LangChain.md)) package this, but the anatomy is always the same.

---

## 4. The Mechanism — How the LLM "Chooses" an Action

The model doesn't have magical agency — it chooses actions because the **prompt and tool schemas** make action the natural next token. Two ingredients:

1. **Tool schemas in context.** The available tools (names, descriptions, parameter schemas) are given to the model. Modern APIs have native [function/tool calling](../05_LLM_APIs_And_Integration/01_OpenAI_API_Mastery.md): the model emits a structured request like `{"tool": "search", "args": {"q": "..."}}` instead of prose.
2. **The loop feeds results back.** Your code executes the tool and appends the result to the conversation as an "observation." The model, seeing the new info, decides the next step.

```text
turn 1  model → "I should look this up"  + tool_call: search("Tokyo weather today")
        your code runs search → "18°C, rain"
turn 2  model ← sees observation → tool_call: none → "It's 18°C and raining in Tokyo."
```

The "reasoning" is the model predicting helpful next tokens given the goal, the tools, and the observations so far. Stopping happens when the model emits a final answer instead of another tool call (or your loop hits a step/budget cap).

> ⚠️ **The agent is only as reliable as its loop discipline.** Without a max-step limit it can loop forever; without good tool descriptions it picks the wrong tool; without grounding it acts on hallucinated facts. The orchestration *around* the model matters as much as the model.

---

## 5. Code Example — A Minimal Agent From Scratch

A complete ReAct-style agent loop in plain Python — no framework — so you see the machinery. `pip install openai`.

```python
import json, datetime
from openai import OpenAI
oai = OpenAI()

# 1) TOOLS: real Python functions the agent can call
def get_date(_=None): return datetime.date.today().isoformat()
def calculator(expr): return str(eval(expr, {"__builtins__": {}}))   # demo only!
TOOLS = {"get_date": get_date, "calculator": calculator}

# 2) SCHEMAS: tell the model what tools exist
schemas = [
    {"type": "function", "function": {"name": "get_date",
        "description": "Get today's date (ISO).", "parameters": {"type": "object", "properties": {}}}},
    {"type": "function", "function": {"name": "calculator",
        "description": "Evaluate a math expression.",
        "parameters": {"type": "object",
            "properties": {"expr": {"type": "string"}}, "required": ["expr"]}}},
]

# 3) THE LOOP: perceive → reason → act → observe → repeat
def run_agent(goal, max_steps=5):
    messages = [{"role": "user", "content": goal}]
    for step in range(max_steps):
        resp = oai.chat.completions.create(
            model="gpt-4o-mini", messages=messages, tools=schemas)
        msg = resp.choices[0].message
        if not msg.tool_calls:                       # model gave a final answer → DONE
            return msg.content
        messages.append(msg)
        for call in msg.tool_calls:                  # ACT on each requested tool
            args = json.loads(call.function.arguments)
            result = TOOLS[call.function.name](**args)
            messages.append({"role": "tool", "tool_call_id": call.id,  # OBSERVE
                             "content": str(result)})
    return "Stopped: max steps reached."

print(run_agent("What is today's date, and what is 23*19 plus 100?"))
# → agent calls get_date, then calculator, then answers using both observations
```

> 💡 That's a real agent: tools, schemas, and the **perceive→reason→act→observe loop** with a stopping condition. Everything else in this module makes each piece better — richer tools ([02](02_Tool_Use_And_Function_Calling.md)), smarter loops ([03](03_Agent_Architectures.md)), multiple agents ([04](04_Multi_Agent_Systems.md)), memory ([05](05_Memory_For_Agents.md)), and safety ([06](06_Agent_Safety.md)). ⚠️ Never use `eval` on untrusted input in real code — see [Agent Safety](06_Agent_Safety.md).

---

## 6. Common Pitfalls

- ⚠️ **No stopping condition.** Without a max-step/budget cap, agents loop forever (or burn money) when confused. Always bound the loop.
- ⚠️ **Vague tool descriptions.** The model picks tools from their descriptions. Unclear ones → wrong tool, wrong args. Treat tool docs as prompts.
- ⚠️ **Over-agentifying.** Many tasks are a single LLM call or a fixed pipeline. An agent loop adds latency, cost, and unpredictability — use it only when steps are *dynamic*.
- ⚠️ **Trusting the agent's "reasoning" as truth.** "Thought:" text is generated, not guaranteed correct. Ground actions in real tool results.
- ⚠️ **Compounding errors.** Each step can err; over many steps mistakes accumulate. More steps ≠ more reliable. Keep loops short and verifiable.
- ⚠️ **Weak model as the brain.** A model that reasons poorly makes a poor agent regardless of tooling. Reasoning quality is the ceiling.

---

## 7. When to Use / When NOT to Use

**Use an agent when:** ✅ the task needs **multiple, dynamic steps** whose order isn't known in advance; ✅ it must **use tools** (search, code, APIs, RAG) to succeed; ✅ it needs to **react to intermediate results** and adapt; ✅ open-ended goals ("research and summarize X").

**Don't use an agent when:**
- ❌ A **single LLM call** answers it → just call the model.
- ❌ The steps are **fixed and known** → a deterministic [pipeline/chain](../09_Orchestration_And_Frameworks/04_Building_Without_Frameworks.md) is simpler, cheaper, and more reliable.
- ❌ You only need **knowledge lookup** → plain [RAG](../07_RAG/01_RAG_Architecture.md) (which an agent would just call as a tool anyway).
- ❌ **Reliability is critical** and the task is simple → fewer moving parts = fewer failure modes.

> 🔑 **Agents trade reliability and cost for flexibility.** Reach for the simplest thing that works: one call < fixed pipeline < agent. Add agency only when the task genuinely requires dynamic, tool-using steps.

---

## 8. Exercises 🧪

1. **Run & trace.** Execute the §5 agent. Print `messages` each step and label every entry as perceive / reason / act / observe.
2. **Add a tool.** Give the agent a `web_search` (or a fake one returning canned text) tool. Ask a question that forces it to choose between tools.
3. **Break the loop.** Remove `max_steps` and give an impossible goal. Watch it loop; then restore the cap and explain why bounding matters.
4. **Agent vs single call.** Pick a task and solve it (a) with one LLM call and (b) with the agent. Compare accuracy, latency, and cost.
5. **Decision drill.** For five tasks (translate a sentence; book a flight via APIs; summarize a PDF; debug-and-fix a failing test; answer a FAQ), decide: single call, fixed pipeline, RAG, or agent — and justify.

---

## 9. Resources 🔗

- 🔗 [Anthropic — Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) (free) — the best practical primer; workflows vs agents.
- 🔗 [ReAct paper (Yao et al., 2022)](https://arxiv.org/abs/2210.03629) (free) — the reason+act loop agents are built on.
- 🔗 [Lilian Weng — LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/) (free) — thorough conceptual overview.
- 🔗 [Hugging Face — Agents Course](https://huggingface.co/learn/agents-course) (free) — hands-on, beginner-friendly.

---

➡️ **Next:** [02 · Tool Use & Function Calling](02_Tool_Use_And_Function_Calling.md) — how to define tools the model can reliably call, schema design, and the Model Context Protocol (MCP).
