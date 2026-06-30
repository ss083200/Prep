# 🗃️ Design an LRU Cache

> **Goal:** build a fixed-capacity cache that supports `get(key)` and `put(key, value)` in **O(1)** time, and when it's full, evicts the **Least Recently Used** entry to make room.

LRU is the most-asked data-structure design in interviews because it forces one specific insight: **a hash map gives you O(1) lookup but no order; a linked list gives you O(1) reordering but no lookup — so you combine them.** Nailing *why* you need both is the whole point.

---

## 📖 Tiny Glossary (read first, 60 seconds)

| Term | Plain meaning |
|------|---------------|
| **Cache** | A small, fast store that remembers recent results so you don't recompute/refetch. |
| **Capacity** | The max number of entries. Exceed it and something must go. |
| **LRU** | *Least Recently Used* — the entry that was accessed longest ago. |
| **Evict** | Remove an entry to free space. |
| **Touch** | Mark an entry as *just used* (move it to the "most recent" end). |
| **Hit / Miss** | `get` found the key (hit) / didn't (miss). |

One sentence: **keep entries in a list ordered most-recent → least-recent, and a hash map from key → that entry's node, so every operation is O(1).**

---

# LEVEL 1 — Beginner: what does "least recently used" mean?

Picture a small shelf that holds 2 books. Every time you read a book, you put it back on the **left**. When you buy a 3rd book but the shelf is full, you throw away the one on the **right** — the book you haven't touched in the longest time.

```mermaid
flowchart LR
    MRU[most recently used] --- A[key 3] --- B[key 1] --- LRU[least recently used]
```

