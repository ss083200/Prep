# 02 · Anthropic Claude API

> **Goal**: Work fluently with Anthropic's Claude API — the other major frontier provider. Learn the Messages API, how it differs from OpenAI, tool use, **extended thinking** (reasoning), and **prompt caching** (a huge cost/latency lever for RAG and agents).
> **Prerequisites**: [OpenAI API Mastery](01_OpenAI_API_Mastery.md).
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

Claude is a family of LLMs made by **Anthropic**, a direct competitor to OpenAI's GPT models. Talking to Claude from code is *almost identical* to talking to GPT — send messages, get a reply — with a few different conventions. If you know [the OpenAI note](01_OpenAI_API_Mastery.md), you already know 90% of this.

> 🧒 **Everyday analogy — a different brand of car.**
> Driving a Claude car vs. a GPT car: the steering wheel, pedals, and mirrors (messages, tools, streaming) are in nearly the same place. But a few buttons are arranged differently — the system prompt is its own knob rather than a message, and Claude has a couple of standout features (a "show your work" thinking mode and a "remember this so I don't re-pay for it" caching button). Once you find those buttons, you drive it the same way.

Why bother learning two providers? **Resilience and choice.** Production systems often support multiple providers so they can fail over, pick the best model per task, and avoid lock-in.

> 💡 **Punchline:** Claude = same send-messages/get-reply loop, with three things worth knowing: system prompt is a top-level field, **extended thinking** for hard reasoning, and **prompt caching** to slash cost on repeated context.

---

## 1. Why This Matters

- 🔁 **Multi-provider resilience:** if one provider has an outage, price hike, or quality regression, you switch. Don't single-source a critical dependency.
- 🧠 **Different strengths:** Claude models are widely favored for long-context work, careful instruction-following, writing, and coding. Knowing both lets you pick per task ([Model Selection](05_Model_Selection_Strategy.md)).
- 💰 **Prompt caching:** Claude's caching can cut cost up to ~90% and latency dramatically when you reuse large fixed context (system prompts, retrieved docs, tool definitions) — critical for RAG/agents.
- 📚 **Large context windows** make Claude common for document-heavy applications.

> 🔑 **A backend GenAI engineer should be comfortable with at least two providers.** OpenAI and Anthropic are the two you'll meet most.

---

## 2. The Core Concept — The Messages API

Same idea as chat completions, with three notable differences highlighted below.

```python
import anthropic
client = anthropic.Anthropic()           # reads ANTHROPIC_API_KEY from env

resp = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,                     # ⚠️ REQUIRED in Anthropic's API
    system="You are a concise assistant.",   # ← top-level, NOT a message
    messages=[
        {"role": "user", "content": "Explain TCP in one sentence."},
    ],
)
print(resp.content[0].text)              # content is a LIST of blocks
print(resp.usage)                        # input_tokens, output_tokens
```

### Key differences vs. OpenAI

| Aspect | OpenAI | Anthropic (Claude) |
|--------|--------|--------------------|
| System prompt | a message with `role: "system"` | a top-level `system=` parameter |
| `max_tokens` | optional | **required** |
| Response text | `choices[0].message.content` (string) | `content[0].text` (list of content **blocks**) |
| Roles | system/user/assistant/tool | user/assistant (no system role; tools via blocks) |
| Message order | flexible | must **alternate** user/assistant, start with user |

