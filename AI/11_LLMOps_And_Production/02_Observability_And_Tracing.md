# 02 · Observability & Tracing

> **Goal**: Learn how to *see inside* a running LLM application — every prompt, response, token, tool call, latency, and cost — so you can debug failures, monitor quality, and control spend in production. You'll learn the three pillars (traces, metrics, logs) adapted for LLMs, the **span/trace** model for multi-step chains and agents, what to capture, and how tools like LangSmith, Langfuse, and OpenTelemetry implement it.
> **Prerequisites**: [LLM Evaluation Frameworks](01_LLM_Evaluation_Frameworks.md), [Agent Fundamentals](../08_AI_Agents/01_Agent_Fundamentals.md), [LangGraph](../09_Orchestration_And_Frameworks/03_LangGraph.md).
> **Time**: ~40 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

When a normal web app misbehaves, you read the logs. LLM apps are harder: a single user request might fan out into *many* steps — embed a query, search a vector DB, rerank, build a prompt, call the model, run a tool, call the model again. When the final answer is wrong, *which* step caused it? Without visibility you're blind. **Observability** is instrumenting your app so every step is recorded — the exact prompt sent, the exact response, how long it took, how many tokens it burned, and how the steps connect — so you can reconstruct and debug any request after the fact.

> 🧒 **Everyday analogy — a flight recorder (black box).**
> A plane's black box records everything during a flight so that, if something goes wrong, investigators can replay exactly what happened and why. Observability is a black box for your LLM app: it records each step of every request so you can replay a bad answer and pinpoint where it went off course.

> 💡 **Punchline:** Observability = **traces** (the step-by-step record of a request, broken into nested **spans**) + **metrics** (aggregated numbers: latency, cost, error rate, quality) + **logs**. For LLMs you specifically capture the *prompt, response, tokens, cost, latency, and tool calls* at every step — so debugging an agent or RAG chain becomes possible.

---

## 1. Why This Matters

- 🕵️ **Multi-step opacity.** RAG and [agents](../08_AI_Agents/01_Agent_Fundamentals.md) chain many calls. When output is wrong, you must find *which* step failed — impossible without per-step traces.
- 💸 **Cost & latency are invisible otherwise.** LLM calls cost money and time per token. You can't optimize ([Note 04](04_Cost_Optimization.md)) what you don't measure.
- 📉 **Quality drifts silently.** Prompts that worked may degrade as inputs shift or models update. Monitoring + [evals](01_LLM_Evaluation_Frameworks.md) on live traffic catch it.
- 🐛 **Reproducing failures.** "The bot gave a weird answer yesterday" is undebuggable without a recorded trace of that exact request.

> 🔑 **You cannot operate, debug, or optimize an LLM system you can't observe.** Tracing turns "it's broken somewhere" into "step 3's retrieval returned junk."

---

## 2. The Core Concept — Traces and Spans

LLM observability borrows from distributed tracing. The key structure:

```text
TRACE   = one full request (e.g., a user's question → final answer)
 └─ SPAN = one unit of work within it (one LLM call, one retrieval, one tool)
     └─ spans NEST to mirror the call hierarchy
```

```mermaid
graph TD
    T["TRACE: 'What's our refund policy?'"] --> S1["span: retrieve (vector search) — 40ms"]
    T --> S2["span: rerank — 120ms"]
    T --> S3["span: LLM call — 1.8s, 850 tokens, $0.003"]
    S3 --> S4["span: tool call get_policy — 60ms"]
    S3 --> S5["span: LLM call (final) — 1.2s, 400 tokens"]
```

Each **span** records: name, start/end (→ latency), inputs, outputs, and metadata. For LLM spans specifically you capture **prompt, response, model, token counts, and cost**. Nesting shows how a request decomposed — so you can expand the slow/wrong span and see exactly what happened.

| Pillar | What it is | LLM example |
|--------|-----------|-------------|
| **Traces** | step-by-step record of one request | the full RAG/agent run above |
| **Metrics** | aggregated numbers over many requests | p95 latency, $/request, error rate, avg quality |
| **Logs** | timestamped event records | "retrieval returned 0 docs for query X" |

