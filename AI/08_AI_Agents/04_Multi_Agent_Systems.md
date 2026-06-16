# 04 · Multi-Agent Systems

> **Goal**: Learn when and how to use *multiple* cooperating agents instead of one — the **orchestrator-worker (supervisor)**, **hierarchical**, **debate**, and **swarm/handoff** patterns. You'll understand the benefits (specialization, parallelism), the real costs (coordination, latency, compounding errors), and when a single agent is the wiser choice.
> **Prerequisites**: [Agent Architectures](03_Agent_Architectures.md), [Agent Fundamentals](01_Agent_Fundamentals.md).
> **Time**: ~40 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

One agent does everything itself. A **multi-agent system** splits the work across several agents, each specialized — like a company with departments instead of one person doing every job. A "manager" agent might break a task into pieces and hand each to a "specialist" agent (a researcher, a coder, a writer), then combine their results.

> 🧒 **Everyday analogy — one freelancer vs a small team.**
> A solo freelancer (single agent) handles the whole project but juggles every skill. A **team** (multi-agent) has a project manager who divides the work, a designer, a developer, and an editor — each great at one thing. Teams can do bigger projects and work in parallel, *but* they need coordination, meetings, and handoffs. More people isn't automatically better — sometimes the freelancer ships faster.

> 💡 **Punchline:** Multi-agent = several specialized agents coordinated to solve a task one agent can't (or can't do well). It buys specialization and parallelism at the cost of coordination overhead, latency, and more places to fail. Use it only when a single agent genuinely falls short.

---

## 1. Why This Matters

- 🧩 **Specialization.** A focused "SQL agent" or "code-review agent" with a tight toolset and prompt often outperforms one generalist agent trying to do everything.
- ⚡ **Parallelism.** Independent subtasks (research 5 sources) can run *simultaneously* across agents, cutting wall-clock time.
- 🪟 **Context management.** Splitting work keeps each agent's context focused and small, avoiding the "everything crammed in one prompt" problem.
- 🏗️ **It's where complex agentic products are heading** — but also where many over-engineer. Knowing the trade-offs is the real skill.

> 🔑 **Multi-agent shines when subtasks are *separable* and benefit from *specialization* or *parallelism*. It hurts when the task is tightly coupled — coordination cost then outweighs the benefit.**

---

## 2. The Core Concept — Agents as Tools

The key mental unlock: **an agent can be a tool for another agent.** From [Note 02](02_Tool_Use_And_Function_Calling.md), a tool is anything the model can invoke with inputs and get outputs. A whole sub-agent fits that shape:

```text
Orchestrator agent's tools:
   - research_agent(topic)   → returns a researched summary   (itself an agent!)
   - coding_agent(spec)      → returns working code           (itself an agent!)
   - writing_agent(draft)    → returns polished prose         (itself an agent!)
```

So "multi-agent" is often just **agents calling agents as tools** — the same loop nested. This makes the patterns below variations of *who calls whom, and how results combine.*

> 💡 **If you understand [tool calling](02_Tool_Use_And_Function_Calling.md), you already understand the mechanics of multi-agent systems.** The new part is the *coordination topology*.

---

## 3. How It Works — The Coordination Patterns

### 3.1 Orchestrator–Worker (Supervisor)
A central **orchestrator** decomposes the task, delegates subtasks to **worker** agents, and synthesizes their outputs. The most common, practical pattern.

```mermaid
graph TD
    O[Orchestrator] --> W1[Worker: Research]
    O --> W2[Worker: Code]
    O --> W3[Worker: Write]
    W1 --> O
    W2 --> O
    W3 --> O
    O --> R[Final result]
```
✅ Clear control, easy to reason about, supports parallel workers. ⚠️ Orchestrator is a bottleneck/single point of failure; delegation quality is everything.

