# 05 · Tools & Playgrounds

> **Goal**: Equip you with the **hands-on toolkit** for GenAI development — run models locally (Ollama, LM Studio), experiment in API playgrounds, count tokens, inspect embeddings, and set up VS Code so you can build and test fast. This is the "set up your workshop" note.
> **Prerequisites**: [Open Source & Local Models](../05_LLM_APIs_And_Integration/03_Open_Source_And_Local_Models.md) helps for the local section. Otherwise none.
> **Time**: ~20 min to read; ~1 hr to set everything up.

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

You learn GenAI fastest by *poking at it* — tweaking a prompt and watching the output change, running a model on your own laptop, seeing how text becomes tokens. This note sets up your workshop: free tools to run models locally (no API bill), playgrounds to experiment in the browser, and editor extensions so building feels smooth. A good toolkit removes friction, and less friction means more experiments, which means faster learning.

> 🧒 **Everyday analogy — a well-organized workbench.**
> A carpenter with tools scattered on the floor works slowly and gives up on small jobs. One with a tidy pegboard reaches for the right tool instantly and tries more things. Your dev environment is that pegboard: set it up once, build effortlessly forever.

> 💡 **Punchline:** Install **Ollama** to run models free locally, bookmark the **provider playgrounds** for quick experiments, keep a **tokenizer** handy to understand cost, and configure **VS Code** with the right extensions. Then experiment constantly.

---

## 1. Why This Matters

- 🔬 **Experimentation = learning speed.** The faster you can try a prompt/model, the faster concepts click.
- 🆓 **Local models = free, private, unlimited.** Develop and learn without burning API credits or sending data out ([local models](../05_LLM_APIs_And_Integration/03_Open_Source_And_Local_Models.md)).
- 🧮 **Tokenizers demystify cost & limits.** Seeing text → tokens makes pricing and context windows concrete.
- ⚙️ **A smooth setup compounds.** Friction removed once pays off on every project after.

> 🔑 **The best learners experiment constantly. Tools that lower friction directly raise how much you build.**

---

## 2. The Core Concept — Your Toolkit by Job

```mermaid
graph TD
    A[Run models locally] --> A1[Ollama, LM Studio, llama.cpp]
    B[Experiment quickly] --> B1[Provider playgrounds, Hugging Face Spaces]
    C[Understand tokens/cost] --> C1[Tiktokenizer, provider tokenizers]
    D[Build & test] --> D1[VS Code + extensions, Jupyter]
    E[Inspect embeddings/data] --> E1[Nomic Atlas, Chroma viewer]
```

> 💡 Four jobs: **run locally**, **experiment**, **measure tokens**, **build**. Pick one tool per job and you're equipped.

---

## 3. The Tools — Set Up Your Workshop

### 🖥️ Run Models Locally (free, private)
- **Ollama** (🌱) — the easiest. `ollama run llama3.2` and you're chatting with a local model. Exposes an **OpenAI-compatible API** on `localhost:11434`, so your app code works unchanged. → [Module 05.03](../05_LLM_APIs_And_Integration/03_Open_Source_And_Local_Models.md).
- **LM Studio** (🌱) — a GUI for discovering, downloading, and chatting with local models; also serves an API. Great if you prefer clicking to CLI.
- **llama.cpp** (🔥) — the low-level engine powering much of the above; for max control/quantization tuning.
- **vLLM** (🔥) — for *serving* models at scale, not local tinkering. → [Module 11.03](../11_LLMOps_And_Production/03_Deployment_Patterns.md).

### 🎮 Playgrounds (experiment in the browser)
- **OpenAI Playground**, **Anthropic Console**, **Google AI Studio** — tune prompts, temperature, system messages; see token counts; export code. The fastest way to iterate on a prompt.
- **Hugging Face Spaces** — try thousands of community demos/models without installing anything.
- **Groq / Together playgrounds** — experience very fast open-model inference.

### 🧮 Token & Cost Tools
- **Tiktokenizer** (web) — paste text, watch it split into tokens for different models. Makes [token economics](../05_LLM_APIs_And_Integration/06_Cost_Rate_Limits_Caching.md) tangible.
- **Provider tokenizers** (`tiktoken` for OpenAI) — count tokens in code before sending.

### ⚙️ Build & Test (VS Code)
- **Python + Jupyter** extensions — notebooks for quick LLM experiments.
- **GitHub Copilot / Copilot Chat** — AI pair-programming inside the editor.
- **REST Client / Thunder Client** — hit LLM APIs without leaving VS Code.
- **`.env` + python-dotenv** — keep API keys out of code ([security](../11_LLMOps_And_Production/05_Security_OWASP_LLM.md)).

### 🔍 Data & Embedding Inspection
- **Nomic Atlas** — visualize embeddings as an interactive map; *see* semantic clusters. → [Module 03](../03_NLP_And_Embeddings/03_Embeddings_Deep_Dive.md).
- **Chroma / vector DB viewers** — inspect what's actually stored in your RAG index ([debug retrieval](../07_RAG/01_RAG_Architecture.md)).

