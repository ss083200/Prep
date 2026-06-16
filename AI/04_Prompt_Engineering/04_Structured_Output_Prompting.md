# 04 · Structured Output Prompting

> **Goal**: Make LLMs return **clean, reliable, machine-parseable output** (usually JSON) that your backend code can consume without crashing. Learn the spectrum from "ask nicely" to **guaranteed schema enforcement** (JSON mode, function calling, structured outputs, grammar-constrained decoding).
> **Prerequisites**: [Prompting Fundamentals](01_Prompting_Fundamentals.md), [Decoding and Generation](../02_NLP_And_Language_Models/06_Decoding_And_Generation.md).
> **Time**: ~50 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

When an LLM is part of a *program* (not a chat window), you can't have it reply *"Sure! Here's the info you asked for 😊..."* — your code needs **predictable data**, like a JSON object with exact fields. Structured output prompting is how you force the model to reply in a strict format your code can parse every time.

> 🧒 **Everyday analogy — a form vs. a free-form letter.**
> Asking a free-text question is like getting a **handwritten letter** back — friendly, but every person formats it differently, and a computer can't reliably read it. Structured output is like giving them a **form with labeled boxes** to fill in. Everyone returns the same shape, and your software can read box "email," box "total," box "date" every single time.

The challenge: LLMs love to chat. Left alone they add greetings, explanations, and markdown fences around your JSON — breaking `json.loads()`. This note is about the techniques (from polite requests to *mathematically guaranteed* enforcement) that make output rock-solid.

> 💡 **Punchline:** "Please return JSON" works ~most of the time. For production, use the API's **structured output / function calling** features that *guarantee* valid JSON matching your schema. Don't parse-and-pray.

---

## 1. Why This Matters

The moment an LLM feeds another system — a database, an API, a UI, the next step in a [chain](03_Advanced_Patterns.md) — its output must be **structured and reliable**. This is the backbone of real backend GenAI:

- 🔌 **Integration:** extract `{name, email, amount}` to insert into a database.
- 🤖 **Tool/function calling:** the model must emit exact arguments for a function ([agents](../08_AI_Agents/01_Agent_Fundamentals.md) depend on this).
- 🧱 **Pipelines:** one step's structured output is the next step's input.
- 🛡️ **Reliability:** a single stray word ("Here's your JSON:") can crash a parser and take down a request.

> 🔑 **In production, "the model usually returns valid JSON" is not good enough.** One malformed response per thousand = thousands of failures at scale. You need *guarantees*, and modern APIs provide them.

---

## 2. The Core Concept — A Spectrum of Enforcement

There's a ladder from "hope" to "guarantee." Climb as high as your provider allows.

```mermaid
graph TD
    A["1. Prompt-only: 'Return JSON'<br/>❌ no guarantee"] --> B["2. JSON mode<br/>✅ valid JSON, ⚠️ any shape"]
    B --> C["3. Function calling / tools<br/>✅ matches a schema"]
    C --> D["4. Structured Outputs / constrained decoding<br/>✅✅ guaranteed to match schema"]
```

| Level | Mechanism | Guarantee | Use |
|-------|-----------|-----------|-----|
| 1. **Prompt-only** | "Respond ONLY with JSON: {...}" | None (best-effort) | quick scripts, any model |
| 2. **JSON mode** | API flag forcing syntactically valid JSON | Valid JSON, but *any* fields | when you just need parseable JSON |
| 3. **Function calling** | Provide a JSON Schema as a "tool" | Output fits the schema | tool use, agents, extraction |
| 4. **Structured Outputs** | Constrained decoding to a strict schema | **Guaranteed** schema match | production data extraction |

---

## 3. How It Works

### Level 1 — Prompt-only (works anywhere, guarantees nothing)

Tell the model exactly what to produce, show the schema, and forbid extra text.

```text
Extract the invoice fields. Respond with ONLY a JSON object, no markdown, no prose:
{"invoice_number": string, "total": number, "due_date": "YYYY-MM-DD"}

Invoice:
"""<invoice text>"""
```

