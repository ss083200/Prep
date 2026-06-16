# 05 · MCP Protocol (Model Context Protocol)

> **Goal**: Understand the **Model Context Protocol (MCP)** — an open standard that lets any LLM app connect to tools, data, and prompts through a *uniform interface*, instead of bespoke integrations per app. You'll learn the client–server architecture, the three primitives (**tools**, **resources**, **prompts**), how a host like Claude Desktop or VS Code discovers and calls them, and how to build a minimal MCP server.
> **Prerequisites**: [Tool Use & Function Calling](../08_AI_Agents/02_Tool_Use_And_Function_Calling.md), [Agent Fundamentals](../08_AI_Agents/01_Agent_Fundamentals.md), [Building Without Frameworks](04_Building_Without_Frameworks.md).
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

In [Module 08](../08_AI_Agents/02_Tool_Use_And_Function_Calling.md) you gave an LLM tools by writing function schemas *inside your app*. But that means **every app** re-implements its own connection to GitHub, to a database, to Slack. If you build five agents, you write the GitHub integration five times — and each in a slightly different way. **MCP** fixes this by defining a **standard plug** for connecting LLMs to tools and data. Build a GitHub MCP *server* once, and *any* MCP-aware app (Claude Desktop, VS Code, your own agent) can use it — no custom code per app.

> 🧒 **Everyday analogy — USB-C for AI.**
> Before USB-C, every device had its own charger/cable. USB-C standardized the plug, so one cable works with phones, laptops, headphones. MCP is "USB-C for LLM tools": one standard interface, so any AI app can plug into any tool/data source that speaks MCP — no custom adapter each time.

> 💡 **Punchline:** MCP is an **open protocol** (created by Anthropic, now broadly adopted) where **hosts** (AI apps) connect via **clients** to **servers** that expose three things: **tools** (functions the LLM can call), **resources** (data the LLM can read), and **prompts** (reusable templates). Write a server once; every MCP host can use it.

---

## 1. Why This Matters

- 🔌 **N×M → N+M.** Without a standard, *N* apps each integrate *M* tools = N×M bespoke integrations. With MCP, each app and each tool implements the protocol once: N+M.
- 🌍 **Ecosystem & reuse.** A growing library of ready MCP servers (GitHub, Postgres, filesystem, Slack, Google Drive…) plug into any host instantly.
- 🧩 **Framework-agnostic.** Unlike [LangChain](01_LangChain.md) tools (tied to LangChain), MCP servers work across *any* host — Claude Desktop, VS Code, Cursor, your custom agent.
- 🔐 **Clear boundaries.** The server controls what it exposes and enforces its own auth/permissions — a clean security seam ([Agent Safety](../08_AI_Agents/06_Agent_Safety.md)).

> 🔑 **MCP standardizes the *integration layer* so tools become reusable across the whole AI ecosystem, not locked inside one app or framework.**

---

## 2. The Core Concept — Hosts, Clients, Servers

```mermaid
graph LR
    subgraph Host[Host App e.g. Claude Desktop / VS Code]
        LLM[LLM]
        C1[MCP Client 1]
        C2[MCP Client 2]
    end
    C1 <-->|MCP| S1[MCP Server: GitHub]
    C2 <-->|MCP| S2[MCP Server: Postgres]
    S1 --> GH[(GitHub API)]
    S2 --> DB[(Database)]
```

| Role | What it is | Example |
|------|-----------|---------|
| **Host** | the AI app the user interacts with; contains the LLM | Claude Desktop, VS Code, Cursor, your agent |
| **Client** | a connector *inside* the host; one per server, manages the connection | the host spins up one client per server |
| **Server** | an external program exposing tools/resources/prompts | a GitHub server, a Postgres server, a filesystem server |

A host runs **one client per server**, maintaining a 1:1 connection. The server is a separate process that talks to the actual backend (an API, a DB, files) and exposes a *standardized* view of it to the host.

> 💡 **Separation of concerns:** the host handles the LLM and user; the server handles one integration. They communicate only through the MCP standard, so either side can be swapped.

---

## 3. How It Works — The Three Primitives

An MCP server can expose three kinds of capabilities:

