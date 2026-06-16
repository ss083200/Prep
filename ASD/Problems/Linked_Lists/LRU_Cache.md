# LRU Cache — LC #146

**Pattern:** HashMap + Doubly Linked List  
**Difficulty:** Medium  
**Companies:** Google, Amazon, Meta, Microsoft, Apple  
**Link:** [LeetCode #146](https://leetcode.com/problems/lru-cache/)

---

## Problem Statement

Design a data structure that follows the constraints of a **Least Recently Used (LRU) cache**.

Implement the `LRUCache` class:
- `LRUCache(int capacity)` — Initialize with positive size `capacity`.
- `int get(int key)` — Return the value if key exists, otherwise return `-1`.
- `void put(int key, int value)` — Update/insert. If the number of keys exceeds `capacity`, evict the **least recently used** key.

Both `get` and `put` must run in **O(1)** average time complexity.

### Examples

```
Input:
["LRUCache", "put", "put", "get", "put", "get", "put", "get", "get", "get"]
[[2], [1, 1], [2, 2], [1], [3, 3], [2], [4, 4], [1], [3], [4]]

Output:
[null, null, null, 1, null, -1, null, -1, 3, 4]
```

Explanation:
```
cache = LRUCache(2)
cache.put(1, 1)      // cache: {1=1}
cache.put(2, 2)      // cache: {1=1, 2=2}
cache.get(1)         // returns 1, cache: {2=2, 1=1}  (1 moved to recent)
cache.put(3, 3)      // evict key 2, cache: {1=1, 3=3}
cache.get(2)         // returns -1 (not found)
cache.put(4, 4)      // evict key 1, cache: {3=3, 4=4}
cache.get(1)         // returns -1
cache.get(3)         // returns 3
cache.get(4)         // returns 4
```

### Constraints
- `1 <= capacity <= 3000`
- `0 <= key <= 10^4`
- `0 <= value <= 10^5`
- At most `2 * 10^5` calls to `get` and `put`.

---

## Intuition

> **🔑 Hook: "HashMap for O(1) lookup, Doubly Linked List for O(1) ordering — together they give O(1) for everything"**

We need TWO things simultaneously:
1. **Fast lookup** by key → HashMap
2. **Fast ordering** (move to front on access, remove from back on eviction) → Doubly Linked List

Neither alone suffices:
- HashMap has no ordering
- Linked List has no random access

**Combined:** HashMap stores `key → pointer to DLL node`. The DLL maintains recency order.

```
╔═══════════════════════════════════════════════════════════════╗
║  LRU CACHE ARCHITECTURE                                      ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  HashMap (O(1) lookup):                                      ║
║  ┌───────────────────┐                                        ║
║  │ key=1 → node_ptr  │──────┐                               ║
║  │ key=3 → node_ptr  │──┐   │                               ║
║  │ key=4 → node_ptr  │┐ │   │                               ║
║  └───────────────────┘│ │   │                               ║
║                         │ │   │                               ║
║  Doubly Linked List:    │ │   │   (O(1) move/remove)          ║
║                         v v   v                               ║
║  [HEAD] ↔ [4,4] ↔ [3,3] ↔ [1,1] ↔ [TAIL]                  ║
║  dummy    most          ←───────→  least     dummy           ║
║           recent                   recent                     ║
║                                                               ║
║  GET(key): map lookup → get node → splice to front → return   ║
║  PUT(key): exists? update+splice. New? Add front. Full? pop back.║
║  EVICT: always remove from TAIL side (least recently used)    ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

### Operations Breakdown

| Operation | What happens | Why O(1) |
|-----------|-------------|----------|
| `get(key)` | Map lookup + move node to DLL front | Map is O(1), DLL splice is O(1) |
| `put(key, val)` new | Create node at DLL front + map insert. If full, pop back + erase from map | All O(1) |
| `put(key, val)` exists | Update value + move to front | Same as get |

---

## Approach 1: Using `std::list` (C++ STL)

```cpp
class LRUCache {
    int cap;
    list<pair<int,int>> dll;  // DLL: front = most recent, back = least recent
    unordered_map<int, list<pair<int,int>>::iterator> mp;  // key → DLL iterator
    
public:
    LRUCache(int capacity) : cap(capacity) {}
    
    int get(int key) {
        if (!mp.count(key)) return -1;        // Key not found
        
        // Move accessed node to front (most recent)
        dll.splice(dll.begin(), dll, mp[key]);  // O(1) move within same list
        return mp[key]->second;                 // Return value
    }
    
    void put(int key, int value) {
        if (mp.count(key)) {
            // Key exists: update value and move to front
            mp[key]->second = value;
            dll.splice(dll.begin(), dll, mp[key]);
        } else {
            // New key: check capacity
            if ((int)dll.size() == cap) {
                // Evict least recently used (back of list)
                mp.erase(dll.back().first);  // Remove from map
                dll.pop_back();              // Remove from DLL
            }
            // Insert new entry at front
            dll.emplace_front(key, value);
            mp[key] = dll.begin();
        }
    }
};
```

---

## Approach 2: Manual DLL (Interview-preferred)

```cpp
class LRUCache {
    struct Node {
        int key, val;
        Node *prev, *next;
        Node(int k, int v) : key(k), val(v), prev(nullptr), next(nullptr) {}
    };
    
    int cap;
    unordered_map<int, Node*> mp;  // key → node pointer
    Node *head, *tail;             // Dummy sentinels
    
    // Remove node from its current position in DLL
    void remove(Node* node) {
        node->prev->next = node->next;
        node->next->prev = node->prev;
    }
    
    // Insert node right after head (most recent position)
    void insertFront(Node* node) {
        node->next = head->next;
        node->prev = head;
        head->next->prev = node;
        head->next = node;
    }
    
public:
    LRUCache(int capacity) : cap(capacity) {
        head = new Node(0, 0);  // Dummy head
        tail = new Node(0, 0);  // Dummy tail
        head->next = tail;
        tail->prev = head;
    }
    
    int get(int key) {
        if (!mp.count(key)) return -1;
        
        Node* node = mp[key];
        remove(node);          // Remove from current position
        insertFront(node);     // Move to front (most recent)
        return node->val;
    }
    
    void put(int key, int value) {
        if (mp.count(key)) {
            Node* node = mp[key];
            node->val = value;     // Update value
            remove(node);          // Remove from current position
            insertFront(node);     // Move to front
        } else {
            if ((int)mp.size() == cap) {
                // Evict: remove node just before tail (least recent)
                Node* lru = tail->prev;
                remove(lru);
                mp.erase(lru->key);
                delete lru;
            }
            // Insert new node at front
            Node* node = new Node(key, value);
            insertFront(node);
            mp[key] = node;
        }
    }
};
```

---

## Dry Run — Visual

```
Operations: capacity=2, put(1,1), put(2,2), get(1), put(3,3), get(2)

┌──────────────────────────────────────────────────────────────┐
│ put(1,1): Insert at front                                    │
│   [HEAD] ↔ [1,1] ↔ [TAIL]                                  │
│   map: {1→node1}                                            │
│                                                              │
│ put(2,2): Insert at front                                    │
│   [HEAD] ↔ [2,2] ↔ [1,1] ↔ [TAIL]                         │
│   map: {1→node1, 2→node2}                                  │
│                                                              │
│ get(1): Found! Move [1,1] to front, return 1                 │
│   [HEAD] ↔ [1,1] ↔ [2,2] ↔ [TAIL]                         │
│                                                              │
│ put(3,3): Cache full! Evict LRU = tail.prev = [2,2]          │
│   Remove [2,2], erase key 2 from map                        │
│   Insert [3,3] at front                                      │
│   [HEAD] ↔ [3,3] ↔ [1,1] ↔ [TAIL]                         │
│   map: {1→node1, 3→node3}                                  │
│                                                              │
│ get(2): Not in map → return -1                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Operation | Time | Space |
|-----------|------|-------|
| get | O(1) | O(capacity) total |
| put | O(1) | O(capacity) total |

---

## Similar Problems
- [LFU Cache (LC #460)](https://leetcode.com/problems/lfu-cache/) — frequency-based eviction
- [Design HashMap (LC #706)](https://leetcode.com/problems/design-hashmap/)
- [All O`one Data Structure (LC #432)](https://leetcode.com/problems/all-oone-data-structure/)

## Related Patterns
- [Hashing](../../Patterns/05_Hashing.md)
