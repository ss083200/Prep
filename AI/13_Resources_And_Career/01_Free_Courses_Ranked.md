# 01 · Free Courses (Ranked)

> **Goal**: Give you a **curated, ranked list of the best free courses** for GenAI/LLM engineering — each with a difficulty level, time estimate, and exactly *which module of this curriculum* it reinforces — so you never waste time wondering "what should I watch/take next?"
> **Prerequisites**: None. Use this alongside any module.
> **Time**: ~15 min to read; courses themselves range from 1 hour to several weeks.

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

There is an overwhelming amount of free AI learning material online — and most of it is either too shallow, too academic, or out of date within months. This note is a **filter**: a short, opinionated list of courses actually worth your time, ordered so you can follow a sensible path from "what is an LLM?" to "I can ship production GenAI." Each entry tells you how hard it is, how long it takes, and which part of your knowledge it strengthens.

> 🧒 **Everyday analogy — a trail map, not the whole forest.**
> The internet is a vast forest of tutorials. This is a marked trail map: a few well-trodden, scenic routes that get you to the summit without getting lost in dead ends. You don't need to walk every path — just the good ones, in order.

> 💡 **Punchline:** Follow the **Recommended Path** below in order; dip into the topic-specific courses when you want to go deeper on a particular module. Prefer *one course finished* over *ten started*.

---

## 1. Why This Matters

- 🎯 **Curation saves weeks.** The hardest part of self-teaching isn't learning — it's deciding *what* to learn. A ranked list removes that friction.
- 🆓 **Free can be excellent.** The best LLM courses (DeepLearning.AI, Hugging Face, Karpathy) are free and better than most paid ones.
- 🔄 **Reinforcement beats novelty.** Pairing a course with the matching module here cements concepts through repetition from a second angle.
- ⏱️ **Time-boxing.** Knowing a course is "2 hours" vs "6 weeks" lets you plan realistically.

> 🔑 **Depth comes from finishing and applying, not from collecting.** Pick a path and complete it.

---

## 2. The Recommended Path (Do These In Order)

| # | Course | Level | Time | Reinforces |
|---|--------|-------|------|-----------|
| 1 | **Andrej Karpathy — "Intro to LLMs" (1hr talk)** | 🌱 Beginner | 1 hr | [Module 01–02](../01_Foundations_And_Mindset/01_What_Is_GenAI.md) |
| 2 | **DeepLearning.AI — "ChatGPT Prompt Engineering for Developers"** | 🌱 Beginner | 2 hr | [Module 04](../04_Prompt_Engineering/01_Prompting_Fundamentals.md) |
| 3 | **Hugging Face — LLM Course (formerly NLP Course)** | 🌿 Intermediate | 15–20 hr | [Module 02–03](../02_How_LLMs_Work/01_Transformer_Architecture.md) |
| 4 | **DeepLearning.AI — "Building Systems with the ChatGPT API"** | 🌿 Intermediate | 2 hr | [Module 05](../05_LLM_APIs_And_Integration/01_OpenAI_API_Mastery.md) |
| 5 | **DeepLearning.AI — "LangChain for LLM App Development"** | 🌿 Intermediate | 2 hr | [Module 09](../09_Orchestration_And_Frameworks/01_LangChain.md) |
| 6 | **DeepLearning.AI — "Building & Evaluating Advanced RAG"** | 🌿 Intermediate | 1.5 hr | [Module 07](../07_RAG/01_RAG_Architecture.md) |
| 7 | **Karpathy — "Let's build GPT from scratch" (code-along)** | 🔥 Advanced | 4 hr | [Module 02](../02_How_LLMs_Work/01_Transformer_Architecture.md) |

> 💡 Steps 1–6 take you from zero to building real RAG/LLM apps. Step 7 is optional deep theory — do it when you're curious *how* the model works inside (not required to build apps).

---

## 3. Topic-Specific Deep Dives (Pick As Needed)

### 🧠 Foundations & How LLMs Work
- **Karpathy — "Neural Networks: Zero to Hero"** (🔥 advanced, ~25 hr) — builds neural nets → GPT from scratch in code. The best deep explanation that exists. → [Module 02](../02_How_LLMs_Work/01_Transformer_Architecture.md).
- **3Blue1Brown — "Neural Networks" series** (🌿, ~2 hr) — unmatched visual intuition for what's happening mathematically. → [Module 02](../02_How_LLMs_Work/02_Attention_Mechanism.md).

### ✍️ Prompting & APIs
- **DeepLearning.AI short courses** (🌱–🌿, ~2 hr each) — a whole library: function calling, structured outputs, multimodal, prompt caching. → [Modules 04–05](../04_Prompt_Engineering/01_Prompting_Fundamentals.md).
- **Anthropic — Prompt Engineering Interactive Tutorial** (🌿, ~3 hr) — hands-on, official, excellent. → [Module 04](../04_Prompt_Engineering/02_Core_Techniques.md).

### 📚 RAG & Vector Databases
- **DeepLearning.AI — "Vector Databases: from Embeddings to Applications"** (🌿, ~1.5 hr) → [Module 06](../06_Vector_Databases/01_Vector_DB_Fundamentals.md).
- **DeepLearning.AI — "Advanced Retrieval for AI with Chroma"** (🌿, ~1 hr) → [Module 07](../07_RAG/04_Retrieval_And_Reranking.md).

