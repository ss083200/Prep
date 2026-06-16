# 03 · Advanced Patterns

> **Goal**: Move beyond single prompts to **multi-step prompting workflows** — prompt chaining, ReAct (reason + act with tools), tree-of-thought, and meta-prompting. These patterns are the conceptual bridge to AI agents and complex RAG pipelines.
> **Prerequisites**: [Core Techniques](02_Core_Techniques.md).
> **Time**: ~50 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

The [last note](02_Core_Techniques.md) was about making *one* prompt better. This note is about **stringing prompts together** (and letting the model use tools and explore options) to solve problems too big for a single shot.

> 🧒 **Everyday analogy — how a person tackles a big project.**
> - **Prompt chaining** = break a project into steps and do them in order (outline → draft → edit), passing each result to the next stage. Like an assembly line.
> - **ReAct** = think, then *do something* (look it up, use a calculator, search the web), see the result, think again. Like a detective who reasons *and* investigates.
> - **Tree-of-thought** = when stuck, brainstorm several approaches, explore the promising ones, and abandon dead ends. Like trying multiple routes in a maze.
> - **Meta-prompting** = ask the AI to *write or improve the prompt itself*. Like asking a colleague "how should I even phrase this request?"

These aren't magic — they're just **structured ways of using the four primitives** (zero/few-shot, CoT) from the previous note, arranged into workflows.

> 💡 **Punchline:** Hard problems get solved by *decomposition* — split into steps, let the model act and check its work, explore alternatives. This is exactly how [agents](../08_AI_Agents/01_Agent_Fundamentals.md) work under the hood.

---

## 1. Why This Matters

Single prompts hit a ceiling: complex tasks need **decomposition, tool access, and iteration**. These patterns:

- 🧩 **Break hard tasks into reliable steps** (each step is a simpler, testable prompt).
- 🔧 **Connect the model to the real world** (search, databases, code execution) via ReAct — the foundation of [agents](../08_AI_Agents/01_Agent_Fundamentals.md).
- 🌳 **Explore instead of committing** to the first (possibly wrong) idea.
- 🛠️ **Are debuggable and composable** — you can inspect and fix one stage without rewriting everything.

> 🔑 **Every AI agent and advanced RAG pipeline is built from these patterns.** Understanding them here makes Modules 07–09 click immediately.

---

## 2. Prompt Chaining

**Definition:** break a task into a **sequence of prompts**, where each step's output feeds the next. Instead of one giant do-everything prompt, you build a pipeline of focused steps.

```mermaid
graph LR
    I[Input] --> P1["Step 1: Extract key facts"]
    P1 --> P2["Step 2: Draft answer from facts"]
    P2 --> P3["Step 3: Critique & refine draft"]
    P3 --> O[Final output]
```

**Why it beats one mega-prompt:**
- Each step is **simpler and more reliable** (models do one thing well better than ten things at once).
- You can **inspect/validate** intermediate results and catch errors early.
- Steps are **reusable** and individually swappable/testable.
- Different steps can use **different models** (cheap model for extraction, strong model for reasoning).

```python
# Example: summarize → extract action items → format as email
def chain(client, transcript):
    summary = ask(client, f"Summarize this meeting in 3 sentences:\n{transcript}")
    actions = ask(client, f"List action items as bullets from this summary:\n{summary}")
    email   = ask(client, f"Write a polite follow-up email containing these action "
                           f"items:\n{actions}")
    return email
```

> 💡 **Common chains:** *extract → reason → format*; *generate → critique → revise* (self-refinement); *route → specialize* (classify the request, then send to a tailored prompt).

---

## 3. ReAct — Reason + Act

**Definition:** interleave **reasoning** ("Thought") with **actions** ("Act") that call external tools, observing the result before continuing. This lets the model use up-to-date, real-world information instead of relying only on (possibly stale or wrong) memory.

The loop, repeated until done:

```text
Thought:  I need the current population of Tokyo.
Action:   search("Tokyo population 2026")
Observation: ~14 million (city), ~37 million (metro)
Thought:  The user asked metro area. I have the answer.
Answer:   The Tokyo metro area has ~37 million people.
```