> ⚠️ **Common first-time errors:** forgetting `max_tokens` (request fails), trying to send a `system` *message* (use the `system=` field), and treating `content` as a string (it's a list of blocks — text, tool_use, thinking, etc.).

---

## 3. How It Works — Tool Use

Conceptually identical to OpenAI ([§3 there](01_OpenAI_API_Mastery.md)): the model emits a `tool_use` block; you run the real function; you send back a `tool_result` block.

```python
tools = [{
    "name": "get_weather",
    "description": "Get current temperature for a city.",
    "input_schema": {                       # note: "input_schema", not "parameters"
        "type": "object",
        "properties": {"city": {"type": "string"}},
        "required": ["city"],
    },
}]

messages = [{"role": "user", "content": "Weather in Tokyo?"}]
r = client.messages.create(model="claude-sonnet-4-20250514", max_tokens=1024,
                           tools=tools, messages=messages)

if r.stop_reason == "tool_use":
    tool = next(b for b in r.content if b.type == "tool_use")
    result = get_weather(**tool.input)                      # you run it
    messages += [
        {"role": "assistant", "content": r.content},        # echo the tool_use
        {"role": "user", "content": [{                      # return the result
            "type": "tool_result", "tool_use_id": tool.id,
            "content": str(result),
        }]},
    ]
    final = client.messages.create(model="claude-sonnet-4-20250514", max_tokens=1024,
                                   tools=tools, messages=messages)
    print(final.content[-1].text)
```

> 🔑 Same [ReAct](../04_Prompt_Engineering/03_Advanced_Patterns.md) loop, same [security cautions](../04_Prompt_Engineering/05_Prompt_Security.md) — validate tool inputs, least privilege.

---

## 4. Standout Features

### 4.1 Extended thinking (reasoning mode)

Claude can produce an explicit internal **reasoning** phase before its answer — better for hard math, logic, and multi-step planning. You enable it and give it a token budget.

```python
r = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=4096,
    thinking={"type": "enabled", "budget_tokens": 2000},   # let it "think"
    messages=[{"role": "user", "content": "Solve this logic puzzle: ..."}],
)
# Response contains a `thinking` block + the final `text` block.
```

> 💡 Like OpenAI's o-series, this is **built-in chain-of-thought**. When using it, *don't* also force "think step by step" prompting — let the model manage its own reasoning. Use it for genuinely hard problems; it costs more tokens.

### 4.2 Prompt caching (the cost killer) 💰

If you send the **same large prefix** repeatedly — a big system prompt, tool definitions, or retrieved documents — caching stores it server-side so you don't re-pay full price each call. Mark cacheable blocks with `cache_control`.

```python
r = client.messages.create(
    model="claude-sonnet-4-20250514", max_tokens=1024,
    system=[{
        "type": "text",
        "text": LARGE_FIXED_CONTEXT,                # e.g., a long policy doc
        "cache_control": {"type": "ephemeral"},     # cache this prefix
    }],
    messages=[{"role": "user", "content": "Question about the doc above"}],
)
```

```mermaid
graph LR
    A["Call 1: write big prefix to cache (small surcharge)"] --> B["Call 2..N: reuse cache"]
    B --> C["Cached tokens billed ~10% of normal → big savings + faster"]
```

> 🔑 **Massive lever for RAG/agents/chatbots** where a large context (system rules, knowledge, conversation history) repeats across calls. Can cut cost ~90% and latency on the cached portion. (OpenAI also offers automatic prompt caching; details differ — more in [Cost & Caching](06_Cost_Rate_Limits_Caching.md).)

---

## 5. Code Example — A Provider-Agnostic Wrapper

In production you often want **one interface** over both providers so you can switch/fall back. (Or use a unified library like LiteLLM — see [note 03](03_Open_Source_And_Local_Models.md)/[09](../09_Orchestration_And_Frameworks/01_Framework_Landscape.md).)

```python
def chat(provider, system, user, max_tokens=1024):
    if provider == "openai":
        from openai import OpenAI
        r = OpenAI().chat.completions.create(
            model="gpt-4o-mini", max_tokens=max_tokens,
            messages=[{"role": "system", "content": system},
                      {"role": "user", "content": user}])
        return r.choices[0].message.content
    elif provider == "anthropic":
        import anthropic
        r = anthropic.Anthropic().messages.create(
            model="claude-sonnet-4-20250514", max_tokens=max_tokens,
            system=system,
            messages=[{"role": "user", "content": user}])
        return r.content[0].text

# Now you can fail over: try one, fall back to the other on error.
```

> 💡 Normalizing the two APIs behind one function is a common production pattern — it isolates provider quirks (system field, content blocks, `max_tokens`) in one place.

---

## 6. Common Pitfalls

- ⚠️ **Omitting `max_tokens`.** Required by Anthropic — the call fails without it.
- ⚠️ **Sending a `system` message.** Claude has no system *role*; use the top-level `system=` field.
- ⚠️ **Treating `content` as a string.** It's a list of blocks — iterate to find `text`/`tool_use`/`thinking`.
- ⚠️ **Breaking user/assistant alternation.** Messages must alternate and start with `user`. Two user messages in a row errors.
- ⚠️ **Not using prompt caching with repeated large context.** You overpay massively on RAG/agent workloads. Cache fixed prefixes.
- ⚠️ **Forcing CoT on extended-thinking mode.** Redundant and can hurt — let it think on its own.
- ⚠️ **Assuming OpenAI tool schema works verbatim.** Field names differ (`input_schema` vs `parameters`, `tool_result` blocks).

---

## 7. When to Use Claude vs. OpenAI

| Lean Claude when... | Lean OpenAI when... |
|---------------------|---------------------|
| ✅ Long-context document work | ✅ You want the broad OpenAI-compatible ecosystem |
| ✅ Careful instruction-following / writing / coding | ✅ Native vision + huge tooling/cookbook coverage |
| ✅ You want strong prompt caching for repeated context | ✅ You need a capability/model only OpenAI offers |
| ✅ Multi-provider resilience (pair with OpenAI) | ✅ Existing code already targets it |

> 💡 **It's not either/or.** Mature systems support both and route per task/cost/availability. Full decision framework in [Model Selection Strategy](05_Model_Selection_Strategy.md). Benchmarks shift constantly — re-evaluate on *your* tasks, not leaderboards alone.

---

## 8. Exercises 🧪

1. **Hello Claude.** Make a Messages API call. Note the three differences from OpenAI you hit (system field, `max_tokens`, content blocks).
2. **Tool use.** Port your `get_weather` flow to Claude. Mind `input_schema` and `tool_result` blocks.
3. **Extended thinking.** Enable thinking on a hard logic puzzle. Inspect the `thinking` block. Compare answer quality to thinking disabled.
4. **Prompt caching savings.** Send a 2,000-token fixed system doc with caching, then ask 5 different questions. Compare `usage` (cached vs. uncached input tokens) and estimate the savings.
5. **Provider-agnostic wrapper.** Finish the §5 `chat()` function and add a try/except fallback: if OpenAI errors, call Anthropic. Test by using a bad OpenAI key.

---

## 9. Resources 🔗

- 🔗 [Anthropic API Documentation](https://docs.anthropic.com/en/api/getting-started) (free) — official Messages API reference.
- 🔗 [Anthropic — Tool Use Guide](https://docs.anthropic.com/en/docs/build-with-claude/tool-use) (free) — schema and flow details.
- 🔗 [Anthropic — Prompt Caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) (free) — the cost/latency lever in depth.
- 🔗 [Anthropic — Extended Thinking](https://docs.anthropic.com/en/docs/build-with-claude/extended-thinking) (free) — when and how to use reasoning mode.

---

➡️ **Next:** [03 · Open Source & Local Models](03_Open_Source_And_Local_Models.md) — run models yourself with Ollama, llama.cpp, and vLLM for privacy, cost, and control.
