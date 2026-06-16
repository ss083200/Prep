# LFU Cache — LC #460

**Pattern:** HashMap + Frequency Map + Doubly Linked Lists  
**Difficulty:** Hard  
**Companies:** Google, Amazon, Microsoft  
**Link:** [LeetCode #460](https://leetcode.com/problems/lfu-cache/)

---

## Problem Statement

Design and implement a data structure for a **Least Frequently Used (LFU)** cache.

Implement the `LFUCache` class:
- `LFUCache(int capacity)` — Initialize with positive capacity.
- `int get(int key)` — Get value if exists (counts as a use), else return -1.
- `void put(int key, int value)` — Update/insert. If at capacity, evict the **least frequently used** key. If tie in frequency, evict the **least recently used** among them.

Both operations must be **O(1)** time.

### Examples

```
Input:
["LFUCache", "put", "put", "get", "put", "get", "get", "put", "get", "get", "get"]
[[2], [1, 1], [2, 2], [1], [3, 3], [2], [3], [4, 4], [1], [3], [4]]

Output:
[null, null, null, 1, null, -1, 3, null, -1, 3, 4]
```

### Constraints
- `1 <= capacity <= 10^4`
- `0 <= key <= 10^5`
- `0 <= value <= 10^9`
- At most `2 * 10^5` calls total.

---

## Intuition

> **🔑 Hook: "Three hashmaps orchestrate the dance — one for values, one for per-frequency LRU lists, one for positions. Track minFreq to know where to evict."**

LFU is LRU **per frequency bucket**. We need:
1. `keyVal`: key → {value, frequency} — O(1) lookup
2. `freqList`: frequency → ordered list of keys (LRU order within same freq)
3. `keyIter`: key → iterator into its frequency list (for O(1) removal)
4. `minFreq`: tracks the lowest frequency bucket for O(1) eviction

```
╔═══════════════════════════════════════════════════════════════╗
║  LFU CACHE ARCHITECTURE                                      ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  keyVal:  {key → (value, freq)}                             ║
║                                                               ║
║  freqList (per-frequency LRU lists):                          ║
║  ┌──────────────────────────────────────────────┐          ║
║  │ freq=1: [key5] → [key3] → [key7]              │  ← minFreq║
║  │          most recent      least recent (evict)│          ║
║  │                                                │          ║
║  │ freq=2: [key1] → [key4]                       │          ║
║  │                                                │          ║
║  │ freq=5: [key2]                                 │          ║
║  └──────────────────────────────────────────────┘          ║
║                                                               ║
║  On GET/PUT (existing key):                                  ║
║    1. Remove key from freqList[old_freq]                      ║
║    2. If freqList[old_freq] empty & old_freq == minFreq:      ║
║       minFreq++                                               ║
║    3. Add key to freqList[old_freq + 1] (front = most recent) ║
║                                                               ║
║  On PUT (new key, cache full):                                ║
║    Evict: freqList[minFreq].back() (LRU of least-freq bucket) ║
║    Insert new key in freqList[1], set minFreq = 1             ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

### The `touch` helper (frequency promotion)

Every access (get or put on existing key) must:
1. Remove key from its current frequency list
2. If that list becomes empty AND it was the minFreq bucket, increment minFreq
3. Insert key into the `freq + 1` list

### Why `minFreq = 1` on new insert?

A newly inserted key always starts with frequency 1, which is guaranteed to be the minimum.

---

## Optimal — O(1) per operation

```cpp
class LFUCache {
    int cap, minFreq;
    
    // key → {value, frequency}
    unordered_map<int, pair<int,int>> keyVal;
    
    // frequency → list of keys in LRU order (front=most recent, back=least recent)
    unordered_map<int, list<int>> freqList;
    
    // key → iterator in its frequency list (for O(1) removal)
    unordered_map<int, list<int>::iterator> keyIter;
    
    // Promote a key: move from freq f to freq f+1
    void touch(int key) {
        int f = keyVal[key].second++;         // Get old freq, increment it
        freqList[f].erase(keyIter[key]);      // Remove from old freq list
        
        // If old freq bucket is now empty, clean up
        if (freqList[f].empty()) {
            freqList.erase(f);
            if (minFreq == f) minFreq++;       // Bump minFreq if needed
        }
        
        int nf = f + 1;                       // New frequency
        freqList[nf].push_front(key);         // Add to front of new freq list (most recent)
        keyIter[key] = freqList[nf].begin();  // Update iterator
    }
    
public:
    LFUCache(int capacity) : cap(capacity), minFreq(0) {}
    
    int get(int key) {
        if (!keyVal.count(key)) return -1;    // Key not found
        touch(key);                           // Promote frequency
        return keyVal[key].first;             // Return value
    }
    
    void put(int key, int value) {
        if (cap <= 0) return;                 // Edge case: zero capacity
        
        if (keyVal.count(key)) {
            // Key exists: update value and promote
            keyVal[key].first = value;
            touch(key);
            return;
        }
        
        // New key: check if we need to evict
        if ((int)keyVal.size() == cap) {
            // Evict: LRU of the least-frequency bucket
            int evict = freqList[minFreq].back();   // LRU key in min-freq bucket
            freqList[minFreq].pop_back();           // Remove from list
            if (freqList[minFreq].empty()) {
                freqList.erase(minFreq);
            }
            keyIter.erase(evict);                   // Remove iterator
            keyVal.erase(evict);                    // Remove key-value
        }
        
        // Insert new key with frequency 1
        keyVal[key] = {value, 1};
        freqList[1].push_front(key);                // Add to freq-1 list (most recent)
        keyIter[key] = freqList[1].begin();
        minFreq = 1;                                // New key always has min freq
    }
};
```

---

## Dry Run — Visual

```
Operations: capacity=2, put(1,1), put(2,2), get(1), put(3,3), get(2), get(3)

┌──────────────────────────────────────────────────────────────┐
│ put(1,1):                                                    │
│   keyVal: {1:(1,1)}                                          │
│   freqList[1]: [1]                                           │
│   minFreq = 1                                                │
│                                                              │
│ put(2,2):                                                    │
│   keyVal: {1:(1,1), 2:(2,1)}                                 │
│   freqList[1]: [2, 1]  (2 is most recent)                    │
│   minFreq = 1                                                │
│                                                              │
│ get(1): found, touch(1)                                      │
│   Remove 1 from freqList[1]: [2]                             │
│   Add 1 to freqList[2]: [1]                                  │
│   keyVal: {1:(1,2), 2:(2,1)}                                 │
│   minFreq still 1 (freqList[1] not empty)                    │
│   Return 1                                                   │
│                                                              │
│ put(3,3): cache full, evict from freqList[minFreq=1]         │
│   Evict: freqList[1].back() = key 2                          │
│   Remove key 2 from everything                               │
│   Insert key 3: keyVal:{1:(1,2), 3:(3,1)}                    │
│   freqList[1]: [3], freqList[2]: [1]                         │
│   minFreq = 1                                                │
│                                                              │
│ get(2): not found → return -1                               │
│ get(3): found, touch(3) → freq 1→2                          │
│   freqList[1]: [] (empty, erase, minFreq=1 → minFreq=2)     │
│   freqList[2]: [3, 1]                                        │
│   Return 3                                                   │
└──────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Operation | Time | Space |
|-----------|------|-------|
| get | O(1) | O(capacity) total |
| put | O(1) | O(capacity) total |

---

## LFU vs LRU Comparison

| Feature | LRU (LC #146) | LFU (LC #460) |
|---------|---------------|---------------|
| Eviction policy | Least recently used | Least frequently used (tie: LRU) |
| Data structures | 1 DLL + 1 map | Multiple DLLs (per freq) + 3 maps |
| Tracking | Recency order | Frequency + recency within freq |
| Complexity | Simpler | More complex |

---

## Similar Problems
- [LRU Cache (LC #146)](https://leetcode.com/problems/lru-cache/) — simpler version
- [All O`one Data Structure (LC #432)](https://leetcode.com/problems/all-oone-data-structure/)

## Related Patterns
- [Hashing](../../Patterns/05_Hashing.md)
