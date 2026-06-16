# 05 · Project: Multi-Tenant RAG SaaS

> **Goal**: Build the architecture for a **multi-tenant RAG SaaS** — a single RAG application serving many customers (tenants) where each tenant's documents and conversations are **strictly isolated** from everyone else's. You'll learn the isolation models, where to enforce them, and how to combine RAG, auth, and per-tenant operations into a production SaaS pattern. This is the capstone that ties the whole curriculum together.
> **Prerequisites**: [Project: RAG Chatbot](01_Project_RAG_Chatbot.md), [Project: AI Backend Service](04_Project_AI_Backend_Service.md), [Production RAG](../07_RAG/07_Production_RAG.md), [Security — OWASP LLM](../11_LLMOps_And_Production/05_Security_OWASP_LLM.md).
> **Time**: ~90 min (design + build-along)

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

A multi-tenant SaaS is one app used by many separate customers — like Slack, where thousands of companies use the same software but each company only ever sees its own messages. For a RAG SaaS ("chat with *your* documents", sold to many businesses), the entire product hinges on one rule: **Customer A must never, ever retrieve Customer B's documents.** Get that wrong and you have a catastrophic data breach. So the central challenge isn't the RAG — you already built that — it's **isolation**: making sure every search, every answer, every cache entry is scoped to exactly one tenant.

> 🧒 **Everyday analogy — an apartment building.**
> One building (your app), many tenants. Everyone shares the plumbing and elevators (the code, the model, the infra), but each apartment has its own locked door and its own key (tenant isolation). The building manager must guarantee your key *only* opens *your* door — never your neighbor's. A RAG SaaS is the same: shared system, individually locked data.

> 💡 **Punchline:** Multi-tenant RAG = your RAG chatbot + a **tenant_id stamped on everything** + **isolation enforced at the data layer (retrieval filter / separate namespace), never in the prompt**. We'll cover the three isolation models and where each enforcement point lives.

---

## 1. Why This Matters

- 🔐 **Isolation is the product.** For a B2B RAG SaaS, cross-tenant leakage is an existential, headline-making failure. This is the #1 thing to get right.
- 💼 **It's the dominant commercial pattern.** Most GenAI startups *are* multi-tenant RAG SaaS ("chat with your X"). This is the real-world shape of the job.
- 🧩 **It integrates the whole curriculum.** RAG, vector DBs, auth, rate limiting, security, and observability all converge here.
- ⚖️ **Compliance depends on it.** Data residency, deletion, and per-customer governance all require clean tenancy boundaries ([governance](../11_LLMOps_And_Production/05_Security_OWASP_LLM.md)).

> 🔑 **In multi-tenant RAG, security correctness beats every other concern.** A fast, cheap system that leaks data is worthless.

---

## 2. The Core Concept — Three Isolation Models

How you separate tenants' vectors:

| Model | How | Isolation | Cost/Scale | Best for |
|-------|-----|-----------|-----------|----------|
| **Shared collection + metadata filter** | one index, every record tagged `tenant_id`, filter at query | ⚠️ logical (code-enforced) | cheapest, scales to many tenants | many small tenants |
| **Namespace / partition per tenant** | one index, separate namespace per tenant | ✅ stronger (DB-enforced partition) | low overhead, good scale | the common sweet spot |
| **Separate index/DB per tenant** | physically separate store per tenant | ✅✅ strongest (physical) | highest overhead | few large/regulated tenants |

```mermaid
graph TD
    subgraph Shared["Shared + filter"]
        S[(One index)] --> SF[query WHERE tenant_id = X]
    end
    subgraph NS["Namespace per tenant"]
        N[(One index)] --> N1[ns: tenant_A]
        N --> N2[ns: tenant_B]
    end
    subgraph Sep["DB per tenant"]
        D1[(DB tenant_A)]
        D2[(DB tenant_B)]
    end
```

> 💡 **Namespace-per-tenant** is the usual default: strong isolation enforced by the vector DB, cheap enough to scale. Move regulated/large tenants to a dedicated DB; pack tiny tenants into a shared+filter index.

---

## 3. How It Works — Enforce Isolation at the Data Layer

The cardinal rule: **the tenant boundary is enforced where the data is fetched, not in the prompt.** Every operation derives `tenant_id` from the **authenticated session** (never from user input) and passes it to the vector DB query.

