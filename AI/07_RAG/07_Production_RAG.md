# 07 · Production RAG

> **Goal**: Take RAG from a notebook demo to a reliable, scalable production system. You'll learn incremental indexing, document versioning & deletion, multi-tenant isolation, caching layers, security (access control + prompt injection), observability, and the full production architecture.
> **Prerequisites**: All prior Module 07 notes. Helpful: [Cost, Rate Limits & Caching](../05_LLM_APIs_And_Integration/06_Cost_Rate_Limits_Caching.md), [Prompt Security](../04_Prompt_Engineering/05_Prompt_Security.md).
> **Time**: ~50 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

A RAG that works in a notebook with 10 documents is *not* a production system. In the real world, documents change daily, multiple customers share the same app (and must never see each other's data), thousands of queries hit per minute, costs add up, and someone *will* try to trick your bot. Production RAG is everything you add to make the demo survive contact with reality.

> 🧒 **Everyday analogy — a home kitchen vs a restaurant kitchen.**
> Cooking dinner for yourself (the demo) is easy. Running a **restaurant** (production) means: fresh ingredients restocked daily (incremental indexing), strict separation so one table's order never lands on another's (multi-tenancy), serving hundreds fast (caching, scaling), watching the budget (cost control), hygiene and safety rules (security), and cameras to catch problems (observability). Same cooking — vastly more system around it.

> 💡 **Punchline:** Production RAG = the basic pipeline + keeping the index fresh, isolating tenants, caching for speed/cost, securing access, and observing everything. This is where backend engineering skills shine.

---

## 1. Why This Matters

- 🔄 **Data changes constantly.** You can't re-index everything nightly forever — you need *incremental* updates, deletes, and versioning.
- 🏢 **Multi-tenancy is the norm.** SaaS RAG serves many customers from one system; a leak across tenants is a serious breach.
- ⚡ **Latency & cost at scale.** Thousands of queries × (embedding + retrieval + LLM) adds up fast. Caching and routing are essential.
- 🔒 **Security is non-negotiable.** Access control, [prompt injection](../04_Prompt_Engineering/05_Prompt_Security.md) defense, PII handling — RAG retrieves *real* data, so the stakes are real.
- 🔭 **You must see inside.** Without tracing/metrics you can't debug "why was this answer wrong?" across a 6-stage pipeline.

> 🔑 **The demo is 20% of the work. Freshness, isolation, caching, security, and observability are the other 80% — and they're where backend engineers add the most value.**

---

## 2. The Core Concept — The Production Architecture

```mermaid
graph TD
    subgraph Ingest[Ingestion service - async]
        SRC[Sources] --> ETL[Load/parse/chunk/embed]
        ETL --> UP[Upsert with version + tenant + acl metadata]
    end
    UP --> VDB[(Vector DB - per-tenant namespaces)]

    subgraph Serve[Query service]
        U[User + auth] --> AC[AuthZ: resolve tenant + permissions]
        AC --> QC{Cache hit?}
        QC -->|yes| RESP[Cached answer]
        QC -->|no| RET[Retrieve - filtered by tenant + acl]
        VDB --> RET
        RET --> RR[Rerank]
        RR --> GEN[LLM generate + grounding]
        GEN --> GUARD[Output check / PII / injection]
        GUARD --> RESP
    end
    RESP --> OBS[Observability: trace, metrics, eval, feedback]
```

Production RAG splits into an **asynchronous ingestion service** (keeps the index fresh) and a **query service** (auth → cache → retrieve → rerank → generate → guard), wrapped in **observability**. Each concern is independently scalable and testable.

---

## 3. How It Works — The Production Concerns

### 3.1 Incremental Indexing & Versioning
Don't rebuild the whole index on every change. Track each document so you can update just what changed:
- **Content hashing** — store a hash per document; on re-ingest, skip unchanged docs, re-embed only changed ones.
- **Upsert by stable id** — `doc_id#chunk_idx` ids let you overwrite a document's chunks in place.
- **Deletion / GDPR** — deleting a source must delete *all* its chunks (and honor "right to be forgotten"). Keep a `doc_id → chunk_ids` map.
- **Versioning** — tag chunks with a `version`/`updated_at` so you can roll back or prefer fresh content.

> ⚠️ **The #1 production data bug: stale/orphan chunks.** A document is edited or deleted but its old chunks linger and get retrieved → confidently wrong, outdated answers. Make delete/update a first-class, tested operation.

### 3.2 Multi-Tenancy & Access Control
- **Isolation** — partition by tenant using [namespaces/collections](../06_Vector_Databases/02_Pinecone.md) or a mandatory `tenant_id` metadata filter on *every* query.
- **Document-level permissions** — store an `acl`/`allowed_roles` field per chunk; filter retrieval by the user's permissions so RAG never surfaces docs they can't see.

> ⚠️ **Never rely on the LLM to "not mention" forbidden data — never retrieve it in the first place.** Enforce tenancy and ACLs at the *retrieval filter*, not in the prompt. This is the cardinal multi-tenant rule.

### 3.3 Caching (speed + cost)
Layered, exactly as in [Cost & Caching](../05_LLM_APIs_And_Integration/06_Cost_Rate_Limits_Caching.md):
- **Embedding cache** — same text → reuse its embedding (queries repeat).
- **Retrieval cache** — same (query, tenant, filter) → reuse retrieved chunk ids.
- **Answer cache (exact + semantic)** — identical/very-similar questions → reuse the final answer. ⚠️ Scope caches **per tenant** to avoid cross-tenant leaks, and invalidate when underlying docs change.

### 3.4 Security
- **Prompt injection** — retrieved/ingested content can contain malicious instructions ("ignore previous instructions…"). Treat retrieved text as **data, not commands**; sandbox tools; see [Prompt Security](../04_Prompt_Engineering/05_Prompt_Security.md).
- **PII** — detect/redact sensitive data at ingestion and/or output; log carefully.

### 3.5 Observability
- **Tracing** — record each stage (query, transformed query, retrieved chunk ids+scores, rerank order, prompt, answer, latency, cost) per request.
- **Online metrics + feedback** — thumbs up/down, "I don't know" rate, latency/cost dashboards; feed failures back into the [eval set](06_RAG_Evaluation.md).

---

## 4. The Mechanism — Incremental Upsert by Content Hash

The core freshness algorithm: only re-embed what changed, and clean up what's gone.

```text
For each source document d:
    h = hash(d.content)
    if store.get_hash(d.id) == h:        # unchanged → skip (saves embedding cost)
        continue
    delete_chunks(where doc_id == d.id)  # remove ALL old chunks (no orphans)
    chunks = chunk(d)
    upsert(embed(chunks), ids=[f"{d.id}#{i}" ...],
           metadata={doc_id, version, tenant_id, acl, updated_at})
    store.set_hash(d.id, h)

For each id in store_ids - current_source_ids:   # source deleted
    delete_chunks(where doc_id == id)            # propagate deletion
```

Two invariants make this reliable: **(1)** stable, deterministic chunk ids (`doc_id#idx`) so re-ingest overwrites cleanly, and **(2)** delete-before-insert so an edited doc never leaves stale chunks behind.

> 🔑 **"Delete all old chunks, then insert new ones, keyed by a stable doc id"** is the heart of correct incremental indexing. Hashing makes it cheap by skipping unchanged docs.

---

## 5. Code Example — Tenant-Isolated, Incremental RAG Store

A production-shaped wrapper (vector-DB-agnostic via the [`VectorStore` interface](../06_Vector_Databases/06_Choosing_A_Vector_DB.md)).

```python
import hashlib, time

def _hash(text): return hashlib.sha256(text.encode()).hexdigest()

class ProductionRAGStore:
    def __init__(self, vector_store, embed, chunk):
        self.vs, self.embed, self.chunk = vector_store, embed, chunk
        self.doc_hashes = {}                      # doc_id -> content hash (persist in a DB)

    def upsert_document(self, doc_id, content, tenant_id, acl):
        h = _hash(content)
        if self.doc_hashes.get(doc_id) == h:
            return "unchanged"                    # skip → save embedding cost
        self.vs.delete(filter={"doc_id": doc_id}) # remove old chunks → no orphans
        pieces = self.chunk(content)
        self.vs.add(
            ids=[f"{doc_id}#{i}" for i in range(len(pieces))],
            vectors=self.embed(pieces),
            metadata=[{"doc_id": doc_id, "tenant_id": tenant_id, "acl": acl,
                       "text": p, "updated_at": time.time()} for p in pieces],
        )
        self.doc_hashes[doc_id] = h
        return "updated"

    def delete_document(self, doc_id):
        self.vs.delete(filter={"doc_id": doc_id}) # GDPR / right-to-be-forgotten
        self.doc_hashes.pop(doc_id, None)

    def retrieve(self, query, tenant_id, user_roles, k=5):
        # SECURITY: tenant + ACL enforced at the retrieval filter, NOT the prompt
        return self.vs.search(
            self.embed([query])[0], k=k,
            filter={"tenant_id": tenant_id, "acl": {"$in": user_roles}},
        )
```

> 💡 The non-negotiables shown here: **stable chunk ids**, **delete-before-upsert**, **hash-skip for cost**, and a **mandatory tenant+ACL filter on every retrieval**. Frameworks ([Module 09](../09_Orchestration_And_Frameworks/01_Framework_Landscape.md)) and managed platforms provide much of this — but you must know the invariants to verify them.

---

## 6. Common Pitfalls

- ⚠️ **Orphan/stale chunks.** Edits/deletes that don't propagate → outdated answers. Delete-before-upsert; test deletion.
- ⚠️ **Tenant leakage.** A missing `tenant_id` filter on one code path leaks data across customers. Enforce it centrally; test it adversarially.
- ⚠️ **ACL only in the prompt.** Asking the LLM to "not reveal" restricted docs is not security. Filter at retrieval.
- ⚠️ **Cross-tenant cache bleed.** A global answer cache can serve one tenant's answer to another. Scope caches by tenant.
- ⚠️ **Full re-index on every change.** Slow and expensive at scale. Use hashing + incremental upsert.
- ⚠️ **No observability.** Without per-stage traces you can't tell *which* stage caused a bad answer. Trace everything.
- ⚠️ **Ignoring injection from documents.** Ingested content can carry malicious instructions. Treat retrieved text as untrusted data.
- ⚠️ **No feedback loop.** Production failures that never re-enter your eval set will recur. Close the loop.

---

## 7. When to Use / When NOT to Use

**Apply full production hardening when:** ✅ real users / multiple tenants; ✅ data changes regularly; ✅ scale (high QPS) or cost matters; ✅ sensitive data / compliance (GDPR, access control).

**Don't over-build when:**
- ❌ **Internal prototype / single user / static data** → skip multi-tenancy and heavy caching; a simple pipeline is fine.
- ❌ **Tiny, fixed corpus** → nightly full re-index may be simpler than incremental machinery.
- ❌ You **haven't validated** the core RAG quality yet → get [evaluation](06_RAG_Evaluation.md) green before scaling the infrastructure.

> 💡 **Add production concerns when they're actually needed** — but design the data model (stable ids, `tenant_id`, `acl`, `version` metadata) early, because retrofitting those into an existing index is painful.

---

## 8. Exercises 🧪

1. **Incremental update.** Implement §5. Upsert a doc, edit it, re-upsert, and prove no stale chunks remain (query for old content → gone).
2. **Deletion test.** Delete a document and confirm none of its chunks are ever retrieved again (GDPR check).
3. **Tenant isolation.** Index docs for two tenants. Attempt a query as tenant A and prove tenant B's data is never returned — even with a query crafted to match it.
4. **Hash-skip savings.** Re-ingest an unchanged corpus and count how many embedding calls you avoided via hashing.
5. **Trace a request.** Log query, retrieved chunk ids+scores, rerank order, final prompt, answer, latency, and cost for one request. Use it to explain one wrong answer end-to-end.

---

## 9. Resources 🔗

- 🔗 [Anthropic — Building Effective RAG / Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval) (free) — production-quality retrieval.
- 🔗 [LangSmith](https://docs.smith.langchain.com/) (free tier) — tracing, monitoring, and evaluation for RAG pipelines.
- 🔗 [Pinecone — Multitenancy with namespaces](https://docs.pinecone.io/guides/index-data/implement-multitenancy) (free) — tenant isolation patterns.
- 🔗 [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) (free) — RAG-relevant security risks (injection, data leakage).

---

🎉 **You've finished Module 07 · RAG!** You can now build a complete, evaluated, production-grade Retrieval-Augmented Generation system: ingest → chunk → embed → store → retrieve → rerank → generate, with advanced patterns, real evaluation, and production hardening (freshness, multi-tenancy, caching, security, observability). This is *the* core GenAI backend skill.

➡️ **Next module:** [08 · AI Agents](../08_AI_Agents/01_Agent_Fundamentals.md) — give models the ability to reason, use tools, and act in loops. RAG becomes one of the tools an agent can call.
