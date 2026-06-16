# 04 · Interview Prep

> **Goal**: Prepare you for **GenAI / LLM engineering interviews** — 60+ real questions with concise answers, organized by topic, plus system-design scenarios and a study strategy. Every answer links back to the module where you learned it, so this doubles as a full-curriculum review.
> **Prerequisites**: Ideally Modules 01–12. This note reviews the whole curriculum through an interview lens.
> **Time**: ~30 min to skim; days to practice properly.

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

GenAI interviews aren't (mostly) about coding puzzles — they test whether you *understand* how LLMs work and can *design* real systems with them. Interviewers ask things like "when would you use RAG vs fine-tuning?", "how do you stop a chatbot from hallucinating?", or "design a system to chat with 10,000 companies' documents." If you've worked through this curriculum, you already know the answers — this note just frames them the way interviews expect.

> 🧒 **Everyday analogy — a driving test, not a mechanic's exam.**
> They don't ask you to rebuild the engine (train an LLM from scratch). They watch whether you can *drive safely in traffic* — make good decisions, handle edge cases, explain your choices. GenAI interviews test judgment and design, not memorized internals.

> 💡 **Punchline:** Master the **decision questions** (RAG vs FT, when to use an agent, how to evaluate) and the **system-design scenarios** (design a RAG SaaS). Answer with trade-offs, not buzzwords. Below: 60+ Q&As + 4 design scenarios.

---

## 1. Why This Matters

- 💼 **GenAI roles are booming and pay well.** "LLM/AI engineer" is one of the most in-demand titles; these questions are what they actually ask.
- 🎯 **Judgment > trivia.** Interviewers reward *trade-off reasoning* ("it depends, because…"), exactly what this curriculum drilled.
- 🔁 **Best final review.** Explaining concepts out loud is the strongest way to cement them — interview prep *is* studying.
- 🗣️ **Communication counts.** Being able to explain RAG to a non-expert is itself a tested skill.

> 🔑 **Answer every "which should I use?" question with trade-offs and a recommendation — never a one-word answer.**

---

## 2. The Core Concept — The Four Question Types

```mermaid
graph TD
    A[Conceptual:<br/>'How does attention work?'] --> R[Explain clearly, with intuition]
    B[Decision/Trade-off:<br/>'RAG or fine-tune?'] --> R2[Compare, then recommend]
    C[System Design:<br/>'Design a doc chatbot'] --> R3["Requirements - architecture - trade-offs"]
    D[Practical/Debug:<br/>'Answers are wrong, why?'] --> R4[Systematic diagnosis]
```

> 💡 Each type wants a different shape of answer. Conceptual → clear explanation. Decision → comparison + pick. Design → structured walkthrough. Debug → systematic reasoning. Practice all four.

---

## 3. Conceptual Questions (With Short Answers)

**Fundamentals** ([Module 02](../02_How_LLMs_Work/01_Transformer_Architecture.md))
1. **What is a transformer?** A neural architecture using self-attention to process all tokens in parallel, weighing how much each token attends to others. Replaced RNNs.
2. **What is attention?** A mechanism that computes, for each token, a weighted sum of all tokens' values based on query-key similarity — letting the model focus on relevant context.
3. **What's a token?** A sub-word unit (via BPE) the model actually processes; ~4 chars/0.75 words in English.
4. **What are embeddings?** Dense vectors representing meaning; similar meanings → nearby vectors. Basis of semantic search.
5. **Encoder vs decoder vs encoder-decoder?** Encoder (BERT) = understanding; decoder (GPT) = generation; enc-dec (T5) = seq-to-seq like translation.
6. **What are parameters?** The learned weights. More ≈ more capacity, more compute/memory.
7. **What's the context window?** The max tokens (input+output) the model can attend to at once.
8. **Temperature?** Sampling randomness: low = deterministic/focused, high = diverse/creative.
9. **What are scaling laws?** Loss falls predictably with more compute/data/params; Chinchilla → train smaller models on more data.
10. **Why do LLMs hallucinate?** They predict plausible tokens, not retrieve facts; no built-in truth check. → mitigate with RAG/grounding.

**Prompting** ([Module 04](../04_Prompt_Engineering/01_Prompting_Fundamentals.md))
11. **Zero/one/few-shot?** Zero = no examples, few = a few examples in the prompt to steer behavior.
12. **Chain-of-thought?** Prompting the model to reason step by step → better on multi-step tasks.
13. **Self-consistency?** Sample multiple reasoning paths, majority-vote the answer.
14. **System vs user vs assistant roles?** System = behavior/rules; user = input; assistant = model output.
15. **How to get reliable JSON?** Structured outputs / JSON mode + a schema (Pydantic), not "please return JSON."
16. **What is prompt injection?** Malicious text overriding your instructions; mitigate by treating input as data + validating output.