### 3.2 Hierarchical
Orchestrators of orchestrators — a tree of supervisors and sub-teams for very large tasks. Scales the supervisor idea but multiplies coordination cost. Use sparingly.

### 3.3 Debate / Cooperative
Multiple agents propose and **critique** each other's answers (or argue opposing sides); a judge or consensus step picks the best. Improves quality on reasoning/decision tasks by surfacing disagreement. ⚠️ Costly (many calls); can converge on confident-but-wrong consensus.

### 3.4 Swarm / Handoff
No central boss — agents **hand off** control to one another based on the situation (e.g., a triage agent hands a billing question to the billing agent). Decentralized, flexible routing. ⚠️ Harder to trace; risk of handoff loops.

```mermaid
graph LR
    T[Triage agent] -->|billing| B[Billing agent]
    T -->|technical| Tech[Tech agent]
    B -->|needs refund auth| T
```

| Pattern | Control | Best for | Main risk |
|---------|---------|----------|-----------|
| **Orchestrator–Worker** | central | decomposable tasks, parallel subtasks | orchestrator bottleneck |
| **Hierarchical** | nested central | very large/complex projects | coordination overhead |
| **Debate** | peer + judge | quality on hard reasoning | high cost, false consensus |
| **Swarm/Handoff** | decentralized | routing by domain/specialty | loops, hard to trace |

---

## 4. The Mechanism — Why (and Why Not) Multi-Agent

**The case for** rests on two effects:
- **Specialization** — a narrowly-scoped agent (focused prompt + minimal tools) has less to get confused by, so it's more reliable on its slice.
- **Parallel context** — $N$ agents each handle a chunk with their *own* fresh context window, sidestepping single-context limits and "[lost in the middle](../07_RAG/04_Retrieval_And_Reranking.md)."

**The case against** — coordination isn't free, and errors **compound multiplicatively**. If each agent/handoff is 90% reliable, a chain of 5 is only $0.9^5 \approx 59\%$ reliable end-to-end:

$$P(\text{success}) \approx \prod_{i=1}^{N} p_i \quad\Rightarrow\quad \text{more agents} \Rightarrow \text{more ways to fail}$$

Plus: latency (sequential handoffs), cost (every agent is more LLM calls), and debuggability (tracing across agents is hard).

> 🔑 **Multi-agent adds reliability *within* each specialist but subtracts reliability *across* coordination.** It only wins when specialization/parallelism gains outweigh the compounding coordination losses. Anthropic's guidance: start single-agent; reach for multi-agent only when the task is clearly separable and benefits from parallel exploration (e.g., broad research).

---

## 5. Code Example — A Minimal Orchestrator–Worker System

Agents-as-tools, building on Notes 01–02. `pip install openai`.

```python
from openai import OpenAI
import concurrent.futures as cf
oai = OpenAI()

def agent(system, task, **kw):
    """A tiny specialized agent: focused system prompt + a task."""
    r = oai.chat.completions.create(model="gpt-4o-mini",
        messages=[{"role": "system", "content": system},
                  {"role": "user", "content": task}], **kw)
    return r.choices[0].message.content

# --- Specialized worker agents (each narrow + focused) ---
def researcher(topic): return agent("You are a precise researcher. Give 3 key facts.", topic)
def writer(notes):     return agent("You are an editor. Write a tight 2-sentence summary.", notes)

# --- Orchestrator: decompose → delegate (in parallel) → synthesize ---
def orchestrate(goal):
    subtopics = agent("Break the goal into 3 research subtopics, one per line.", goal).splitlines()
    subtopics = [s for s in subtopics if s.strip()][:3]

    with cf.ThreadPoolExecutor() as pool:                 # ⚡ workers run in PARALLEL
        findings = list(pool.map(researcher, subtopics))

    combined = "\n".join(findings)
    return writer(combined)                               # synthesize into final output

print(orchestrate("How do vector databases enable RAG?"))
# → orchestrator splits the topic, 3 researchers run concurrently, editor synthesizes
```