```text
TOOLS      → functions the LLM can CALL (actions, side effects)   [model-controlled]
RESOURCES  → data the LLM can READ (files, rows, docs)            [app-controlled]
PROMPTS    → reusable prompt TEMPLATES the user can invoke        [user-controlled]
```

| Primitive | Direction | Who triggers it | Example |
|-----------|-----------|-----------------|---------|
| **Tools** | LLM → server (action) | the **model** decides to call | `create_issue`, `run_query`, `send_email` |
| **Resources** | server → LLM (read data) | the **app** attaches as context | a file's contents, a DB schema, a doc |
| **Prompts** | server → user (template) | the **user** picks one | a "summarize PR" or "code review" template |

The crucial distinction vs [plain function calling](../08_AI_Agents/02_Tool_Use_And_Function_Calling.md): MCP adds **resources** (read-only context, like RAG sources) and **prompts** (user-invoked templates) alongside **tools** — and standardizes all three so a host can *discover* them automatically.

> 🔑 **Tools = actions (model-driven), Resources = readable context (app-driven), Prompts = templates (user-driven).** Most servers focus on tools, but resources turn a server into a context source and prompts into a UX shortcut.

---

## 4. The Mechanism — Discovery, Transport & Call Flow

When a host connects to a server, they perform a **handshake** and the host **discovers** what the server offers — no hardcoding:

```mermaid
sequenceDiagram
    participant H as Host (LLM app)
    participant C as MCP Client
    participant S as MCP Server
    H->>C: start client for server
    C->>S: initialize (handshake, capabilities)
    S-->>C: I offer tools=[...], resources=[...], prompts=[...]
    Note over H: LLM now "knows" these tools
    H->>C: LLM decided to call tool X(args)
    C->>S: tools/call X(args)
    S->>S: execute (hit real API/DB)
    S-->>C: result
    C-->>H: result - back into LLM context
```

**Transports** (how client and server talk):
- **stdio** — server runs as a local subprocess; messages over standard in/out. Great for local tools (filesystem, local DB).
- **Streamable HTTP / SSE** — server runs remotely over HTTP. For hosted/shared servers.

Messages use **JSON-RPC 2.0**. The key payoff: because discovery is dynamic, adding a new server to a host requires **zero code changes** to the host — the LLM automatically gains the new tools.

> 💡 **Discovery is the magic:** the host asks "what can you do?" at connect time, so tools/resources/prompts are dynamic. Drop in a new server, and every connected LLM can use it immediately.

---

## 5. Code Example — A Minimal MCP Server

`pip install "mcp[cli]"`. This server exposes one tool and one resource using the official Python SDK's `FastMCP`.

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("demo-server")            # name the server