```mermaid
graph LR
    Req[Request + auth token] --> A[Resolve tenant_id<br/>from session - NOT from body]
    A --> R[Retrieve with tenant filter/namespace]
    R --> G[Generate answer]
    G --> Resp[Response - only tenant's data]
```

**Where isolation must be applied:**
1. **Ingestion** — stamp `tenant_id` (and namespace) on every chunk as it's stored.
2. **Retrieval** — *always* filter by `tenant_id` / target the tenant's namespace. This is the critical line.
3. **Caching** — cache keys must include `tenant_id`, or one tenant serves another's cached answer ([caching](../07_RAG/07_Production_RAG.md)).
4. **Conversation/memory storage** — scope chat history per tenant (and per user).
5. **Deletion/export** — per-tenant operations for GDPR/offboarding.

> ⚠️ **The #1 fatal bug:** filtering by tenant *in the prompt* ("only use docs for tenant X") instead of at the query. The retriever already fetched everyone's matches — the leak happened before the LLM ever saw the instruction. **Filter at retrieval.**

---

## 4. The Mechanism — Tenant Derived From Auth, Not Input

```
❌ WRONG: tenant_id = request.body["tenant_id"]      # attacker sets it to anyone
✅ RIGHT: tenant_id = verified_token.tenant_id        # from signed session/JWT
```

> 📐 **Why this is the whole ballgame:** if `tenant_id` comes from anything the caller controls, a malicious user just sends someone else's ID and reads their data — an **IDOR** (insecure direct object reference). It must be derived from a **server-verified credential** (a signed JWT claim, a session lookup). Then every data query is parameterized by that trusted ID. Defense in depth: also add a row-level check after retrieval that *every* returned chunk's `tenant_id` matches — a cheap assertion that catches bugs before they leak.

---

## 5. Code Example — Multi-Tenant RAG Service

**Ingestion — stamp tenant + namespace**
```python
import chromadb
from openai import OpenAI
oai = OpenAI()
client = chromadb.PersistentClient(path="./chroma_db")

def ingest_for_tenant(tenant_id: str, chunks: list[str], source: str):
    col = client.get_or_create_collection(f"tenant_{tenant_id}")   # namespace-per-tenant
    embs = [d.embedding for d in oai.embeddings.create(
        model="text-embedding-3-small", input=chunks).data]
    col.upsert(
        ids=[f"{source}-{i}" for i in range(len(chunks))],
        embeddings=embs, documents=chunks,
        metadatas=[{"tenant_id": tenant_id, "source": source}] * len(chunks))
```

**Retrieval — isolation enforced + verified**
```python
def retrieve(tenant_id: str, question: str, k=4):
    col = client.get_or_create_collection(f"tenant_{tenant_id}")   # physical partition
    q_emb = oai.embeddings.create(model="text-embedding-3-small",
                                  input=[question]).data[0].embedding
    res = col.query(query_embeddings=[q_emb], n_results=k,
                    where={"tenant_id": tenant_id})                # belt + suspenders filter
    docs, metas = res["documents"][0], res["metadatas"][0]
    assert all(m["tenant_id"] == tenant_id for m in metas), "ISOLATION VIOLATION"
    return list(zip(docs, metas))                                  # defense-in-depth assert
```

**Service layer — tenant from the verified token, not the request body**
```python
from fastapi import FastAPI, Depends, HTTPException, Header
app, oai = FastAPI(), OpenAI()

# In real life: decode & verify a signed JWT; here a lookup stands in.
TOKENS = {"tok_acme": "acme", "tok_globex": "globex"}
async def current_tenant(authorization: str = Header(...)):
    tenant = TOKENS.get(authorization.replace("Bearer ", ""))
    if not tenant:
        raise HTTPException(401, "Invalid token")
    return tenant                                                  # trusted tenant_id

_cache = {}
@app.post("/chat")
async def chat(q: str, tenant: str = Depends(current_tenant)):
    key = (tenant, q)                                              # tenant in cache key!
    if key in _cache:
        return {"answer": _cache[key], "cached": True}
    chunks = retrieve(tenant, q)                                   # scoped retrieval
    context = "\n".join(f"(src: {m['source']}) {d}" for d, m in chunks)
    ans = oai.chat.completions.create(model="gpt-4o-mini", messages=[
        {"role": "system", "content": "Answer ONLY from the context. Cite sources."},
        {"role": "user", "content": f"Context:\n{context}\n\nQ: {q}"},
    ]).choices[0].message.content
    _cache[key] = ans
    return {"answer": ans, "tenant": tenant}
```

