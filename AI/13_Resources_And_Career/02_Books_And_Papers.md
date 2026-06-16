# 02 · Books & Papers

> **Goal**: Give you a **curated reading list** — the foundational research papers that shaped modern GenAI (each explained in plain English so you know *why* it matters and what to take away) plus the few books actually worth your time. You'll learn how to read a paper without a PhD, and exactly which papers map to which module here.
> **Prerequisites**: None, but papers land better after the matching module. Use as a companion.
> **Time**: ~20 min to read; each paper 30 min–2 hr if you dive in.

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

You don't need to read research papers to *use* GenAI — but reading a handful of landmark ones turns you from someone who follows tutorials into someone who *understands why things work*. The catch: papers are written for other researchers, in dense notation, and most aren't worth your time. This note picks the ~10 papers that genuinely matter, tells you the one big idea in each, and shows you a technique for reading them without drowning.

> 🧒 **Everyday analogy — origin stories, not the whole comic universe.**
> You don't need to read every comic to understand a superhero — just the origin story. These papers are the origin stories of the techniques you use daily (attention, RAG, LoRA, chain-of-thought). Read the origin, skip the filler.

> 💡 **Punchline:** Read papers **top-down** (abstract → figures → conclusion → only then details), not line by line. Below is the canon — each with its "one big idea" — plus the handful of books worth buying.

---

## 1. Why This Matters

- 🧩 **Understand the *why*.** Papers explain the reasoning behind techniques, so you can adapt them instead of cargo-culting tutorials.
- 🗣️ **Credibility & interviews.** Referencing the right paper ("this is essentially the RAG paper's approach") signals real depth ([Interview Prep](04_Interview_Prep.md)).
- 🔮 **Read the future.** Today's papers are next year's products. Reading them early keeps you ahead.
- 🎓 **Primary sources don't age like blog posts.** The original paper is often clearer and more accurate than the 5th-hand summary.

> 🔑 **You don't need to read many papers — you need to read the *right* few, the *right* way.**

---

## 2. The Core Concept — How to Read a Paper (Without a PhD)

The **three-pass method** (Keshav): never read linearly.

```mermaid
graph TD
    P1["Pass 1 (~5 min):<br/>title, abstract, figures,<br/>conclusion - get the gist"] --> P2["Pass 2 (~30 min):<br/>read body, skip heavy math,<br/>understand the approach"]
    P2 --> P3["Pass 3 (optional):<br/>work through math/details<br/>only if you need to implement"]
```

> 💡 **Most value is in pass 1–2.** For 90% of papers, knowing the idea, the figures, and the result is enough. Only do pass 3 for papers you'll implement. Use an LLM to explain dense sections — paste a paragraph and ask "explain this simply."

---

## 3. The Canon — Papers That Matter (With the One Big Idea)

### 🏛️ Foundations
| Paper | Year | One big idea | Module |
|-------|------|--------------|--------|
| **Attention Is All You Need** | 2017 | the Transformer — attention replaces recurrence; the architecture behind every LLM | [02](../02_How_LLMs_Work/01_Transformer_Architecture.md) |
| **BERT** | 2018 | bidirectional pre-training + fine-tuning; the encoder era | [02](../02_How_LLMs_Work/04_Types_Of_Models.md) |
| **GPT-3 ("Language Models are Few-Shot Learners")** | 2020 | scale → emergent few-shot learning from prompts alone | [02](../02_How_LLMs_Work/05_Scaling_Laws.md) |
| **Scaling Laws (Kaplan; Chinchilla)** | 2020/22 | predictable loss vs compute/data; Chinchilla: train smaller-but-longer | [02](../02_How_LLMs_Work/05_Scaling_Laws.md) |

### ✍️ Prompting & Reasoning
| Paper | Year | One big idea | Module |
|-------|------|--------------|--------|
| **Chain-of-Thought Prompting** | 2022 | "let's think step by step" unlocks reasoning | [04](../04_Prompt_Engineering/02_Core_Techniques.md) |
| **ReAct** | 2022 | interleave reasoning + actions → tool-using agents | [08](../08_AI_Agents/01_Agent_Fundamentals.md) |
| **Self-Consistency** | 2022 | sample many reasoning paths, vote → big accuracy gains | [04](../04_Prompt_Engineering/02_Core_Techniques.md) |

### 📚 RAG & Fine-Tuning
| Paper | Year | One big idea | Module |
|-------|------|--------------|--------|
| **RAG ("Retrieval-Augmented Generation")** | 2020 | retrieve documents + generate → grounded, updatable knowledge | [07](../07_RAG/01_RAG_Architecture.md) |
| **LoRA** | 2021 | freeze the model, train tiny low-rank adapters → cheap fine-tuning | [10](../10_Fine_Tuning_Theory/02_Fine_Tuning_Methods.md) |
| **QLoRA** | 2023 | LoRA on a 4-bit quantized base → fine-tune on one GPU | [10](../10_Fine_Tuning_Theory/02_Fine_Tuning_Methods.md) |
| **InstructGPT / RLHF** | 2022 | align models to human preferences via RL → ChatGPT's recipe | [02](../02_How_LLMs_Work/03_Training_Process.md) |

