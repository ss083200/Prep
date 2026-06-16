# 02 · Tool Use & Function Calling

> **Goal**: Learn how agents actually *do* things — by calling tools. You'll master tool/function schema design, the full call flow across OpenAI and Claude, what makes a tool reliable, error handling, and the **Model Context Protocol (MCP)** that's standardizing how models connect to tools.
> **Prerequisites**: [Agent Fundamentals](01_Agent_Fundamentals.md), [OpenAI function calling](../05_LLM_APIs_And_Integration/01_OpenAI_API_Mastery.md), [Structured Output Prompting](../04_Prompt_Engineering/04_Structured_Output_Prompting.md).
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

An LLM can only output text. So how does it "search the web" or "send an email"? It doesn't — *your code* does. **Function calling** is the agreed-upon way for the model to say, in structured form, *"please run the `search` tool with these arguments,"* and for your program to run it and hand back the result. Tools are the agent's hands; function calling is how the brain tells the hands what to do.

> 🧒 **Everyday analogy — a manager writing work orders.**
> The model is a manager who can't operate the machines personally. Instead they fill out a **work order**: "Run machine SEARCH with input 'Tokyo weather'." A worker (your code) executes it and returns the result on the same form. The manager reads it and writes the next order. Function calling is that standardized work-order form — structured, unambiguous, machine-readable.

> 💡 **Punchline:** Function calling = the model emits a *structured request* (tool name + JSON args); your code executes it and returns the result; the model continues. The model never runs anything itself — it just *decides what to run*.

---

## 1. Why This Matters

- 🧰 **Tools are how agents affect the world.** Without them an "agent" is just a chatbot. Every real action — query a DB, call an API, run code, retrieve via RAG — is a tool call.
- 🎯 **Structured, not parsed prose.** Native function calling returns clean JSON the model is trained to produce, vastly more reliable than regex-parsing free text.
- 🔌 **It's the integration layer.** Tool design is where your *application* meets the *model* — good schemas make capable agents; bad ones make confused ones.
- 🌐 **MCP is standardizing it.** The Model Context Protocol lets any model connect to any tool server, turning bespoke integrations into reusable plug-ins.

> 🔑 **Tool definitions are prompts.** The model decides *whether*, *which*, and *how* to call a tool entirely from its name, description, and parameter schema. Write them as carefully as you write prompts.

---

## 2. The Core Concept — A Tool Definition

A tool the model can call has three parts the model sees, plus the code it doesn't:

```text
┌──────────────────────────────────────────────┐
│  name:        get_weather                     │  ← short, descriptive
│  description: "Get current weather for a city"│  ← WHEN to use it (this is a prompt!)
│  parameters:  { city: string (required),      │  ← JSON Schema: shape of the args
│                 unit: "C" | "F" }             │
├──────────────────────────────────────────────┤
│  (your code)  def get_weather(city, unit):    │  ← the actual implementation
│                   ... call a weather API ...   │
└──────────────────────────────────────────────┘
```

The **name + description + parameter schema** are sent to the model so it knows the tool exists and how to call it. The **implementation** lives in your code and runs when the model requests the tool. The schema is expressed in **JSON Schema** (the same standard behind [structured outputs](../04_Prompt_Engineering/04_Structured_Output_Prompting.md)).

> 💡 **The description is the most important field.** "Get current weather for a city" tells the model *when* to reach for it. Vague descriptions ("weather thing") cause wrong or missed calls.

---

## 3. How It Works — The Tool-Call Flow

Function calling is always a **two-step round trip** (the model asks; you answer):

```mermaid
sequenceDiagram
    participant U as User
    participant M as LLM
    participant C as Your code
    U->>M: "What's the weather in Tokyo?"
    M->>C: tool_call: get_weather(city="Tokyo", unit="C")
    Note over M: model REQUESTS - it does not execute
    C->>C: run get_weather() - "18°C, rain"
    C->>M: tool result: "18°C, rain"
    M->>U: "It's 18°C and raining in Tokyo."
```

1. You send the user message **plus the tool schemas**.
2. The model replies with either a **final answer** or one/more **tool calls** (name + JSON args). ⚠️ It does *not* run the tool — it asks you to.
3. **Your code executes** the tool and appends the **result** to the conversation.
4. You call the model again; it uses the result to answer (or calls another tool). This repeats — that's the [agent loop](01_Agent_Fundamentals.md).

Models can request **parallel tool calls** (several at once) when steps are independent — execute them and return all results.