> ⚠️ **Match local model size to your hardware.** A 7B model needs ~8GB RAM/VRAM (quantized); trying to run a 70B model on a laptop will crawl or crash. Start small ([VRAM math](../05_LLM_APIs_And_Integration/03_Open_Source_And_Local_Models.md)).

---

## 4. The Mechanism — Why Local + OpenAI-Compatible APIs Are a Superpower

```python
from openai import OpenAI

# Cloud:
client = OpenAI()                                    # api.openai.com

# Local via Ollama — SAME code, just swap base_url:
client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")
resp = client.chat.completions.create(
    model="llama3.2", messages=[{"role": "user", "content": "Hi!"}])
```

> 📐 **Why this matters:** because Ollama/LM Studio/vLLM expose an **OpenAI-compatible** endpoint, you develop against a free local model and ship against a cloud model **without changing your code** — only `base_url` and `model`. This makes local tools a zero-cost development sandbox and a fallback option, and it's the same swap you'd use to move between providers ([deployment](../11_LLMOps_And_Production/03_Deployment_Patterns.md)).

---

## 5. Recommended Minimal Setup (Do This Once)

```bash
# 1. Local models
brew install ollama          # (or download from ollama.com)
ollama run llama3.2          # downloads + chats with a small local model

# 2. Python project
python -m venv .venv && source .venv/bin/activate
pip install openai anthropic chromadb python-dotenv tiktoken jupyter

# 3. Keys (never commit this file)
echo "OPENAI_API_KEY=sk-..." > .env
echo ".env" >> .gitignore

# 4. VS Code: install Python, Jupyter, and (optionally) REST Client extensions
```

> 💡 With this you can: run a free local LLM, call cloud APIs, build a RAG index, count tokens, and experiment in notebooks — everything the [Module 12 projects](../12_Practical_Projects/01_Project_RAG_Chatbot.md) need.

---

## 6. Common Pitfalls

- ⚠️ **Committing API keys.** Never hardcode/commit keys. Use `.env` + `.gitignore` + a secret manager in prod.
- ⚠️ **Running too-big local models.** Mismatched to your RAM/VRAM → crawling or crashing. Start with 7–8B quantized.
- ⚠️ **Playground-only habits.** Prompts that work in a playground still need code, error handling, and eval to be real. Move to code early.
- ⚠️ **Ignoring tokenizers.** Not understanding tokens leads to surprise bills and context-overflow errors. Measure.
- ⚠️ **Tool sprawl.** Installing twenty tools you never use. One per job is plenty.
- ⚠️ **Forgetting local ≠ identical to cloud.** A 7B local model is weaker than GPT-4o; validate behavior on the target model before shipping.

---

## 7. When to Use / When NOT to Use Each

| Tool | Use when… | Skip when… |
|------|-----------|------------|
| Ollama/local | learning, privacy, offline, zero-cost dev | you need top-tier quality → cloud API |
| Playground | rapid prompt iteration | you need repeatable, tested behavior → code |
| Tokenizer | estimating cost / debugging context limits | trivial short prompts |
| Notebooks | exploration, experiments | production code → proper modules/service |
| Embedding viewer | debugging retrieval/clusters | the index already works well |

> 🔑 **Use local + playgrounds to experiment cheaply and fast; move to code, real models, and eval before anything ships.**

---

## 8. Exercises 🧪

1. **Go local.** Install Ollama, run `llama3.2`, and chat with it. Then call it from Python via the `base_url` swap above.
2. **Same code, two backends.** Point the identical script at a local model and a cloud model by changing only `base_url`/`model`.
3. **Tokenize.** Paste a paragraph into Tiktokenizer; count tokens; estimate the cost at a given price ([token economics](../05_LLM_APIs_And_Integration/06_Cost_Rate_Limits_Caching.md)).
4. **Visualize embeddings.** Embed 50 sentences and explore them in Nomic Atlas (or plot with t-SNE). Find the clusters.
5. **Secure your keys.** Set up `.env` + `.gitignore` and load keys with python-dotenv. Confirm no key is in your git history.
6. **Playground → code.** Tune a prompt in a provider playground, export the code, and run it locally.

---

## 9. Resources 🔗

- 🔗 [Ollama](https://ollama.com/) (free) — run open models locally with an OpenAI-compatible API.
- 🔗 [LM Studio](https://lmstudio.ai/) (free) — GUI for local models.
- 🔗 [Tiktokenizer](https://tiktokenizer.vercel.app/) (free) — see how text becomes tokens across models.
- 🔗 [Nomic Atlas](https://atlas.nomic.ai/) (free tier) — visualize and explore embeddings.

---

➡️ **Next:** [06 · Staying Current](06_Staying_Current.md) — the final note: how to keep up in a field that changes weekly, without drowning in noise.
