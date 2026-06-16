# 02 · Project: AI Agent

> **Goal**: Build a working **tool-using AI agent** from the ground up — one that decides which tools to call, executes them in a loop, remembers across turns, plans multi-step tasks, and stops safely. This is the capstone of [Module 08 (AI Agents)](../08_AI_Agents/01_Agent_Fundamentals.md): you'll assemble fundamentals, tool calling, the agent loop, memory, and safety into one runnable project.
> **Prerequisites**: [Agent Fundamentals](../08_AI_Agents/01_Agent_Fundamentals.md), [Tool Use & Function Calling](../08_AI_Agents/02_Tool_Use_And_Function_Calling.md), [Memory for Agents](../08_AI_Agents/05_Memory_For_Agents.md), [Agent Safety](../08_AI_Agents/06_Agent_Safety.md).
> **Time**: ~90 min (build-along)

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

A chatbot answers in one shot. An **agent** can *do things*: it looks at your request, decides it needs a tool (search the web, do math, query a database, call an API), runs that tool, looks at the result, and repeats until it has what it needs — then answers. The LLM is the "brain" that decides; your code provides the "hands" (the tools) and the "loop" that keeps it going.

> 🧒 **Everyday analogy — a capable personal assistant.**
> You say "book me a table for Friday and add it to my calendar." A good assistant doesn't answer from memory — they *check* the restaurant's availability (one tool), *make* the reservation (another tool), then *add* the event to your calendar (a third tool), checking each result before the next step. The agent loop is exactly this: **think → use a tool → observe → repeat → report.**

> 💡 **Punchline:** We'll build the loop ourselves: define tools (Python functions + JSON schemas), let the model pick one via function calling, execute it, feed the result back, and repeat — with a **step cap**, **memory**, and a **human-approval gate** for risky actions. ~80 lines, no framework.

---

## 1. Why This Matters

- 🛠️ **Agents are the frontier.** Moving from "answer questions" to "complete tasks" is the biggest leap in GenAI applications — and the most in-demand skill.
- 🔍 **Building it yourself teaches the magic.** The "loop" is just a `while` loop around tool calls; understanding it demystifies LangGraph, CrewAI, and every agent framework.
- 🧩 **It composes the whole module.** Tools, the ReAct loop, memory, and safety all come together in one artifact.
- 🚀 **Portfolio gold.** A working agent that uses real tools is a standout demo.

> 🔑 **An agent = LLM + tools + a loop + memory + limits.** Remove any one and it's not an agent (or not a safe one).

---

## 2. The Core Concept — The Agent Loop

```mermaid
graph TD
    U[User request] --> M[LLM reasons:<br/>answer or call a tool?]
    M -->|tool call| T[Execute tool in code]
    T --> O[Observation / result]
    O --> M
    M -->|final answer| A[Respond to user]
    M -.->|step cap hit| S[Stop safely]
```

The model alternates between **thinking** (decide next action) and **acting** (your code runs the tool). Each tool result is fed back as a new message, so the model's context grows with what it has learned — until it decides it's done or hits the step cap.

> 💡 This is the **ReAct** pattern (Reason + Act). Frameworks wrap it, but it's just: call model → if it asked for a tool, run it and loop → else return ([Agent Architectures](../08_AI_Agents/03_Agent_Architectures.md)).

---

## 3. How It Works — Project Structure & Steps

```
ai_agent/
├── tools.py     # the tools: functions + JSON schemas
├── agent.py     # the loop: model → tool → observe → repeat
├── memory.py    # conversation + long-term memory
├── app.py       # CLI or FastAPI wrapper (optional)
└── .env
```

**Build order:**
1. **Define tools** — a few Python functions (calculator, web search, a mock DB lookup) each paired with a JSON schema the model reads.
2. **Build the loop** — call the model with the tools; if it returns a `tool_call`, execute it, append the result, and loop; else return the answer. Add a **step cap**.
3. **Add memory** — keep conversation history; optionally store/recall facts across sessions ([Memory](../08_AI_Agents/05_Memory_For_Agents.md)).
4. **Add safety** — classify tools as safe vs sensitive; require **human approval** for sensitive ones; wrap tool execution in error handling ([Agent Safety](../08_AI_Agents/06_Agent_Safety.md)).
5. **Wrap it** — CLI or API.