---

## 4. The Mechanism — OpenAI vs Claude (Same Idea, Different Shapes)

Both providers implement the same concept with slightly different field names (recall [Anthropic API differences](../05_LLM_APIs_And_Integration/02_Anthropic_Claude_API.md)):

| | OpenAI | Anthropic Claude |
|---|--------|------------------|
| Define tools | `tools=[{type:"function", function:{...}}]` | `tools=[{name, description, input_schema}]` |
| Model asks | `message.tool_calls[]` | content block `type:"tool_use"` |
| You reply with | `role:"tool", tool_call_id, content` | `role:"user"` + `type:"tool_result", tool_use_id` |
| Schema format | JSON Schema in `parameters` | JSON Schema in `input_schema` |

The **flow is identical**; only the JSON shapes differ. This is why a [provider-agnostic wrapper](../05_LLM_APIs_And_Integration/02_Anthropic_Claude_API.md) pays off — write tools once, adapt the envelope per provider.

**What makes a tool reliable** (model-facing design):
- **Clear name + description** stating *when* to use it.
- **Tight schema** — required vs optional, enums for fixed choices, descriptions per field, sensible types. Constrains the model to valid calls.
- **Few, well-scoped tools.** Too many overlapping tools confuse selection. Prefer a small, distinct set.
- **Helpful results** — return structured, informative output (including useful errors) so the model can act on it.

> 🔑 **Tight schemas + clear descriptions = reliable tool use.** Enums, required fields, and per-field descriptions remove ambiguity, just like [constrained decoding](../04_Prompt_Engineering/04_Structured_Output_Prompting.md) removes invalid output.

---

## 5. Code Example — Robust Tool Calling with Error Handling

`pip install openai`. A weather + RAG-search agent step with proper result/error handling.

```python
import json
from openai import OpenAI
oai = OpenAI()

def get_weather(city, unit="C"):
    data = {"Tokyo": 18, "London": 12}                 # pretend API
    if city not in data:
        return {"error": f"No weather data for '{city}'."}   # informative error!
    return {"city": city, "temp": data[city], "unit": unit, "conditions": "rain"}

schemas = [{"type": "function", "function": {
    "name": "get_weather",
    "description": "Get the current weather for a city. Use when the user asks about weather.",
    "parameters": {"type": "object",
        "properties": {
            "city": {"type": "string", "description": "City name, e.g. 'Tokyo'."},
            "unit": {"type": "string", "enum": ["C", "F"], "description": "Temperature unit."},
        },
        "required": ["city"]},
}}]
TOOLS = {"get_weather": get_weather}

def chat_with_tools(user_msg):
    messages = [{"role": "user", "content": user_msg}]
    while True:
        resp = oai.chat.completions.create(
            model="gpt-4o-mini", messages=messages, tools=schemas)
        msg = resp.choices[0].message
        if not msg.tool_calls:
            return msg.content
        messages.append(msg)
        for call in msg.tool_calls:
            try:
                args = json.loads(call.function.arguments)     # model-generated args
                result = TOOLS[call.function.name](**args)
            except Exception as e:                             # never crash the loop
                result = {"error": str(e)}
            messages.append({"role": "tool", "tool_call_id": call.id,
                             "content": json.dumps(result)})

print(chat_with_tools("What's the weather in Tokyo, and in Atlantis?"))
# → returns Tokyo's weather and gracefully reports Atlantis has no data
```

> 💡 Two production habits shown: **(1)** return *structured, informative errors* (the model can apologize or retry intelligently), and **(2)** wrap execution in try/except so a bad tool call never crashes the [agent loop](01_Agent_Fundamentals.md). ⚠️ Validate/whitelist arguments — the model can produce unexpected inputs (see [Agent Safety](06_Agent_Safety.md)).

---

## 6. The Model Context Protocol (MCP)

**The problem:** every app re-implements tool integrations (a GitHub tool, a Slack tool, a database tool) from scratch, per model, per framework. **MCP** (introduced by Anthropic, now broadly adopted) is an **open standard** that decouples tools from models:

```mermaid
graph LR
    subgraph Clients[MCP Clients - any app/agent]
        A[Claude Desktop] 
        B[Your agent]
        C[IDE assistant]
    end
    A -->|MCP protocol| S1[MCP Server: GitHub]
    B -->|MCP protocol| S1[MCP Server: GitHub]
    C -->|MCP protocol| S1[MCP Server: GitHub]
    A -->|MCP protocol| S2[MCP Server: Postgres]
    B -->|MCP protocol| S2[MCP Server: Postgres]
    C -->|MCP protocol| S2[MCP Server: Postgres]
    A -->|MCP protocol| S3[MCP Server: filesystem]
    B -->|MCP protocol| S3[MCP Server: filesystem]
    C -->|MCP protocol| S3[MCP Server: filesystem]
```

- An **MCP server** exposes tools (plus resources and prompts) over a standard protocol.
- Any **MCP client** (an agent, an IDE, a desktop app) can connect and use those tools — **write the tool once, use it everywhere.**
- It's "**USB-C for AI tools**": a universal plug between models and capabilities, instead of N×M custom integrations.

MCP is covered in depth in [Module 09 · MCP Protocol](../09_Orchestration_And_Frameworks/05_MCP_Protocol.md). For now: know that it's the emerging standard for connecting agents to tools and data.

> 🔑 **MCP turns tools into reusable, model-agnostic plug-ins.** Instead of coding a Slack integration into every agent, you run one Slack MCP server and any compatible agent can use it.

---

## 7. Common Pitfalls

- ⚠️ **Vague descriptions.** The model selects tools by description. "Does stuff with data" → wrong/missed calls. Be specific about *when* to use it.
- ⚠️ **Loose schemas.** No enums/required fields → the model invents invalid args. Constrain tightly.
- ⚠️ **Too many tools.** Dozens of overlapping tools wreck selection accuracy. Keep the set small and distinct; group/route if needed.
- ⚠️ **Trusting model-generated args.** Never pass them unchecked into SQL, shell, `eval`, or filesystem calls — injection risk. Validate/whitelist ([Agent Safety](06_Agent_Safety.md)).
- ⚠️ **Crashing on tool errors.** An exception in a tool shouldn't kill the agent. Catch it and return an informative error so the model can recover.
- ⚠️ **Unhelpful results.** Returning `"ok"` tells the model nothing. Return structured, actionable output.
- ⚠️ **Forgetting it's two steps.** A tool *call* isn't the answer — you must execute it and send the result back for the model to finish.

---

## 8. When to Use / When NOT to Use

**Give the model tools when:** ✅ it needs live/external data (search, DBs, APIs); ✅ it must perform actions (send, create, compute); ✅ reliable structured output is required (function calling enforces schema); ✅ you're building an [agent](01_Agent_Fundamentals.md).

**Skip tools when:**
- ❌ The model's **own knowledge** fully answers it → a plain call is cheaper.
- ❌ You need **just one structured object**, not an action → use [structured outputs](../04_Prompt_Engineering/04_Structured_Output_Prompting.md) without the call/execute loop.
- ❌ A **fixed pipeline** already does the steps → don't hand control to the model unnecessarily.

> 💡 Function calling is also great *outside* agents — e.g., forcing the model to return data in a known schema. But its superpower is enabling action inside the agent loop.

---

## 9. Exercises 🧪

1. **Design a tool.** Write a `search_docs(query, top_k)` schema with descriptions, types, required fields, and an enum. Justify each choice.
2. **Two-step trace.** Run §5 and print the conversation. Identify the tool-call turn vs the tool-result turn vs the final answer.
3. **Error recovery.** Ask for a city with no data. Confirm the model handles the structured error gracefully instead of crashing or hallucinating.
4. **RAG as a tool.** Wrap your [Module 07 RAG](../07_RAG/01_RAG_Architecture.md) retriever as a `knowledge_search` tool and let an agent decide when to call it.
5. **Explore MCP.** Install a public MCP server (e.g., filesystem) into an MCP-capable client and use one of its tools. Note what you *didn't* have to build.

---

## 10. Resources 🔗

- 🔗 [OpenAI Function Calling Guide](https://platform.openai.com/docs/guides/function-calling) (free) — schemas, parallel calls, examples.
- 🔗 [Anthropic Tool Use](https://docs.anthropic.com/en/docs/build-with-claude/tool-use) (free) — Claude's tool-use flow.
- 🔗 [Model Context Protocol](https://modelcontextprotocol.io/) (free) — the MCP spec, servers, and SDKs.
- 🔗 [Anthropic — Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) (free) — tool design best practices.

---

➡️ **Next:** [03 · Agent Architectures](03_Agent_Architectures.md) — ReAct, plan-and-execute, reflexion, and LATS: the different ways to structure the agent loop.