**RAG** ([Module 07](../07_RAG/01_RAG_Architecture.md))
17. **What is RAG?** Retrieve relevant documents, inject them into the prompt, generate a grounded answer.
18. **Why RAG over a bigger context window?** Cheaper, scales to huge corpora, updatable, and focuses the model on relevant text.
19. **Chunking — why and how?** Split docs so retrieval is granular; ~300–500 tokens with overlap; tune to content.
20. **Dense vs sparse retrieval?** Dense = embeddings (semantic); sparse = BM25 (keyword); hybrid combines both via RRF.
21. **What's reranking?** A cross-encoder re-scores top candidates for relevance after initial retrieval → big quality gain.
22. **How do you evaluate RAG?** The RAG triad: context relevance, faithfulness (grounded?), answer relevance.
23. **How to reduce hallucination in RAG?** "Answer only from context," cite sources, good retrieval, "say I don't know."
24. **What's a vector database?** Stores embeddings + does fast approximate nearest-neighbor search with metadata filtering.

**Agents** ([Module 08](../08_AI_Agents/01_Agent_Fundamentals.md))
25. **What is an agent?** LLM + tools + a loop + memory: it decides actions, executes tools, observes, repeats.
26. **ReAct?** Reason + Act: interleave thinking and tool calls.
27. **Function/tool calling?** The model emits a structured request to run a function; your code executes and returns the result.
28. **When NOT to use an agent?** When a fixed workflow suffices — agents are slower, costlier, less reliable.
29. **How do you keep agents safe?** Least privilege, sandboxing, human approval for risky actions, step caps.
30. **Agent memory types?** Short-term (context), long-term semantic (RAG), episodic, procedural.

**Fine-tuning** ([Module 10](../10_Fine_Tuning_Theory/01_When_To_Fine_Tune.md))
31. **RAG vs fine-tuning?** RAG adds *knowledge*; fine-tuning changes *behavior/form/skill*. Not interchangeable; often combined.
32. **What is LoRA?** Freeze the base, train small low-rank adapter matrices → cheap, fast fine-tuning.
33. **QLoRA?** LoRA on a 4-bit quantized base → fine-tune big models on one GPU.
34. **SFT vs RLHF vs DPO?** SFT = imitate examples; RLHF = optimize to a reward from human prefs; DPO = preference tuning without RL.
35. **What is catastrophic forgetting?** Fine-tuning degrades prior general abilities; mitigate with PEFT, fewer epochs, mixed data.
36. **How much data to fine-tune?** Often hundreds–thousands of *high-quality* examples; quality > quantity.

**Production / LLMOps** ([Module 11](../11_LLMOps_And_Production/01_LLM_Evaluation_Frameworks.md))
37. **How do you evaluate an LLM app?** Task-specific eval sets, automated metrics + LLM-as-judge, human review; run as CI.
38. **What is LLM-as-judge and its biases?** Using an LLM to score outputs; biases: position, verbosity, self-preference — calibrate vs humans.
39. **How do you cut LLM costs?** Smaller models/routing, caching (exact/semantic/prompt), shorter prompts, output caps, batching.
40. **How do you reduce latency?** Streaming, smaller/faster models, caching, parallelizing retrieval.
41. **Why observability for LLMs?** Non-deterministic + costly; you need traces of prompts/responses/tokens/cost/latency to debug.
42. **How do you deploy an open model?** An inference server (vLLM/TGI) with continuous batching + an OpenAI-compatible API.
43. **OWASP LLM top risks?** Prompt injection, sensitive info disclosure, insecure output handling, excessive agency.
44. **How do you handle PII?** Redact before sending/logging, minimize data, retention + deletion policies, check provider data terms.
45. **Reliability patterns?** Timeouts, retries with backoff+jitter, fallback chains, circuit breakers, rate limiting/queuing.

> 💡 These are *short* answers — in interviews, expand the relevant ones with an example and a trade-off. Each links to its module if you need to go deeper.

---

## 4. Decision / Trade-off Questions (The Differentiators)

These separate strong candidates. Always: **state the trade-off → give a rule → recommend.**

46. **RAG vs fine-tuning vs long-context?** Knowledge that changes → RAG; behavior/style/skill → fine-tune; small/static facts → long-context prompt. Often RAG + fine-tune together.
47. **Agent vs fixed workflow?** Unknown/variable steps → agent; known steps → workflow (cheaper, more reliable). Default to workflow.
48. **Build vs buy a framework?** Prototype/standard → framework; full control/perf-critical/simple → from scratch. Avoid framework lock-in for core logic.
49. **Managed API vs self-host?** Default to API (speed, no ops); self-host for scale economics, data residency, or customization.
50. **Which model tier?** Start with the strongest to prove value, then route down to the cheapest that passes your evals.
51. **Bigger context vs RAG?** RAG for large/changing corpora and cost; long-context for a few documents that fit.
52. **Semantic vs keyword vs hybrid search?** Hybrid usually wins; keyword for exact terms/IDs, semantic for meaning.

---

## 5. System-Design Scenarios (The Mechanism)

Structure every design answer the same way:

```mermaid
graph LR
    R[1. Clarify requirements<br/>scale, latency, data, budget] --> A[2. High-level architecture]
    A --> C[3. Component choices<br/>+ justify each]
    C --> T[4. Trade-offs, failure modes,<br/>eval, cost, security]
```

> 📐 **Why this structure scores:** interviewers grade *process*, not a "correct" diagram. Clarifying requirements first shows seniority; justifying each component shows depth; discussing trade-offs/failure modes/eval/cost/security shows production maturity. Talk through all four phases out loud.

**Scenario A — "Design a chatbot over a company's documents."**
Requirements (how many docs? update frequency? latency? accuracy needs?) → RAG architecture (ingest→chunk→embed→vector DB→retrieve→rerank→generate→cite) → choices (chunk size, k, vector DB, model) → trade-offs (hallucination via grounding + "I don't know", eval with RAG triad, caching for cost, freshness via incremental indexing). → [Module 12.01](../12_Practical_Projects/01_Project_RAG_Chatbot.md).

**Scenario B — "Design a multi-tenant RAG SaaS for 10,000 companies."**
Add the isolation dimension: tenant_id from verified auth (not request), namespace-per-tenant isolation, tenant in cache keys, per-tenant rate limits/deletion, scaling. → [Module 12.05](../12_Practical_Projects/05_Project_Multi_Tenant_RAG.md).

**Scenario C — "Design a customer-support agent that can issue refunds."**
Agent loop + tools; classify safe vs sensitive tools; human approval for refunds; least privilege; step caps; observability; fallback to human. → [Module 12.02](../12_Practical_Projects/02_Project_AI_Agent.md) + [Agent Safety](../08_AI_Agents/06_Agent_Safety.md).

**Scenario D — "Our LLM feature is too slow/expensive. Fix it."**
Diagnose with tracing → apply: model routing/cascade, caching layers, prompt compression, output caps, batching, streaming for perceived latency. → [Module 11.04](../11_LLMOps_And_Production/04_Cost_Optimization.md).

---

## 6. Common Pitfalls

- ⚠️ **One-word answers to trade-off questions.** "Use RAG." Always explain *why* and *when not to*.
- ⚠️ **Jumping to a solution in design.** Clarify requirements first — it's the #1 thing interviewers look for.
- ⚠️ **Buzzword soup.** Saying "RAG, vector DB, embeddings" without explaining them reads as shallow. Show understanding.
- ⚠️ **Ignoring production concerns.** Forgetting eval, cost, security, and failure modes signals junior-level thinking.
- ⚠️ **Claiming you'd "train your own LLM."** Almost never the right answer; shows poor judgment. Prefer RAG/fine-tune/API.
- ⚠️ **Not admitting unknowns.** "I'm not sure, but I'd reason about it like this…" beats bluffing.

---

## 7. When to Use / How to Practice

| Practice mode | Use when… |
|---------------|-----------|
| Read Q&As aloud | reviewing breadth before an interview |
| Mock system design | the role is senior/design-heavy |
| Build a project | you need concrete examples to cite ([Module 12](../12_Practical_Projects/01_Project_RAG_Chatbot.md)) |
| Teach someone | final cementing — explaining reveals gaps |

> 🔑 **Interviews test judgment and communication, not memorized internals. Practice explaining trade-offs out loud, and have one real project you can talk about in depth.**

---

## 8. Exercises 🧪

1. **Out-loud drill.** Answer 10 conceptual questions from §3 aloud, without notes. Mark the ones you fumbled and revisit the module.
2. **Trade-off mastery.** For each question in §4, write a 3-sentence answer: trade-off → rule → recommendation.
3. **Mock design.** Spend 30 minutes whiteboarding Scenario B end to end, talking through all four phases.
4. **Debug scenario.** A RAG bot gives wrong answers — write your systematic diagnosis (retrieval first, then chunking, then prompt).
5. **Project story.** Write a 2-minute spoken summary of one [Module 12 project](../12_Practical_Projects/01_Project_RAG_Chatbot.md): problem, design, trade-offs, what you'd improve.
6. **Teach it.** Explain RAG vs fine-tuning to a non-technical friend in 60 seconds.

---

## 9. Resources 🔗

- 🔗 [Chip Huyen — "AI Engineering" book](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) (paid; samples free) — interview-grade depth on building LLM systems.
- 🔗 [LLM Interview Questions (community repos)](https://github.com/Devinterview-io/llms-interview-questions) (free) — large curated question banks.
- 🔗 [Eugene Yan — Applied LLM writeups](https://eugeneyan.com/writing/) (free) — production patterns interviewers love.
- 🔗 [System Design Primer](https://github.com/donnemartin/system-design-primer) (free) — general system-design foundations to build on.

---

➡️ **Next:** [05 · Tools & Playgrounds](05_Tools_And_Playgrounds.md) — the hands-on toolkit: local setup (Ollama), API playgrounds, and VS Code extensions to experiment fast.