### 🔬 Worth Knowing
- **Direct Preference Optimization (DPO)** (2023) — alignment without RL; simpler than RLHF. → [10](../10_Fine_Tuning_Theory/02_Fine_Tuning_Methods.md).
- **Mixtral / Mixture-of-Experts** (2023) — sparse experts → more capacity per compute. → [02](../02_How_LLMs_Work/04_Types_Of_Models.md).
- **Lost in the Middle** (2023) — models ignore info in the middle of long contexts → why retrieval/ordering matters. → [07](../07_RAG/04_Retrieval_And_Reranking.md).

> ⚠️ **Don't try to read all of these at once.** Read the paper *after* you've covered its module here — you'll understand it in one pass instead of five.

---

## 4. The Mechanism — Why Papers Beat Blog Posts (Sometimes)

> 📐 **Signal vs noise.** A landmark paper is the *primary source*: precise definitions, exact results, honest limitations. Blog summaries add accessibility but lose fidelity and often introduce errors through the game of telephone. The optimal strategy: **blog/video first for intuition, paper for the precise truth.** Use the three-pass method so the paper costs minutes, not hours — and lean on an LLM to decode notation. This gives you accessibility *and* accuracy.

---

## 5. Books Worth Your Time (Short List)

| Book | For | Note |
|------|-----|------|
| **"Hands-On Large Language Models"** (Alammar & Grootendorst, 2024) | practitioners | the best current practical LLM book; visual, code-first |
| **"Build a Large Language Model (From Scratch)"** (Raschka, 2024) | deep understanding | code an LLM end to end; pairs with Karpathy |
| **"AI Engineering"** (Chip Huyen, 2025) | production/LLMOps | building real applications & systems; great for [Module 11](../11_LLMOps_And_Production/01_LLM_Evaluation_Frameworks.md) |
| **"Designing Machine Learning Systems"** (Chip Huyen, 2022) | ML systems | not LLM-specific but the best ML-systems book |
| **"Speech and Language Processing"** (Jurafsky & Martin, free online) | NLP reference | the classic NLP textbook, updated, free |

> 💡 If you buy one book: **"Hands-On Large Language Models"** for building, or **"AI Engineering"** if your focus is production backends (likely yours).

---

## 6. Common Pitfalls

- ⚠️ **Reading linearly.** Drowning in section 3's math on the first pass. Use the three-pass method; skim first.
- ⚠️ **Reading too early.** A paper before its module is frustrating; after it, it's easy. Sequence them.
- ⚠️ **Math intimidation.** You can grasp 90% of a paper's value without following every equation. Get the idea first.
- ⚠️ **Chasing arXiv firehose.** Hundreds of papers daily — almost none matter to you. Stick to the canon + curated summaries ([Staying Current](06_Staying_Current.md)).
- ⚠️ **Trusting one summary.** Blog posts can be wrong. For anything you'll build on, confirm against the paper.
- ⚠️ **Buying every book.** Most overlap. One practical + one production book covers you.

---

## 7. When to Use / When NOT to Use Papers

| Read the paper when… | Skip to a summary/docs when… |
|----------------------|------------------------------|
| you'll *implement* the technique | you just need the gist → a good blog/video suffices |
| the topic is foundational (attention, RAG, LoRA) | it's a minor incremental result |
| an interview/role expects depth | you're mid-build and blocked → docs are faster |
| summaries conflict and you need ground truth | the technique is already abstracted in your framework |

> 🔑 **Papers are for depth and ground truth; summaries are for speed.** Match the tool to the need — and always read the canon at least once.

---

## 8. Exercises 🧪

1. **Three-pass a paper.** Apply the three-pass method to **Attention Is All You Need**. Write the one big idea in 2 sentences from pass 1 alone.
2. **LLM-assisted reading.** Paste the RAG paper's abstract into an LLM and ask for a plain-English explanation. Compare to your own understanding.
3. **Map to modules.** For three papers above, re-read the matching module here and note what the paper added.
4. **One book.** Start "Hands-On Large Language Models" or "AI Engineering"; read one chapter and apply something.
5. **Build from a paper.** Implement a tiny version of one technique (e.g., self-consistency: sample 5, majority-vote) from its paper.

---

## 9. Resources 🔗

- 🔗 [arXiv — cs.CL / cs.LG](https://arxiv.org/list/cs.CL/recent) (free) — primary source for all the papers above.
- 🔗 [Papers With Code](https://paperswithcode.com/) (free) — papers linked to implementations and benchmarks.
- 🔗 [Jay Alammar — "The Illustrated Transformer"](https://jalammar.github.io/illustrated-transformer/) (free) — the legendary visual explainer for the attention paper.
- 🔗 [Jurafsky & Martin — "Speech and Language Processing"](https://web.stanford.edu/~jurafsky/slp3/) (free) — the full NLP textbook online.

---

➡️ **Next:** [03 · YouTube & Podcasts](03_YouTube_And_Podcasts.md) — the best channels and shows for learning by watching/listening, with specific recommendations.