> 💡 Every layer is tenant-scoped: ingestion stamps it, retrieval partitions + filters + asserts on it, the cache key includes it, and it comes from a **verified token** — never the request body. That's a correct multi-tenant RAG SaaS.

---

## 6. Common Pitfalls

- ⚠️ **Tenant ID from user input.** The classic catastrophic bug (IDOR). Always derive it from a server-verified credential.
- ⚠️ **Filtering in the prompt, not the query.** The retriever already pulled cross-tenant matches — the leak happened first. Filter at the data layer.
- ⚠️ **Cache keys without tenant.** One tenant gets another's cached answer. Always namespace caches (and rate limits) by tenant.
- ⚠️ **Shared conversation/memory store.** Chat history must be scoped per tenant *and* per user, or sessions bleed.
- ⚠️ **No per-tenant deletion/export.** GDPR and offboarding require it; design tenancy so a tenant's data can be fully removed.
- ⚠️ **One noisy tenant starves others.** Add per-tenant rate limits and budgets so a heavy user can't degrade everyone ([reliability](../11_LLMOps_And_Production/06_Scaling_And_Reliability.md)).
- ⚠️ **Skipping the verification assert.** A cheap post-retrieval `tenant_id` check catches isolation bugs before they leak. Keep it.
- ⚠️ **Logging across tenants.** Traces/metrics should be tenant-tagged but access-controlled ([Observability](../11_LLMOps_And_Production/02_Observability_And_Tracing.md)).

---

## 7. When to Use / When NOT to Use (Choosing an Isolation Model)

| Situation | Isolation model |
|-----------|-----------------|
| Many small tenants, cost-sensitive | shared collection + metadata filter (+ asserts) |
| General-purpose B2B SaaS (default) | **namespace / partition per tenant** |
| Large, regulated, or data-residency tenants | separate index/DB per tenant |
| Mixed | tiered: shared for small, dedicated for enterprise |

> 🔑 **Match isolation strength to data sensitivity and tenant size — but enforce the boundary at the data layer in every model.** Stronger physical isolation costs more; choose deliberately, and never rely on the prompt for separation.

---

## 8. Exercises 🧪

1. **Build it.** Ingest docs for two tenants, then query as each. Verify each only retrieves its own documents.
2. **Attack it.** Try to pass another tenant's ID in the request body. Confirm the verified-token design ignores it.
3. **Break the cache.** Remove `tenant` from the cache key and demonstrate the cross-tenant leak; then fix it.
4. **Add per-tenant rate limits.** Scope the limiter from [the backend project](04_Project_AI_Backend_Service.md) by tenant; verify one tenant can't exhaust others.
5. **Implement deletion.** Add a "delete all data for tenant X" endpoint (drop the namespace + caches + history). Confirm full removal.
6. **Choose a model.** For a hypothetical product (e.g., a legal-docs SaaS with 5 big firms), pick an isolation model and justify it.

---

## 9. Resources 🔗

- 🔗 [Pinecone — Multitenancy with namespaces](https://docs.pinecone.io/guides/index-data/implement-multitenancy) (free) — the namespace-per-tenant pattern in practice.
- 🔗 [OWASP — Insecure Direct Object Reference](https://owasp.org/www-community/attacks/Insecure_Direct_Object_Reference) (free) — the auth bug to design against.
- 🔗 [AWS — SaaS multi-tenancy models](https://docs.aws.amazon.com/whitepapers/latest/saas-architecture-fundamentals/tenant-isolation.html) (free) — isolation strategies in depth.
- 🔗 [Production RAG](../07_RAG/07_Production_RAG.md) (this curriculum) — incremental indexing, per-tenant caching, ACLs.

---

🎉 **You've finished Module 12 — and built real, end-to-end products!** You can now ship a [RAG chatbot](01_Project_RAG_Chatbot.md), a [tool-using agent](02_Project_AI_Agent.md), practical [automations](03_Project_Automation_Recipes.md), a production [AI backend service](04_Project_AI_Backend_Service.md), and a [multi-tenant RAG SaaS](05_Project_Multi_Tenant_RAG.md). These are the artifacts that turn knowledge into a portfolio and a career.

➡️ **Next module:** [01 · Free Courses (Ranked)](../13_Resources_And_Career/01_Free_Courses_Ranked.md) — where to keep learning and how to grow your GenAI career in a field that moves weekly.