> ⚠️ **The step cap is non-negotiable.** Without it, a confused agent can loop forever, burning tokens and money ([unbounded consumption](../11_LLMOps_And_Production/05_Security_OWASP_LLM.md)).

---

## 4. The Mechanism — Tool Calling + Observe-Feedback

The model doesn't *run* tools; it **emits a structured request** to run one. Your loop executes it and returns the result as a `tool` message. Two messages per tool use:

```
assistant → { tool_call: { name: "calculator", arguments: {"expr": "23*19"} } }
tool      → { name: "calculator", content: "437" }      ← your code computes this
assistant → "23 × 19 is 437."                           ← model uses the result
```

> 📐 **Why feed results back as messages?** The conversation *is* the agent's working memory. Each observation appended to the message list lets the next model call reason over everything learned so far — that accumulation is what enables multi-step tasks. The step cap bounds the loop: $\text{steps} \le N$ guarantees termination.

---

## 5. Code Example — The Full Agent

**`tools.py`**
```python
import json, ast, operator

def calculator(expr: str) -> str:
    node = ast.parse(expr, mode="eval").body          # safe arithmetic eval
    ops = {ast.Add: operator.add, ast.Sub: operator.sub,
           ast.Mult: operator.mul, ast.Div: operator.truediv}
    def ev(n):
        if isinstance(n, ast.Constant): return n.value
        if isinstance(n, ast.BinOp):    return ops[type(n.op)](ev(n.left), ev(n.right))
        raise ValueError("unsupported")
    return str(ev(node))

def lookup_order(order_id: str) -> str:                # mock DB tool
    db = {"A1": "shipped", "B2": "processing"}
    return db.get(order_id, "not found")

REGISTRY = {"calculator": calculator, "lookup_order": lookup_order}
SENSITIVE = set()                                      # add tools needing approval here

SCHEMAS = [
    {"type": "function", "function": {"name": "calculator",
        "description": "Evaluate an arithmetic expression.",
        "parameters": {"type": "object",
            "properties": {"expr": {"type": "string"}}, "required": ["expr"]}}},
    {"type": "function", "function": {"name": "lookup_order",
        "description": "Get the status of an order by its ID.",
        "parameters": {"type": "object",
            "properties": {"order_id": {"type": "string"}}, "required": ["order_id"]}}},
]
```

**`agent.py`** — the loop with memory + safety
```python
import json
from openai import OpenAI
from tools import REGISTRY, SCHEMAS, SENSITIVE
oai = OpenAI()

def run_agent(user_msg, history=None, max_steps=6):
    messages = (history or [
        {"role": "system", "content": "You are a helpful assistant. "
         "Use tools when needed. Answer concisely."}])
    messages.append({"role": "user", "content": user_msg})

    for step in range(max_steps):
        resp = oai.chat.completions.create(
            model="gpt-4o-mini", messages=messages,
            tools=SCHEMAS, tool_choice="auto").choices[0].message
        messages.append(resp)

        if not resp.tool_calls:                        # model gave final answer
            return resp.content, messages

        for call in resp.tool_calls:                   # execute each requested tool
            name = call.function.name
            args = json.loads(call.function.arguments)
            if name in SENSITIVE:                      # human-in-the-loop gate
                if input(f"Approve {name}({args})? [y/N] ").lower() != "y":
                    result = "Action denied by user."
                else:
                    result = REGISTRY[name](**args)
            else:
                try:
                    result = REGISTRY[name](**args)
                except Exception as e:                 # errors feed back, not crash
                    result = f"Error: {e}"
            messages.append({"role": "tool", "tool_call_id": call.id,
                             "name": name, "content": str(result)})
    return "Stopped: step limit reached.", messages     # step cap → safe stop

if __name__ == "__main__":
    ans, hist = run_agent("What's the status of order A1, and what's 23*19?")
    print(ans)
    follow, _ = run_agent("And order B2?", history=hist)  # memory via history
    print(follow)
```