> 💡 Note the two real benefits in action: **specialization** (each agent has a tight role) and **parallelism** (`ThreadPoolExecutor` runs researchers simultaneously). In production, frameworks like [LangGraph](../09_Orchestration_And_Frameworks/03_LangGraph.md), CrewAI, AutoGen, or the OpenAI Agents SDK provide robust orchestration, state, and handoffs — but the core idea is exactly this.

---

## 6. Common Pitfalls

- ⚠️ **Reaching for multi-agent first.** Most tasks are better as a single agent or a [workflow](03_Agent_Architectures.md). Start simple; add agents only when needed.
- ⚠️ **Ignoring compounding errors.** Each handoff multiplies failure probability. Five mediocre agents can be worse than one good one.
- ⚠️ **Latency blow-up.** Sequential handoffs stack up wait time. Parallelize independent work; keep chains short.
- ⚠️ **Cost explosion.** Every agent and handoff is more LLM calls. A multi-agent system can cost many times a single agent.
- ⚠️ **Lost context between agents.** Information dropped at handoffs causes errors. Pass *sufficient* context explicitly.
- ⚠️ **Handoff loops.** In swarm patterns, agents can ping-pong forever. Add loop limits and clear termination.
- ⚠️ **Undebuggable.** Tracing a failure across many agents is hard. Invest in [observability](06_Agent_Safety.md) (log every agent's I/O).

---

## 7. When to Use / When NOT to Use

**Use multi-agent when:** ✅ the task **decomposes** into separable subtasks; ✅ subtasks benefit from **specialization** (distinct skills/tools) or **parallelism** (independent work); ✅ a single agent's context/tooling is genuinely overloaded; ✅ broad open-ended research where parallel exploration helps.

**Stick with a single agent when:**
- ❌ The task is **tightly coupled** (each step depends on the last) → coordination cost dominates.
- ❌ **Reliability/latency/cost** are critical and one agent suffices → fewer moving parts.
- ❌ You **haven't maxed out** a single well-designed agent yet → optimize that first.
- ❌ The steps are **fixed** → a [workflow](03_Agent_Architectures.md) beats both.

> 🔑 **Default to one agent. Graduate to multi-agent only when separability + specialization/parallelism clearly outweigh coordination overhead.** Complexity is a cost, not a feature.

---

## 8. Exercises 🧪

1. **Single vs multi.** Solve a research task with (a) one agent and (b) the §5 orchestrator. Compare quality, latency, and number of LLM calls.
2. **Parallel speedup.** Time the orchestrator with `ThreadPoolExecutor` vs sequential `map`. Quantify the parallelism benefit.
3. **Compounding errors.** Build a 4-agent chain. Inject a 20% error in one agent and observe end-to-end reliability. Relate it to the §4 formula.
4. **Handoff/swarm.** Implement a triage agent that routes "billing" vs "technical" questions to two specialists. Add a loop limit.
5. **Decision drill.** For five tasks (write one email; build a full app from a spec; answer a FAQ; analyze 10 documents in parallel; fix one bug), choose single vs multi-agent and justify with the §7 criteria.

---

## 9. Resources 🔗

- 🔗 [Anthropic — Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) (free) — orchestrator-worker and when to go multi-agent.
- 🔗 [Anthropic — Multi-Agent Research System](https://www.anthropic.com/engineering/built-multi-agent-research-system) (free) — a real production multi-agent case study.
- 🔗 [CrewAI](https://docs.crewai.com/) & [Microsoft AutoGen](https://microsoft.github.io/autogen/) (free, OSS) — popular multi-agent frameworks.
- 🔗 [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) (free) — handoffs and orchestration primitives.

---

➡️ **Next:** [05 · Memory for Agents](05_Memory_For_Agents.md) — how agents remember within a task and across sessions: short-term, long-term, episodic, and semantic memory.