> 💡 **The trace is the unit of debugging; the span is where you find the culprit.** Metrics tell you *that* something's wrong across many requests; traces tell you *why* for one.

---

## 3. How It Works — What to Capture

For each LLM/step, instrument and record:

```mermaid
graph LR
    R[Request] --> C[Capture per span:]
    C --> P[prompt / inputs]
    C --> O[response / outputs]
    C --> M[model + params]
    C --> TK[token counts in/out]
    C --> CO[cost]
    C --> L[latency]
    C --> TC[tool calls + results]
    C --> ME[user/session/metadata]
```

- **Prompt & response** — the *exact* text sent and received (the #1 debugging artifact). Redact PII as needed.
- **Model & parameters** — which model, temperature, etc. (for reproducing and A/B attribution).
- **Tokens & cost** — input/output token counts → cost per call → cost per request → cost per user.
- **Latency** — per span and end-to-end; find the slow step.
- **Tool calls** — for agents, what tools were called with what args and results ([agent loop](../08_AI_Agents/01_Agent_Fundamentals.md)).
- **Metadata** — user id, session, request id, app version — to slice metrics and find affected users.
- **Quality signals** — attach [eval scores](01_LLM_Evaluation_Frameworks.md) and user feedback (👍/👎) to traces for online quality monitoring.

> 🔑 **Capture prompt, response, tokens, cost, latency, and tool calls on every step — plus metadata to slice by.** That's enough to debug failures, attribute cost, and monitor quality.

---

## 4. The Mechanism — Tooling & Standards

You rarely build tracing from scratch. The landscape:

| Tool | What it is | Notes |
|------|-----------|-------|
| **LangSmith** | LangChain's tracing/eval platform | deep [LangChain](../09_Orchestration_And_Frameworks/01_LangChain.md)/[LangGraph](../09_Orchestration_And_Frameworks/03_LangGraph.md) integration; works standalone too |
| **Langfuse** | open-source LLM observability | self-hostable, framework-agnostic, tracing + evals + prompt mgmt |
| **Arize Phoenix** | open-source LLM/ML observability | strong on tracing, eval, drift |
| **OpenTelemetry (OTel)** | vendor-neutral observability *standard* | emerging **GenAI semantic conventions** for LLM spans; export to any backend |

Two ways to instrument:
- **Auto-instrumentation** — frameworks emit traces automatically. With LangChain/LangGraph, setting env vars routes traces to LangSmith with zero code changes; SDKs/decorators do the same for Langfuse/Phoenix.
- **Manual spans** — wrap your own functions with a decorator/context manager to create spans (needed for raw, [framework-free](../09_Orchestration_And_Frameworks/04_Building_Without_Frameworks.md) code).

**Why OpenTelemetry matters:** it's the same standard your non-LLM services already use. Emitting LLM traces as OTel spans (via the GenAI conventions) means LLM observability plugs into your *existing* monitoring stack (Grafana, Datadog, etc.) instead of being a silo.

> 💡 **Prefer a tool with auto-instrumentation for your framework; standardize on OpenTelemetry so LLM traces live alongside the rest of your system telemetry.**

---

## 5. Code Example — Tracing a RAG Call

Two approaches: zero-code with LangSmith, and explicit spans with Langfuse for raw code.

```python
# --- APPROACH A: LangSmith auto-tracing (zero code changes) ---
# Just set env vars; every LangChain/LangGraph run is traced automatically:
#   export LANGSMITH_TRACING=true
#   export LANGSMITH_API_KEY=ls_...
# Then run your normal chain — traces (prompts, tokens, latency) appear in the UI.

# --- APPROACH B: Manual spans for framework-free code (Langfuse) ---
from langfuse import Langfuse, observe
from openai import OpenAI
lf = Langfuse()
oai = OpenAI()

@observe()                                  # creates a span for this function
def retrieve(query):
    # ... your vector search ...
    return ["Refunds are allowed within 30 days."]

@observe()                                  # nested span under the trace
def generate(query, context):
    return oai.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user",
                   "content": f"Context: {context}\n\nQ: {query}"}]
    ).choices[0].message.content

@observe()                                  # the top-level TRACE
def rag(query):
    ctx = retrieve(query)                   # span 1
    answer = generate(query, ctx)           # span 2 (nested LLM call)
    return answer

print(rag("What is the refund window?"))
# The Langfuse UI now shows: trace 'rag' → span 'retrieve' → span 'generate'
# with prompts, responses, token counts, cost, and latency for each step.
```

> 💡 Whether auto or manual, the payoff is the same: open a trace, expand the failing span, and read the *exact* prompt/response/tokens that produced a bad answer. Attach 👍/👎 and eval scores to these traces for live quality dashboards.

---

## 6. Common Pitfalls

- ⚠️ **No tracing at all.** Debugging LLM apps by print statements or guesswork. Instrument from day one — it's far cheaper than debugging blind later.
- ⚠️ **Not capturing the exact prompt.** Logging only the template, not the *rendered* prompt with variables filled in. The rendered text is what you need.
- ⚠️ **Logging PII unredacted.** Traces contain user inputs/outputs — real personal data. Redact/mask sensitive fields and respect retention/governance ([Note 05](05_Security_OWASP_LLM.md)).
- ⚠️ **Metrics without traces (or vice versa).** Metrics tell you *something's* wrong; traces tell you *what*. You need both.
- ⚠️ **Ignoring cost/token capture.** Without per-call tokens you can't attribute or optimize spend.
- ⚠️ **Siloed LLM observability.** A separate tool disconnected from your main monitoring. Use OpenTelemetry so it integrates.
- ⚠️ **Sampling away the failures.** Aggressively sampling traces can drop the rare failing requests you most need. Keep errors/low-score traces.

---

## 7. When to Use / When NOT to Use

| Situation | Approach |
|-----------|----------|
| Any production LLM app | full tracing + metrics + alerting — non-negotiable |
| LangChain/LangGraph app | **LangSmith** auto-tracing (or Langfuse) |
| Framework-free / raw code | **Langfuse/Phoenix** decorators or **OTel** manual spans |
| Existing observability stack | emit **OpenTelemetry** GenAI spans into it |
| Quick local experiment | lightweight logging may suffice |

**Keep it minimal when:** ❌ a throwaway prototype or notebook experiment — print/logging is fine until it's real.

> 🔑 **For anything user-facing, tracing is table stakes.** Pick a tool that auto-instruments your framework, capture prompt/response/tokens/cost/latency per span, redact PII, and standardize on OpenTelemetry so LLM telemetry joins the rest of your system.

---

## 8. Exercises 🧪

1. **Trace a chain.** Add LangSmith (or Langfuse) to a RAG or agent app. Run a request and explore the resulting trace and spans.
2. **Find the slow step.** In a multi-step trace, identify which span dominates latency. How would you speed it up?
3. **Debug a bad answer.** Deliberately make retrieval return irrelevant context. Use the trace to confirm the failure is in the retrieval span, not the LLM.
4. **Cost per request.** From token counts in your traces, compute the average cost per request. Which step costs most?
5. **Redaction.** Add masking so emails/phone numbers in inputs are redacted before being stored in traces. Verify it works.

---

## 9. Resources 🔗

- 🔗 [Langfuse Docs](https://langfuse.com/docs) (free, OSS) — open-source LLM tracing, evals, prompt management.
- 🔗 [LangSmith Docs](https://docs.smith.langchain.com/) (free tier) — tracing & evaluation for LangChain/LangGraph and beyond.
- 🔗 [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/) (free) — the emerging standard for LLM spans.
- 🔗 [Arize Phoenix](https://github.com/Arize-ai/phoenix) (free, OSS) — tracing, evaluation, and drift for LLM apps.

---

➡️ **Next:** [03 · Deployment Patterns](03_Deployment_Patterns.md) — how to actually serve LLM apps: API providers vs self-hosted GPU serving, serverless, and the architecture choices behind them.