Tips that raise reliability: provide the **exact schema**, give a **filled example** (few-shot), say **"no markdown / no explanation,"** and set **temperature 0**. Still — always wrap `json.loads()` in error handling.

### Level 2 — JSON mode

Many APIs have a flag that *forces* syntactically valid JSON (the decoder won't emit invalid JSON). You still describe the desired fields in the prompt; the API only guarantees it *parses*, not that the shape is right.

```python
resp = client.chat.completions.create(
    model="gpt-4o-mini",
    response_format={"type": "json_object"},   # guarantees valid JSON syntax
    messages=[
        {"role": "system", "content": "Output a JSON object with keys: sentiment, score."},
        {"role": "user", "content": "I love this product!"},
    ],
)
import json
data = json.loads(resp.choices[0].message.content)   # safe to parse
```

### Level 3 & 4 — Schema enforcement (the production answer)

Provide a **JSON Schema** (or a Pydantic model). The API constrains generation so the output **matches your schema exactly** — right keys, right types, required fields present. OpenAI calls this **Structured Outputs**; it also underlies **function/tool calling**.

```python
from pydantic import BaseModel
from openai import OpenAI
client = OpenAI()

class Invoice(BaseModel):
    invoice_number: str
    total: float
    due_date: str          # ISO date
    line_items: list[str]

resp = client.beta.chat.completions.parse(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": f"Extract invoice fields:\n{invoice_text}"}],
    response_format=Invoice,          # schema enforced by the API
)
invoice: Invoice = resp.choices[0].message.parsed   # already a typed object ✅
print(invoice.total)                                # no manual parsing, no crashes
```

> 🔑 **This is the gold standard:** you get back a typed object guaranteed to match `Invoice` — no string parsing, no missing-key crashes, no stray prose. Prefer this whenever your provider supports it.

---

## 4. The "Math"/Mechanism Behind It — Constrained Decoding

How can output be *guaranteed* valid? Recall the model picks each token from a probability distribution ([Decoding & Generation](../02_NLP_And_Language_Models/06_Decoding_And_Generation.md)). **Constrained decoding** masks out any token that would violate the schema *at each step*:

$$
P'(\text{token}) = \begin{cases} P(\text{token}) & \text{if it keeps output valid per the grammar} \\ 0 & \text{otherwise} \end{cases}
$$

```mermaid
graph LR
    M["Model's raw token probabilities"] --> G["Grammar/schema mask:<br/>zero out illegal tokens"]
    G --> R["Renormalize → sample only VALID tokens"]
    R --> O["Output that CANNOT break the schema"]
```

The schema is compiled into a **grammar** (often via a state machine / regex / context-free grammar). At every position, only tokens allowed by the grammar's current state can be sampled. So the output is **structurally impossible to be invalid**. Open-source tooling like **`outlines`**, **`guidance`**, **`jsonformer`**, and **llama.cpp GBNF grammars** do this locally; hosted APIs do it server-side.

> 💡 This is why "Structured Outputs" can promise 100% schema conformance while "please return JSON" cannot — one *masks the sampler*, the other just *asks politely*.

---

## 5. Code Example — Robust Extraction with a Fallback

```python
import json
from pydantic import BaseModel, ValidationError
from openai import OpenAI
client = OpenAI()

class Person(BaseModel):
    name: str
    age: int
    email: str | None = None

def extract_person(text: str) -> Person | None:
    try:
        # Preferred: schema-enforced structured output
        r = client.beta.chat.completions.parse(
            model="gpt-4o-mini",
            messages=[{"role": "user", "content": f"Extract the person:\n{text}"}],
            response_format=Person,
        )
        return r.choices[0].message.parsed
    except Exception:
        # Fallback for models/providers without structured outputs:
        r = client.chat.completions.create(
            model="gpt-4o-mini", temperature=0,
            response_format={"type": "json_object"},
            messages=[{"role": "user", "content":
                f'Return JSON {{"name","age","email"}} for:\n{text}'}],
        )
        try:
            return Person(**json.loads(r.choices[0].message.content))
        except (json.JSONDecodeError, ValidationError) as e:
            print("Parse failed:", e)      # log + retry/repair in production
            return None

print(extract_person("Dr. Aisha Khan, 41, reachable at aisha@example.com"))
```

> 🔑 **Always validate against a schema (Pydantic) even after JSON mode.** Valid JSON ≠ correct shape — the model could return `{"naem": ...}`. Pydantic catches it.

---

## 6. Common Pitfalls

- ⚠️ **Parsing prose-wrapped JSON.** Models add "Here's the JSON:" or ```` ```json ```` fences. Use JSON mode / structured outputs, or strip fences defensively.
- ⚠️ **Trusting JSON mode for *shape*.** It guarantees syntax, not your fields/types. Validate with a schema.
- ⚠️ **High temperature on extraction.** Use temperature 0 for deterministic, consistent structure.
- ⚠️ **Over-complex schemas.** Deeply nested, 50-field schemas hurt accuracy and may exceed support. Keep schemas flat and minimal; split into multiple calls if needed.
- ⚠️ **No `None`/optional handling.** Real data has missing fields. Make optional fields nullable, or the model invents values (hallucinated data!).
- ⚠️ **Forgetting unsupported providers.** Not every model supports structured outputs. Keep a prompt-only + validation fallback.
- ⚠️ **Letting the schema force hallucination.** If a required field isn't in the source, a strict schema *forces* the model to fabricate it. Make such fields optional/nullable and instruct "use null if not present."

---

## 7. When to Use / When NOT to Use

**Use structured output when:** ✅ output feeds code/DB/API/another step; ✅ building tool-calling agents; ✅ doing data extraction/classification at scale.

**Don't bother when:**
- ❌ Output is free-form prose for a human (an essay, a chat reply) — structure adds nothing.
- ❌ A quick one-off where you'll read the result yourself.

**Choosing a level:**
- Prototype / unsupported model → **prompt-only + Pydantic validation**.
- Need guaranteed valid JSON of arbitrary shape → **JSON mode**.
- Production extraction / agents → **Structured Outputs / function calling** (always prefer if available).

> 💡 Function/tool calling (next module) is structured output in disguise — the "function arguments" are just a schema-enforced JSON object. Same machinery.

---

## 8. Exercises 🧪

1. **Break the naive parser.** Ask a model "return JSON for this person" *without* JSON mode, 10×. Count how often `json.loads()` fails (fences, prose). Then switch to JSON mode and recount.
2. **Schema enforcement.** Define a Pydantic model with a nested list and an optional field. Extract from 5 messy inputs using structured outputs. Confirm every result is a valid typed object.
3. **Forced hallucination.** Make `email` a *required* field, then extract from text that has no email. Observe the model inventing one. Fix by making it `Optional` + "use null if absent."
4. **Local constrained decoding.** Try `outlines` or llama.cpp GBNF grammar to force a small model to emit JSON matching a schema. Confirm it can't produce invalid output.
5. **Fallback path.** Implement the §5 pattern. Simulate a provider without structured outputs (force the `except` branch) and verify the fallback + validation still returns clean data or `None`.

---

## 9. Resources 🔗

- 🔗 [OpenAI — Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs) (free) — schema-enforced JSON, the production standard.
- 🔗 [Pydantic docs](https://docs.pydantic.dev/) (free) — the validation library you'll use constantly for LLM output.
- 🔗 [Outlines (GitHub)](https://github.com/dottxt-ai/outlines) (free) — constrained/structured generation for open models.
- 🔗 [llama.cpp GBNF Grammars](https://github.com/ggerganov/llama.cpp/blob/master/grammars/README.md) (free) — grammar-constrained decoding locally.

---

➡️ **Next:** [05 · Prompt Security](05_Prompt_Security.md) — prompt injection, jailbreaks, and how to defend the LLM-powered systems you build.