# --- A TOOL: the LLM can CALL this (an action) ---
@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers."""             # description + type hints → schema, automatically
    return a + b

@mcp.tool()
def get_weather(city: str) -> str:
    """Get the current weather for a city."""
    return f"It's 22°C and sunny in {city}."

# --- A RESOURCE: the LLM can READ this (context data) ---
@mcp.resource("config://app-info")
def app_info() -> str:
    """Static info about this app, exposed as readable context."""
    return "Demo app v1.0 — supports addition and weather lookups."

# --- A PROMPT: a reusable template the USER can invoke ---
@mcp.prompt()
def review_code(code: str) -> str:
    """A reusable code-review prompt."""
    return f"Please review this code for bugs and style:\n\n{code}"

if __name__ == "__main__":
    mcp.run()                           # runs over stdio by default
```

To **use** it: register the server in a host's config (e.g., Claude Desktop's `claude_desktop_config.json` or VS Code's MCP settings) pointing at this script. The host launches it, discovers `add`, `get_weather`, `app_info`, and `review_code`, and the LLM can now call the tools — **no host code written**.

```jsonc
// Example host config entry (Claude Desktop / VS Code)
{ "mcpServers": {
    "demo": { "command": "python", "args": ["/path/to/server.py"] }
}}
```

> 💡 Notice you wrote **only the server**. Every MCP-aware host can now use these capabilities — that's the N+M payoff in action. The SDK turns your type hints + docstrings into the tool schemas automatically (just like [function calling](../08_AI_Agents/02_Tool_Use_And_Function_Calling.md), but reusable everywhere).

---

## 6. Common Pitfalls

- ⚠️ **Confusing MCP with framework tools.** LangChain tools live *inside* a LangChain app; MCP tools live in a *separate server* usable by *any* host. Different scope.
- ⚠️ **Exposing too much.** A server with broad, destructive tools + weak auth is a big attack surface. Apply [least privilege & approval](../08_AI_Agents/06_Agent_Safety.md); MCP doesn't make tools safe by itself.
- ⚠️ **Prompt injection via resources.** Resource content (files, DB rows) is untrusted data — it can carry [injected instructions](../04_Prompt_Engineering/05_Prompt_Security.md). Treat resources like any RAG source.
- ⚠️ **Vague tool descriptions.** Discovery means the LLM picks tools from descriptions alone. Weak descriptions → wrong tool calls. Be precise (same rule as [function calling](../08_AI_Agents/02_Tool_Use_And_Function_Calling.md)).
- ⚠️ **stdio vs HTTP mismatch.** Local subprocess servers use stdio; remote ones use HTTP/SSE. Configure the transport the host expects.
- ⚠️ **Assuming universal support.** MCP adoption is wide and growing but not every app/model supports it yet. Check your host.

---

## 7. When to Use / When NOT to Use

**Use MCP when:** ✅ you want a tool/data integration usable across **multiple apps** (Claude Desktop, VS Code, your agent); ✅ you want to **reuse community servers** (GitHub, Postgres, filesystem); ✅ you're building a tool you'd like **others** to plug in; ✅ you want a clean **separation** between the AI app and integrations.

**Skip MCP when:** ❌ you have a **single app** with a couple of tools — inline [function calling](../08_AI_Agents/02_Tool_Use_And_Function_Calling.md) is simpler; ❌ the overhead of running a separate server isn't justified; ❌ your host doesn't support MCP yet.

> 🔑 **MCP pays off when integrations are *shared* across apps or teams.** For a one-off tool in one app, plain function calling is less ceremony. MCP is the *ecosystem* play: build once, plug in everywhere.

---

## 8. Exercises 🧪

1. **Run a server.** Build the §5 server and register it in Claude Desktop or VS Code. Confirm the host discovers `add` and `get_weather`.
2. **Add a tool.** Add a `multiply` tool. Restart the host and verify it appears automatically — no host code changed.
3. **Resource.** Add a resource that returns the contents of a local text file. Attach it as context in the host and ask a question about it.
4. **Use a community server.** Install an official MCP server (e.g., filesystem or GitHub) and connect it to your host. Explore its tools.
5. **Compare.** Implement the *same* `get_weather` as (a) inline OpenAI function calling and (b) an MCP server. When is each better?

---

## 9. Resources 🔗

- 🔗 [Model Context Protocol — Official Docs](https://modelcontextprotocol.io/) (free) — spec, concepts, quickstarts.
- 🔗 [MCP Introduction & Architecture](https://modelcontextprotocol.io/docs/concepts/architecture) (free) — hosts/clients/servers, primitives.
- 🔗 [Python MCP SDK](https://github.com/modelcontextprotocol/python-sdk) (free) — `FastMCP` and examples.
- 🔗 [Official MCP Servers](https://github.com/modelcontextprotocol/servers) (free) — ready-made servers (filesystem, GitHub, Postgres, …).

---

🎉 **You've finished Module 09 · Orchestration & Frameworks!** You now know the modern framework landscape: **LangChain/LCEL** for composing pipelines, **LlamaIndex** for data-centric RAG, **LangGraph** for stateful cyclic agents, **when to skip frameworks** and build raw, and **MCP** for standardized, reusable tool/data integrations. You can now choose the right level of abstraction for any LLM app.

➡️ **Next module:** [10 · Fine-Tuning Theory](../10_Fine_Tuning_Theory/01_When_To_Fine_Tune.md) — when adapting a model's *weights* beats prompting and RAG, and the methods (LoRA, QLoRA) that make it affordable.