```mermaid
graph TD
    T[Thought: reason about next step] --> A[Action: call a tool]
    A --> O[Observation: tool result]
    O --> D{Done?}
    D -->|no| T
    D -->|yes| F[Final Answer]
```

**Why it works:** it grounds reasoning in **real observations**. The model doesn't have to *know* the answer — it can *look it up*, calculate, or query a database, then reason over the result. This combats hallucination and gives access to private/live data.

> 🔑 **ReAct is the blueprint for tool-using agents.** "Function calling" / "tool use" in modern APIs ([Module 05](../05_LLM_APIs_And_Integration/01_OpenAI_API_Mastery.md)) is the productized version of this pattern. Frameworks like LangChain/LangGraph ([Module 09](../09_Orchestration_And_Frameworks/01_Framework_Landscape.md)) implement the loop for you.

- ✅ **Use when:** the task needs external info (search, DB, APIs), calculation, or actions in a system.
- ⚠️ **Watch for:** infinite loops (cap the steps), tool errors, and the model hallucinating tool *outputs* — always feed *real* observations back.

---

## 4. Tree-of-Thought (ToT)

**Definition:** instead of one linear reasoning chain, the model **explores multiple reasoning branches**, evaluates them, and pursues the most promising — backtracking from dead ends. It's CoT + search.

```mermaid
graph TD
    R[Problem] --> A[Approach A]
    R --> B[Approach B]
    R --> C[Approach C]
    A --> A1["Evaluate: weak ❌"]
    B --> B1["Evaluate: promising ✅"]
    C --> C1["Evaluate: dead end ❌"]
    B1 --> B2["Expand B further - solution"]
```

**Why it works:** hard problems (puzzles, planning, creative search) often have a wrong "obvious" first step. Exploring and *scoring* several paths — then expanding the best — finds solutions a single greedy chain misses. It mimics deliberate problem-solving (consider options, prune, go deeper).

- ✅ **Use when:** problems with many possible approaches, planning, puzzles, where the first idea is often wrong.
- ⚠️ **Cost:** many model calls (generate branches + evaluate each). Expensive — reserve for genuinely hard problems. Often a lighter "generate 3 approaches, pick the best, then solve" approximates ToT cheaply.

> 💡 A practical, cheap cousin: ask the model to *propose 3 distinct strategies, briefly critique each, choose the best, then execute it* — all in one structured prompt.

---

## 5. Meta-Prompting

**Definition:** use the LLM to **generate, improve, or critique prompts** — prompting about prompting.

Common forms:
- **Prompt generation:** "Write an optimal system prompt for a customer-support bot that..."
- **Prompt improvement:** "Here's my prompt and its bad output. Rewrite the prompt to fix it."
- **Self-critique / reflexion:** the model reviews its *own* answer against criteria and revises ("Critique your answer for factual errors, then produce a corrected version.").

```python
meta = ask(client, """I want the model to extract invoice fields. My current prompt is:
'get the info from this invoice'
It gives inconsistent results. Rewrite it into a precise prompt that specifies
the exact fields and a JSON output schema.""")
# → returns a much better prompt you then use as your real prompt
```

**Why it works:** the model has seen countless high-quality prompts and instructions in training, so it's surprisingly good at articulating clear instructions — often better than a human first draft. Self-critique works because *evaluating* an answer is a different (often easier) task than *generating* it, catching mistakes the first pass missed.

> 💡 **Reflexion / self-refine loop:** generate → critique → revise can meaningfully boost quality, especially for writing and code. It's prompt chaining where the steps are "do it" then "check and fix it."

---

## 6. How These Compose (and Lead to Agents)

```mermaid
graph TD
    P[Primitives: zero/few-shot, CoT] --> CH[Prompt Chaining: sequence steps]
    P --> RA[ReAct: reason + use tools]
    P --> TT[Tree-of-Thought: explore + evaluate]
    P --> MP[Meta-prompting: improve prompts]
    CH --> AG["🤖 AI Agents = chaining + ReAct + memory + control loop"]
    RA --> AG["🤖 AI Agents = chaining + ReAct + memory + control loop"]
    TT --> AG["🤖 AI Agents = chaining + ReAct + memory + control loop"]
    MP --> AG["🤖 AI Agents = chaining + ReAct + memory + control loop"]
```

