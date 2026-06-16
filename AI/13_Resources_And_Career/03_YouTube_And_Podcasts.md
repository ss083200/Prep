# 03 · YouTube & Podcasts

> **Goal**: Give you a **curated list of the best YouTube channels and podcasts** for learning GenAI by watching and listening — with specific channel/episode recommendations, what each is good for, and how to turn passive viewing into real learning.
> **Prerequisites**: None. Use anytime, alongside any module.
> **Time**: ~12 min to read; content ranges from 10-min explainers to 3-hr deep dives.

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

Some concepts click far faster when someone *shows* you — animated attention weights, a live-coded GPT, a relaxed conversation that explains *why* a technique exists. YouTube and podcasts fill the gaps that text and courses leave: intuition, current events, and the "feel" of the field. This note points you to the few channels worth subscribing to (the rest is noise) and the shows that keep you current on your commute.

> 🧒 **Everyday analogy — a great teacher vs a textbook.**
> A textbook is thorough but flat. A great teacher gestures at the whiteboard, tells a story, and suddenly the hard idea makes sense. These channels are the great teachers; podcasts are the hallway conversations where you overhear where the field is going.

> 💡 **Punchline:** Use **YouTube for visual intuition and code-alongs**, **podcasts for staying current and hearing how practitioners think**. Watch actively (pause, type, summarize) — passive watching teaches almost nothing.

---

## 1. Why This Matters

- 👁️ **Visual intuition.** Attention, embeddings, and backprop are far clearer animated than described. Some channels are unmatched here.
- 🗞️ **Currency.** The field moves weekly; good channels/podcasts explain new releases within days ([Staying Current](06_Staying_Current.md)).
- 🧠 **Mental models from practitioners.** Hearing experts reason aloud teaches judgment you can't get from docs.
- 🎧 **Low-friction learning.** Podcasts turn commutes and chores into learning time.

> 🔑 **Video/audio are for intuition and currency — not reference.** Pair them with docs and projects for actual skill.

---

## 2. The Core Concept — Channels by Job

```mermaid
graph TD
    A[Want visual intuition?] --> B[3Blue1Brown, StatQuest]
    C[Want to build from scratch?] --> D[Karpathy, Umar Jamil]
    E[Want practical app-building?] --> F[Tech-tutorial channels]
    G[Want to stay current?] --> H[News channels + podcasts]
```

> 💡 Match the channel to your goal: *understanding internals*, *building from scratch*, *building apps*, or *keeping up*. Subscribing to one of each covers you.

---

## 3. YouTube — The Channels Worth Subscribing To

### 🎨 Visual Intuition (best for understanding *how it works*)
- **3Blue1Brown** (🌿) — the "Neural Networks" + "But what is a Transformer?" series. The gold standard for mathematical intuition. → [Module 02](../02_How_LLMs_Work/01_Transformer_Architecture.md).
- **StatQuest with Josh Starmer** (🌱) — gentle, clear ML/stats fundamentals. Great if the math feels shaky. → [Module 01](../01b_Math_Foundations/01_Linear_Algebra_Essentials.md).

### 🛠️ Build From Scratch (best for *deep* understanding)
- **Andrej Karpathy** (🔥) — "Let's build GPT," "Zero to Hero," "Let's build the GPT Tokenizer." Code an LLM line by line. Non-negotiable if you want depth. → [Module 02](../02_How_LLMs_Work/03_Training_Process.md).
- **Umar Jamil** (🔥) — meticulous paper walkthroughs *with* code (Transformer, LLaMA, LoRA, RLHF). → [Modules 02, 10](../10_Fine_Tuning_Theory/02_Fine_Tuning_Methods.md).

### 💻 Practical App-Building (best for *shipping*)
- **Practical channels** (🌿) — search for current LangChain/LlamaIndex/RAG build-alongs (these date fast; prefer videos < 6 months old). → [Modules 07, 09, 12](../12_Practical_Projects/01_Project_RAG_Chatbot.md).

### 🗞️ News & Analysis (best for *staying current*)
- **AI Explained** (🌿) — measured, hype-free breakdowns of new models/papers. → [Staying Current](06_Staying_Current.md).
- **Yannic Kilcher** (🔥) — deep, opinionated paper reviews. Great once you can follow papers. → [Module 13.02](02_Books_And_Papers.md).
- **Two Minute Papers** (🌱) — short, enthusiastic research highlights.