**Reading the diagram.** The list is ordered by recency: the left end is the *most* recently used, the right end is the *least*. Two operations keep it honest: **(1)** every `get` or `put` of an existing key moves that entry to the left (it's now the freshest); **(2)** when full, eviction removes the right-most entry. That ordering *is* the cache's memory of "who's been used recently."

### Why not just a plain array or map?

- A **plain map** has O(1) lookup but no notion of order — you can't find "the oldest" without scanning everything (O(n)).
- A **plain list** can reorder in O(1) but finding a key means walking the whole list (O(n)).

Neither alone gives O(1) for *both* lookup *and* recency-reorder. The trick is to use **both at once**.

---

# LEVEL 2 — Intermediate: the hash-map + doubly-linked-list combo

```mermaid
flowchart TD
    subgraph Map[hash map: key -> node]
        K1[1] --> N1
        K3[3] --> N3
    end
    subgraph List[doubly linked list MRU..LRU]
        N3[node key3 val30] <--> N1[node key1 val10]
    end
```

**Reading the diagram.** Two structures point at the *same* nodes:

- The **hash map** answers "where is key K?" in O(1) by mapping the key to its list node.
- The **doubly linked list** answers "what's the order?" — front = most recent, back = least recent — and lets us *move a node to the front* or *drop the back node* in O(1), because with a node pointer we can splice without scanning.

The map gives **fast find**; the list gives **fast reorder + fast evict**. Together: every operation O(1). This pairing is *the* canonical answer.

## What each operation does

```mermaid
sequenceDiagram
    participant C as Caller
    participant Cache
    participant Map as HashMap
    participant List as LinkedList
    C->>Cache: get(1)
    Cache->>Map: find(1)
    Map-->>Cache: node ptr
    Cache->>List: move node to front (touch)
    Cache-->>C: value
    C->>Cache: put(3, 30) when full
    Cache->>List: read back node (LRU)
    Cache->>Map: erase(LRU key)
    Cache->>List: pop_back, push_front(new)
    Cache->>Map: insert(3 -> new node)
```

**Reading the diagram.** A `get` finds the node via the map, then *touches* it (splice to front) so it counts as freshly used. A `put` on a full cache reads the **back** node (the LRU), erases it from *both* the map and the list, then inserts the new entry at the front and records it in the map. Every arrow is O(1) — no scanning anywhere.

### Patterns angle

LRU is data-structure-driven, but design patterns still show up:

| Requirement | Pattern |
|-------------|---------|
| "Swap LRU for LFU / FIFO / random eviction" | **Strategy** (pluggable eviction policy) |
| "Cache sits in front of a slow data source" | **Proxy** (caching proxy) |
| "Notify on eviction (write-back to DB)" | **Observer** |
| "Build caches with different configs" | **Factory / Builder** |

---

# LEVEL 3 — Advanced: a runnable O(1) implementation

We use `std::list` (a doubly linked list) and `std::list::splice`, which moves a node in O(1) without copying. The map stores **iterators** (stable in `std::list`) so we can jump straight to any node.

```cpp
#include <iostream>
#include <list>
#include <unordered_map>
#include <string>

class LRUCache {
    int capacity;
    // most-recent at front, least-recent at back
    std::list<std::pair<int,int>> items;                       // (key, value)
    std::unordered_map<int, std::list<std::pair<int,int>>::iterator> index;

    void touch(std::list<std::pair<int,int>>::iterator it) {
        items.splice(items.begin(), items, it);                // move node to front, O(1)
    }
public:
    explicit LRUCache(int cap): capacity(cap) {}

    int get(int key) {
        auto it = index.find(key);
        if (it == index.end()) { std::cout << "  get(" << key << ") -> MISS\n"; return -1; }
        touch(it->second);                                     // it's now most-recent
        std::cout << "  get(" << key << ") -> " << it->second->second << "\n";
        return it->second->second;
    }

    void put(int key, int value) {
        auto it = index.find(key);
        if (it != index.end()) {                               // update existing
            it->second->second = value;
            touch(it->second);
            std::cout << "  put(" << key << "," << value << ") [update]\n";
            return;
        }
        if ((int)items.size() == capacity) {                   // full -> evict LRU (back)
            auto lru = items.back();
            std::cout << "  put(" << key << "," << value << ") [evict key " << lru.first << "]\n";
            index.erase(lru.first);
            items.pop_back();
        } else {
            std::cout << "  put(" << key << "," << value << ")\n";
        }
        items.emplace_front(key, value);                       // new entry = most-recent
        index[key] = items.begin();
    }

    void dump() {
        std::cout << "  state (MRU->LRU): ";
        for (auto& kv : items) std::cout << "[" << kv.first << ":" << kv.second << "] ";
        std::cout << "\n";
    }
};

int main() {
    LRUCache cache(2);
    cache.put(1, 10);
    cache.put(2, 20);
    cache.dump();
    cache.get(1);          // 1 becomes MRU; order now 1,2
    cache.put(3, 30);      // full -> evict LRU (key 2)
    cache.dump();
    cache.get(2);          // MISS (was evicted)
    cache.put(4, 40);      // evict LRU (key 1)
    cache.dump();
    cache.get(1);          // MISS
    cache.get(3);          // hit -> 30
    cache.get(4);          // hit -> 40
}
```

**Output:**

```
  put(1,10)
  put(2,20)
  state (MRU->LRU): [2:20] [1:10] 
  get(1) -> 10
  put(3,30) [evict key 2]
  state (MRU->LRU): [3:30] [1:10] 
  get(2) -> MISS
  put(4,40) [evict key 1]
  state (MRU->LRU): [4:40] [3:30] 
  get(1) -> MISS
  get(3) -> 30
  get(4) -> 40
```

### Dry run — watch the recency order move

1. `put(1,10)` → list `[1]`. `put(2,20)` → list `[2,1]` (newest at front). dump shows `[2:20] [1:10]`.
2. `get(1)` → hit; **touch** moves 1 to front → list `[1,2]`. Now 2 is the LRU.
3. `put(3,30)` → cache full (cap 2). Evict the **back** = key 2. Insert 3 at front → list `[3,1]`.
4. `get(2)` → key 2 was evicted → **MISS**.
5. `put(4,40)` → full again; back is key 1 → evict it. Insert 4 → list `[4,3]`.
6. `get(1)` → MISS (evicted in step 5). `get(3)` → 30. `get(4)` → 40. ✅ Exactly the LRU contract.

The crucial moment is **step 2**: `get(1)` *changed the eviction victim* from key 1 to key 2. That's what "least *recently used*" means — reads count as usage.

### Complexity

| Operation | Time | Why |
|-----------|------|-----|
| `get` | O(1) | map find + list splice |
| `put` | O(1) | map find/insert + list push/pop |
| space | O(capacity) | one node + one map entry per item |

### Scaling notes (real caches)

- **Thread safety.** Wrap operations in a lock, or shard the cache into N independent segments to reduce contention (what real caches like Caffeine/Guava do).
- **TTL / expiry.** Entries often expire by time *and* by LRU; you maintain an expiry heap or lazy-check on read.
- **Eviction policy as Strategy.** LRU, LFU, FIFO, ARC, and random are interchangeable policies — make the policy a pluggable object.
- **Write-back vs write-through.** On eviction you may need to flush a dirty value to the backing store — an **Observer** on eviction.
- **Distributed cache.** Redis/Memcached scale this across machines with consistent hashing; the per-node structure is still this map+list idea.

---

# How this satisfies SOLID

- **S — Single Responsibility.** The cache manages capacity + recency; it doesn't compute values or talk to a DB.
- **O — Open/Closed.** Make eviction a `EvictionPolicy` Strategy and you can add LFU without touching the cache core.
- **L — Liskov.** Any `EvictionPolicy` is substitutable in the cache.
- **I — Interface Segregation.** A cache exposes only `get`/`put` (and maybe `dump`) — a tiny surface.
- **D — Dependency Inversion.** Callers depend on the cache's `get`/`put` abstraction, not its internal list/map.

---

# Interview Q&A bank

**Q1. Why a hash map *and* a doubly linked list?**
Map gives O(1) key lookup but no order; list gives O(1) reorder/evict but no lookup. Combined, both `get` and `put` are O(1).

**Q2. Why *doubly* linked, not singly?**
To remove a node (and the back node) in O(1) you need its predecessor pointer. A singly linked list would be O(n) to find the previous node.

**Q3. Does `get` change eviction order?**
Yes — a read counts as "used", so the entry moves to most-recent and a *different* entry becomes the next eviction victim. (See dry-run step 2.)

**Q4. What does `splice` buy you?**
`std::list::splice` relinks an existing node in O(1) without copying the value — perfect for "move to front".

**Q5. Why store iterators in the map?**
`std::list` iterators stay valid across insertions/erasures of other nodes, so the map can point straight at a node and we touch/erase in O(1).

**Q6. How do you make it thread-safe at scale?**
Lock per operation, or shard into segments each with its own lock to cut contention; that's how production caches do it.

**Q7. How would you switch to LFU?**
Make eviction a Strategy. LFU needs a frequency count + a structure ordered by frequency (e.g. buckets); the map+node skeleton stays.

---

# Pitfalls & curveballs

- **Forgetting to touch on `get`.** If reads don't reorder, you've built FIFO, not LRU.
- **Updating value but not recency on `put` of an existing key.** An update *is* a use — move it to front.
- **Evicting before inserting vs after.** Evict the LRU first when full, *then* insert; doing it backwards can evict the entry you just added.
- **Using a singly linked list.** Removal becomes O(n); interviewers will catch this.
- **Invalidated iterators.** Only `std::list` (and a few others) keep iterators stable on unrelated edits — don't try this with `std::vector`.

---

# Exercises

**Beginner**
1. Add a `size()` and an `erase(key)`.
2. Make the cache generic over value type with a template.

**Intermediate**
3. Add per-entry **TTL**; a `get` on an expired entry is a miss and removes it.
4. Extract eviction into an `EvictionPolicy` Strategy and implement **FIFO** as an alternative.

**Advanced**
5. Implement **LFU** (least-frequently-used) in O(1) using frequency buckets.
6. Make the cache thread-safe via **sharding** (N segments) and show two threads hitting different shards without blocking.

---

# 📚 References / further reading
- LeetCode 146 (LRU Cache) and 460 (LFU Cache) — the canonical problems.
- Caffeine / Guava cache design docs — real-world LRU/TinyLFU with sharding.
- *Design Patterns* (GoF) — Strategy (eviction policy), Proxy (caching proxy).

---

# ✅ Takeaways
- **Map + doubly linked list = O(1) for both lookup and recency reorder.** That's the whole trick.
- `get` and `put` both **touch** the entry to the most-recent end; eviction drops the least-recent end.
- A read *is* a use — `get` changes who gets evicted next.
- Make **eviction a Strategy** to support LFU/FIFO; shard for thread safety at scale.

➡ Next: [URL Shortener](./14_URL_Shortener.md)