> 🔑 **An agent is essentially: a ReAct loop + prompt chaining + memory + a stopping condition.** Everything in [Module 08](../08_AI_Agents/01_Agent_Fundamentals.md) is built from the patterns in this note. You now have the vocabulary.

| Pattern | Core idea | Main cost | Leads to |
|---------|-----------|-----------|----------|
| Prompt chaining | sequence focused steps | multiple calls | pipelines, workflows |
| ReAct | reason + act with tools | tool calls, loops | **agents**, tool use |
| Tree-of-thought | explore + evaluate branches | many calls | planning, search |
| Meta-prompting | LLM improves prompts/answers | extra calls | self-refining systems |

---

## 7. Common Pitfalls

- ⚠️ **Over-engineering.** Don't reach for ToT/ReAct when a single good prompt works. Complexity costs latency, money, and reliability. Start simple.
- ⚠️ **No loop limits in ReAct.** Always cap iterations and handle tool failures, or you get infinite loops and runaway cost.
- ⚠️ **Trusting hallucinated observations.** In ReAct, the model may *fabricate* a tool result if you let it. Always execute the tool and feed back the *real* output.
- ⚠️ **Error propagation in chains.** A mistake in step 1 corrupts everything downstream. Validate intermediate outputs; add guards.
- ⚠️ **Unbounded cost in ToT.** Branch × depth × evaluation = call explosion. Prune aggressively or use the cheap "3-strategies" approximation.
- ⚠️ **Meta-prompt drift.** Auto-generated prompts can be verbose or subtly off. Review them; don't blindly deploy.

---

## 8. When to Use / When NOT to Use

| Use... | When | Avoid when |
|--------|------|-----------|
| **Chaining** | task has clear sequential sub-steps | a single prompt already works |
| **ReAct** | needs live data / tools / actions | task is pure text reasoning with no external needs |
| **Tree-of-thought** | hard search/planning, first idea often wrong | simple tasks (huge cost for no gain) |
| **Meta-prompting** | designing/improving prompts, self-refinement | latency-critical paths (adds round-trips) |

> 💡 **Golden rule:** add complexity only when a simpler approach measurably fails. Each pattern adds calls, latency, and failure modes.

---

## 9. Exercises 🧪

1. **Build a chain.** Implement a 3-step chain: (1) extract facts from an article, (2) draft a tweet thread, (3) critique and shorten it. Inspect each intermediate output.
2. **Manual ReAct.** Give the model a "search" tool (you can stub it). Ask a question requiring a lookup. Print the Thought/Action/Observation trace. Add a 5-step cap.
3. **Hallucinated observation test.** In your ReAct loop, *don't* run the tool one time — let the model imagine the result. Show how it confidently fabricates, proving why real observations matter.
4. **Cheap ToT.** Prompt the model to propose 3 distinct strategies for a tricky problem, critique each in one line, pick the best, then solve. Compare to a single CoT attempt.
5. **Meta-prompt your own prompt.** Take a mediocre prompt you've written. Ask the model to rewrite it for clarity and a strict output format. Use the result and compare outputs.

---

## 10. Resources 🔗

- 🔗 [ReAct Paper (Yao et al., 2022)](https://arxiv.org/abs/2210.03629) (free) — reasoning + acting; the basis of tool-using agents.
- 🔗 [Tree of Thoughts (Yao et al., 2023)](https://arxiv.org/abs/2305.10601) (free) — deliberate search over reasoning paths.
- 🔗 [Reflexion (Shinn et al., 2023)](https://arxiv.org/abs/2303.11366) (free) — self-critique to improve over iterations.
- 🔗 [Prompting Guide — Advanced](https://www.promptingguide.ai/techniques/react) (free) — practical write-ups with examples.

---

➡️ **Next:** [04 · Structured Output Prompting](04_Structured_Output_Prompting.md) — making models return clean, reliable JSON/XML your code can actually parse, with schema enforcement.