### 🤖 Agents
- **DeepLearning.AI — "Functions, Tools and Agents with LangChain"** (🌿, ~2 hr) → [Module 08](../08_AI_Agents/01_Agent_Fundamentals.md).
- **Hugging Face — Agents Course** (🌿, ~10 hr) — free, hands-on, certificate. → [Module 08](../08_AI_Agents/03_Agent_Architectures.md).

### 🛠️ Fine-Tuning
- **DeepLearning.AI — "Finetuning Large Language Models"** (🔥, ~1.5 hr) → [Module 10](../10_Fine_Tuning_Theory/01_When_To_Fine_Tune.md).

### 🚀 Production / LLMOps
- **"Full Stack LLM Bootcamp"** (free recordings, 🔥, ~8 hr) — building & deploying real LLM apps. → [Module 11](../11_LLMOps_And_Production/01_LLM_Evaluation_Frameworks.md).

> ⚠️ **Course content ages fast.** APIs and best practices change every few months — when a video conflicts with current docs, trust the docs ([Staying Current](06_Staying_Current.md)).

---

## 4. How to Get the Most From a Course (The Mechanism)

Passive watching ≈ forgetting. Active learning sticks:

```mermaid
graph LR
    W[Watch a section] --> D[Type the code yourself]
    D --> B[Break it on purpose]
    B --> A[Apply to YOUR project]
    A --> T[Teach/note it back]
```

> 📐 **Why this works (active recall + spaced repetition):** memory strengthens when you *retrieve* information, not when you re-read it. Typing code (not copy-pasting), deliberately breaking it to see errors, applying it to your own data, and writing a short note each force retrieval. One course consumed this way beats five watched passively.

---

## 5. A Concrete Study Plan (Example)

```
Week 1–2:  Karpathy "Intro to LLMs" + DLAI "Prompt Engineering"   → build a prompt-based tool
Week 3–4:  HF LLM Course (first half) + DLAI "Building Systems"     → build an API integration
Week 5–6:  DLAI "LangChain" + "Advanced RAG"                        → build the RAG Chatbot (Module 12)
Week 7–8:  HF Agents Course                                          → build the AI Agent (Module 12)
Week 9+:   Full Stack LLM Bootcamp                                   → deploy something real
```

> 💡 Adjust pace to your life (the curriculum targets 1–2 topics/week). The key is the **build-after-each-block** rhythm — finish a course chunk, then ship something tiny.

---

## 6. Common Pitfalls

- ⚠️ **Tutorial hell.** Endlessly watching without building. After every course section, write code and apply it to *your* project.
- ⚠️ **Chasing the newest course.** Fundamentals (attention, embeddings, RAG, agents) don't change; tooling does. Learn concepts deeply once.
- ⚠️ **Copy-pasting code.** Type it. The friction is where learning happens.
- ⚠️ **Skipping the boring middle.** The HF course's tokenization/architecture sections feel dry but unlock everything later.
- ⚠️ **Ignoring version drift.** A 2023 LangChain video may use a deprecated API. Cross-check with current docs.
- ⚠️ **Collecting, not finishing.** Ten half-watched courses teach less than one completed and applied.

---

## 7. When to Use / When NOT to Use a Course

| Take a course when… | Skip it / do something else when… |
|---------------------|-----------------------------------|
| you're new to a topic and need structure | you just need one specific API detail → read the docs |
| you want a guided, build-along path | you learn best by building → jump to a [Module 12 project](../12_Practical_Projects/01_Project_RAG_Chatbot.md) |
| you want theory depth (Karpathy/HF) | you need *current* best practice → docs/changelogs |
| you want a certificate (HF agents) | you're mid-project and blocked → search/ask, then continue |

> 🔑 **Courses give structure and depth; docs give currency; projects give skill.** Use all three, but let building be the center of gravity.

---

## 8. Exercises 🧪

1. **Commit to the path.** Schedule steps 1–6 of the Recommended Path on a calendar. Block the time.
2. **Build-after-each.** After each course in the path, build one tiny thing that uses what you learned. Keep them in a repo.
3. **Active recall.** For the next course you take, write a 5-bullet summary from memory after each section (no peeking).
4. **Cross-link.** As you finish a course, revisit the matching module here and note where they agreed/differed.
5. **Certificate.** Complete the [Hugging Face Agents Course](https://huggingface.co/learn/agents-course) and earn the certificate.

---

## 9. Resources 🔗

- 🔗 [DeepLearning.AI — Short Courses](https://www.deeplearning.ai/short-courses/) (free) — the single best library of focused LLM courses.
- 🔗 [Hugging Face — Learn](https://huggingface.co/learn) (free) — LLM Course, Agents Course, NLP Course, with certificates.
- 🔗 [Andrej Karpathy — YouTube](https://www.youtube.com/@AndrejKarpathy) (free) — "Intro to LLMs" + "Zero to Hero" — the best deep explanations anywhere.
- 🔗 [Anthropic — Prompt Engineering Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) (free) — hands-on official tutorial.

---

➡️ **Next:** [02 · Books & Papers](02_Books_And_Papers.md) — the foundational papers (simplified) and books worth reading when you want to go beyond courses.