> ⚠️ **App-building videos age fastest.** A LangChain tutorial from 18 months ago likely uses deprecated APIs. Check the upload date and cross-check with current docs.

---

## 4. The Mechanism — Active Watching (Or You'll Forget It All)

```mermaid
graph LR
    W[Watch a chunk] --> P[Pause before they reveal] 
    P --> G[Guess / predict]
    G --> T[Type the code yourself]
    T --> S[Summarize in one line]
```

> 📐 **Why pausing-to-predict works:** retrieval practice. When you pause before the explainer reveals the answer and *try to predict it*, you force your brain to retrieve and reason — which encodes memory far better than passively absorbing. Code-along channels especially: type every line yourself, don't watch hands move. A 1-hour video watched actively beats 5 watched on 2× in the background.

---

## 5. Podcasts — For Staying Current & Hearing How Experts Think

| Podcast | Good for | Vibe |
|---------|----------|------|
| **Latent Space** | LLM engineering, practitioners, tooling | the engineer's AI podcast — most relevant to you |
| **The Cognitive Revolution** | applied AI, founders, builders | product/builder focus |
| **Dwarkesh Podcast** | deep long-form with researchers | big-picture, frontier thinking |
| **No Priors / Lenny's (AI eps)** | industry, strategy, trends | business & ecosystem |
| **Practical AI** | applied ML/AI, approachable | broad, beginner-friendly |

> 💡 For a backend engineer building GenAI apps, **Latent Space** is the highest-signal subscription — it's explicitly about LLM *engineering*.

---

## 6. Common Pitfalls

- ⚠️ **Passive watching.** Background-playing videos at 2× teaches almost nothing. Pause, predict, type, summarize.
- ⚠️ **Stale tutorials.** App-building videos rot fast. Prefer recent uploads; verify against docs.
- ⚠️ **Hype channels.** Some channels chase clicks over substance. Favor measured voices (AI Explained, Karpathy).
- ⚠️ **Watching instead of building.** Video feels productive but isn't skill. Cap watch time; spend more time building.
- ⚠️ **Podcast firehose.** You can't listen to everything. Pick 1–2 shows and actually keep up.
- ⚠️ **Skipping the math channels.** 3Blue1Brown/StatQuest feel optional but pay off across every module.

---

## 7. When to Use / When NOT to Use Video/Audio

| Use video/podcast when… | Use something else when… |
|-------------------------|--------------------------|
| you need visual/intuitive understanding | you need exact API details → docs |
| you want a code-along to build depth | you're blocked mid-project → search/docs |
| you want to stay current passively | you need rigor/ground truth → [papers](02_Books_And_Papers.md) |
| commuting / hands busy → podcast | you should be building → a [project](../12_Practical_Projects/01_Project_RAG_Chatbot.md) |

> 🔑 **Video for intuition, podcasts for currency, docs for precision, projects for skill.** Don't let watching crowd out building.

---

## 8. Exercises 🧪

1. **Subscribe deliberately.** Pick one channel from each category in §3 and one podcast from §5. Subscribe; unsubscribe from noise.
2. **Active watch.** Watch 3Blue1Brown's "But what is a Transformer?" using pause-and-predict. Write 5 bullets from memory after.
3. **Code-along.** Do 30 minutes of Karpathy's "Let's build GPT," typing every line. Get it running.
4. **Podcast habit.** Listen to one Latent Space episode this week; note one idea you can apply.
5. **Currency check.** Find a tutorial older than a year that uses a deprecated API; identify what changed via current docs.

---

## 9. Resources 🔗

- 🔗 [3Blue1Brown — Neural Networks](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) (free) — the visual intuition series.
- 🔗 [Andrej Karpathy — YouTube](https://www.youtube.com/@AndrejKarpathy) (free) — build-from-scratch deep dives.
- 🔗 [Latent Space podcast](https://www.latent.space/podcast) (free) — the LLM-engineering podcast most relevant to backend builders.
- 🔗 [AI Explained — YouTube](https://www.youtube.com/@aiexplained-official) (free) — hype-free analysis of new releases.

---

➡️ **Next:** [04 · Interview Prep](04_Interview_Prep.md) — 60+ GenAI interview questions with answers and system-design scenarios to land the role.