> 💡 That's a real agent: it picks tools, loops over results, remembers via `history`, gates sensitive tools, survives tool errors, and stops at the cap. Promote it to [LangGraph](../09_Orchestration_And_Frameworks/03_LangGraph.md) when you need persistence/branching, or keep it [framework-free](../09_Orchestration_And_Frameworks/04_Building_Without_Frameworks.md).

---

## 6. Common Pitfalls

- ⚠️ **No step cap.** Infinite loops burn money. Always bound iterations and stop gracefully.
- ⚠️ **Crashing on tool errors.** A failed tool should return an error *string* the model can react to — not raise and kill the agent.
- ⚠️ **Vague tool descriptions.** The model picks tools from their descriptions; fuzzy descriptions → wrong tool. Be specific ([Tool Use](../08_AI_Agents/02_Tool_Use_And_Function_Calling.md)).
- ⚠️ **Too many tools.** Dozens of tools confuse the model. Keep the set small and distinct; group or route if needed.
- ⚠️ **No human gate on risky actions.** Sending emails, payments, deletes need approval ([Agent Safety](../08_AI_Agents/06_Agent_Safety.md)).
- ⚠️ **Unbounded memory.** Appending forever overflows context. Summarize or window old turns ([Memory](../08_AI_Agents/05_Memory_For_Agents.md)).
- ⚠️ **Trusting tool output blindly.** Tool results can contain injected instructions; treat them as data ([prompt injection](../11_LLMOps_And_Production/05_Security_OWASP_LLM.md)).

---

## 7. When to Use / When NOT to Use

| Build an agent when… | Use a simpler approach when… |
|----------------------|------------------------------|
| the task needs **actions** (tools/APIs/code) | a single LLM call answers it → just prompt |
| steps & their number aren't known ahead of time | the workflow is fixed → a [hard-coded chain](../09_Orchestration_And_Frameworks/04_Building_Without_Frameworks.md) is cheaper & more reliable |
| the task is genuinely multi-step / exploratory | latency/cost must be minimal (agents loop = slower/pricier) |
| dynamic decisions add real value | reliability is critical and the path is predictable |

> 🔑 **Agents trade reliability and cost for flexibility.** Use them when the task truly requires dynamic, multi-step tool use — otherwise a fixed workflow wins ([Agent Architectures](../08_AI_Agents/03_Agent_Architectures.md)).

---

## 8. Exercises 🧪

1. **Build it.** Run the agent; confirm it calls both tools for the combined question and uses `history` for the follow-up.
2. **Add a real tool.** Wire up a web search (Tavily/SerpAPI) or weather API. Watch the model decide when to use it.
3. **Add a sensitive tool.** Add a `send_email` tool to `SENSITIVE` and verify the approval gate fires before it runs.
4. **Force a failure.** Make a tool raise; confirm the agent recovers gracefully and the model reacts to the error message.
5. **Add summarization memory.** When history exceeds N turns, summarize the old ones to stay under the context limit.
6. **Compare to a framework.** Rebuild the same agent in [LangGraph](../09_Orchestration_And_Frameworks/03_LangGraph.md); note what you gained and what you gave up.

---

## 9. Resources 🔗

- 🔗 [OpenAI — Function calling guide](https://platform.openai.com/docs/guides/function-calling) (free) — the tool-calling mechanism used here.
- 🔗 [Anthropic — Building effective agents](https://www.anthropic.com/research/building-effective-agents) (free) — when to use workflows vs agents.
- 🔗 [LangGraph docs](https://langchain-ai.github.io/langgraph/) (free) — graduate the loop to a stateful graph.
- 🔗 [ReAct paper](https://arxiv.org/abs/2210.03629) (free) — the reason+act pattern behind the loop.

---

➡️ **Next:** [03 · Project: Automation Recipes](03_Project_Automation_Recipes.md) — small, high-value automations (email triage, code-review bot, doc generator, Slack bot) you can ship this week.
