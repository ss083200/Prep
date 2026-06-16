# Hash Tables — C++ Internals

> **Goal:** Understand how hashing achieves O(1) average lookups, the two collision-resolution strategies, why worst case is O(n), rolling hashes for string matching, and the practical differences between `unordered_map`/`map`/`set`.

---

## 1. The Core Idea

A hash table maps **keys → array indices** via a **hash function**, giving O(1) average access without storing keys in sorted order.

```mermaid
flowchart LR
    K["key 'apple'"] -->|hash()| H["hash value 982734"]
    H -->|"% bucketCount"| I["index 7"]
    I --> B["bucket[7] stores (apple → value)"]
```

**O(1) average** lookup/insert/delete — *if* the hash function spreads keys uniformly and the load factor is kept low.

---

## 2. Collisions Are Inevitable

By the **pigeonhole principle**, more keys than buckets ⇒ two keys hash to the same index. Two resolution strategies:

### A. Separate Chaining
Each bucket holds a **linked list** (or small vector) of entries. Collisions append to the list.

```mermaid
flowchart LR
    subgraph Buckets
    B0["[0]"] --> E0["catfish→9"]
    B1["[1]"] --> nil1["∅"]
    B2["[2]"] --> E2a["apple→3"] --> E2b["grape→7"]
    end
    note["apple and grape collided at bucket 2 → chained"]
```

- Lookup: hash to bucket, then linear-scan the chain.
- **Average O(1)** if load factor (items / buckets) is small; **worst O(n)** if everything chains into one bucket.
- `std::unordered_map` uses chaining.

### B. Open Addressing
On collision, **probe** for the next free slot (linear, quadratic, or double hashing). All entries live in the array itself.

```mermaid
flowchart LR
    subgraph Array
    A0["apple→3"] --- A1["grape→7 (probed +1)"] --- A2["∅"] --- A3["∅"]
    end
    note["grape hashed to 0 (taken) → linear probe to index 1"]
```

- No pointers → cache-friendly.
- Suffers **clustering**; needs load factor < ~0.7 and tombstones for deletion.

| | Chaining | Open Addressing |
|---|---|---|
| Memory | Extra pointers | Compact |
| Cache | Worse | Better |
| Deletion | Easy | Needs tombstones |
| Load factor tolerance | > 1 OK | Must stay < ~0.7 |

---

## 3. Why Worst Case Is O(n)

If the hash function is poor (or an adversary crafts colliding keys), all entries land in one bucket → lookups degrade to a linear scan. This is why:
- Good hash functions matter (randomized seeds defend against adversarial input).
- Some libraries switch a long chain to a balanced tree (Java 8 does; C++ does not).

```mermaid
flowchart TD
    Good["Uniform hashing<br/>→ short chains<br/>→ O(1)"]
    Bad["All keys collide<br/>→ one long chain<br/>→ O(n)"]
```

---

## 4. Load Factor & Rehashing

**Load factor α = number of elements / number of buckets.** When α exceeds a threshold (`max_load_factor`, default 1.0), the table **rehashes**: allocates more buckets and redistributes all entries — an O(n) operation amortized over many inserts.

```cpp
unordered_map<int,int> m;
m.reserve(1000);            // pre-size to avoid rehashes (big speedup!)
m.max_load_factor(0.5);     // trade memory for fewer collisions
```

> **Performance tip:** If you know roughly how many keys you'll insert, call `reserve(n)` up front. Repeated rehashing is a common hidden cost in tight loops.

---

## 5. STL Hash Containers

```cpp
#include <unordered_map>
#include <unordered_set>

unordered_map<string,int> freq;     // key→value, avg O(1)
freq["apple"]++;                    // inserts with 0 then increments
freq.count("apple");                // 1 if present
freq.find("x") == freq.end();       // membership test
freq.erase("apple");

unordered_set<int> seen;            // unique keys, avg O(1)
seen.insert(5);
seen.count(5);                      // 1
```

### Ordered vs Unordered

| Container | Backed by | Ops | Order |
|---|---|---|---|
| `unordered_map`/`set` | Hash table | avg O(1), worst O(n) | None |
| `map`/`set` | Red-black tree | O(log n) | Sorted |

Use `map`/`set` when you need **sorted iteration, `lower_bound`, or ordered range queries**; use `unordered_*` for raw speed.

> **Gotcha:** `unordered_map::operator[]` **inserts a default value** if the key is absent. `if (m[k] == ...)` can silently add entries. Use `m.count(k)` / `m.find(k)` for pure lookups.

---

## 6. Hashing Custom Types

Standard types hash out of the box; custom keys need a hash functor.

```cpp
struct PairHash {
    size_t operator()(const pair<int,int>& p) const {
        return hash<long long>()((long long)p.first * 1000003LL + p.second);
    }
};
unordered_map<pair<int,int>, int, PairHash> grid;
```

> Don't XOR two `hash()` values naively (`h1 ^ h2`) — symmetric keys collide. Combine with a multiplier or boost-style `seed ^= h + 0x9e3779b9 + (seed<<6) + (seed>>2)`.

---

## 7. Rolling Hash (Rabin-Karp)

For substring search, recompute the hash of a sliding window in **O(1)** by removing the leaving char and adding the entering char — instead of O(m) per window.

```mermaid
flowchart LR
    W1["hash('abc')"] -->|"slide: remove 'a', add 'd'"| W2["hash('bcd') in O(1)"]
```

`hash = (hash - leaving*p^(m-1)) * p + entering`, all mod a large prime.

```cpp
// Rabin-Karp: find pattern in text
const long long P = 31, MOD = 1e9 + 7;
int rabinKarp(const string& text, const string& pat) {
    int n = text.size(), m = pat.size();
    if (m > n) return -1;
    long long patHash = 0, winHash = 0, power = 1;
    for (int i = 0; i < m; i++) {
        patHash = (patHash * P + pat[i]) % MOD;
        winHash = (winHash * P + text[i]) % MOD;
        if (i) power = (power * P) % MOD;
    }
    for (int i = 0; i + m <= n; i++) {
        if (patHash == winHash && text.compare(i, m, pat) == 0) return i;
        if (i + m < n) {                              // slide window
            winHash = ((winHash - text[i] * power % MOD + MOD) % MOD * P
                       + text[i + m]) % MOD;
        }
    }
    return -1;
}
```

Average O(n + m); used in string matching, detecting duplicate substrings (LC #1044), and 2D pattern search.

---

## 8. When to Reach for a Hash Table

| Problem signal | Use |
|---|---|
| "Have I seen this before?" | `unordered_set` |
| "Count occurrences" | `unordered_map<key,int>` |
| "Two-sum / complement lookup" | `unordered_map<value,index>` |
| "Group by key" | `unordered_map<key, vector<...>>` |
| "Prefix-sum target subarray" | `unordered_map<prefixSum,count>` |
| Need sorted order / ranges | `map`/`set` instead |

---

## 9. Complexity Recap

| Operation | unordered (avg) | unordered (worst) | ordered (map/set) |
|---|---|---|---|
| Insert | O(1) | O(n) | O(log n) |
| Find | O(1) | O(n) | O(log n) |
| Erase | O(1) | O(n) | O(log n) |
| Ordered iteration | ❌ | ❌ | O(n) |

---

## Related Files
- Patterns: [Prefix Sum](../Patterns/04_Prefix_Sum_Difference_Array.md)
- Problems: [Hashing](../Problems/Hashing/README.md)
- Concepts: [Tries](Tries.md)
