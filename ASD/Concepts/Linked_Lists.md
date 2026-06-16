# Linked Lists — C++ Internals & Patterns

> **Goal:** Understand pointer mechanics deeply, implement singly/doubly/circular lists, and master the two designs interviewers love: **LRU Cache** and **LFU Cache**. Pointer manipulation is the #1 source of bugs — we'll make it visual.

---

## 1. Mental Model: Nodes Scattered in Memory

Unlike arrays (contiguous), linked-list nodes live **anywhere** in memory, connected by pointers. This flips the trade-offs:

- **O(1) insert/delete** (if you have the node) → just rewire pointers, no shifting.
- **O(n) access** → no index arithmetic; you must walk from the head.
- **Cache-unfriendly** → nodes scattered → cache misses → slower than arrays in practice.

```mermaid
flowchart LR
    Head["head"] --> A["data:1<br/>next:●"]
    A --> B["data:2<br/>next:●"]
    B --> C["data:3<br/>next:null"]
    C --> Null["nullptr"]
```

**Key insight:** A linked list trades random access for cheap structural edits. Use it when you insert/delete a lot at known positions and rarely index.

---

## 2. Singly Linked List

```cpp
struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x) : val(x), next(nullptr) {}
};
```

### Core operations

```cpp
// Insert at head — O(1)
ListNode* insertHead(ListNode* head, int val) {
    ListNode* node = new ListNode(val);
    node->next = head;
    return node;            // new head
}

// Insert after a given node — O(1)
void insertAfter(ListNode* prev, int val) {
    ListNode* node = new ListNode(val);
    node->next = prev->next;
    prev->next = node;
}

// Delete node after `prev` — O(1)
void deleteAfter(ListNode* prev) {
    if (!prev->next) return;
    ListNode* tmp = prev->next;
    prev->next = tmp->next;
    delete tmp;             // free memory!
}

// Search — O(n)
ListNode* find(ListNode* head, int target) {
    for (ListNode* cur = head; cur; cur = cur->next)
        if (cur->val == target) return cur;
    return nullptr;
}
```

> **Memory:** Every `new` needs a matching `delete` to avoid leaks. In interviews state it; in production prefer smart pointers (`unique_ptr`).

---

## 3. The Reversal — Master This Cold

Reversing a list is the single most-tested linked-list skill. Three pointers: `prev`, `cur`, `next`.

```mermaid
flowchart LR
    subgraph Before
    H1["1"] --> H2["2"] --> H3["3"] --> N1["null"]
    end
    subgraph After
    N2["null"] <-- R1["1"]
    R2["2"] --> R1
    R3["3"] --> R2
    end
```

```cpp
ListNode* reverse(ListNode* head) {
    ListNode* prev = nullptr;
    ListNode* cur = head;
    while (cur) {
        ListNode* next = cur->next;  // 1. save next
        cur->next = prev;            // 2. reverse the link
        prev = cur;                  // 3. advance prev
        cur = next;                  // 4. advance cur
    }
    return prev;                     // new head
}
```

**Trace `1→2→3`:**

| Step | prev | cur | next | list so far |
|---|---|---|---|---|
| init | null | 1 | – | |
| 1 | 1 | 2 | 2 | 1→null |
| 2 | 2 | 3 | 3 | 2→1→null |
| 3 | 3 | null | null | 3→2→1→null |

> **The 4-line dance** (save → rewire → advance prev → advance cur) appears in reverse-K-group, reorder-list, palindrome checks. Memorize the order: **you must save `next` before you overwrite `cur->next`.**

### Recursive reversal

```cpp
ListNode* reverseRec(ListNode* head) {
    if (!head || !head->next) return head;
    ListNode* newHead = reverseRec(head->next);
    head->next->next = head;   // make the next node point back
    head->next = nullptr;
    return newHead;
}
```

---

## 4. The Dummy (Sentinel) Node Trick

A dummy node before the head eliminates special-casing for "delete/modify the head."

```cpp
ListNode* removeElements(ListNode* head, int val) {
    ListNode dummy(0);
    dummy.next = head;
    ListNode* prev = &dummy;
    while (prev->next) {
        if (prev->next->val == val) {
            ListNode* tmp = prev->next;
            prev->next = tmp->next;
            delete tmp;
        } else {
            prev = prev->next;
        }
    }
    return dummy.next;
}
```

> **Why it matters:** Without the dummy, removing the head requires separate code. The dummy makes the head "just another node." Use it whenever the head might change.

---

## 5. Doubly Linked List

Each node has `prev` and `next` → O(1) deletion **given just the node** (no need to find its predecessor). This is essential for LRU.

```cpp
struct DListNode {
    int key, val;
    DListNode *prev, *next;
    DListNode(int k = 0, int v = 0)
        : key(k), val(v), prev(nullptr), next(nullptr) {}
};
```

```mermaid
flowchart LR
    Null1["null"] <--> A["1"] <--> B["2"] <--> C["3"] <--> Null2["null"]
```

```cpp
// Remove a known node — O(1)
void remove(DListNode* node) {
    node->prev->next = node->next;
    node->next->prev = node->prev;
}

// Insert node right after `pos` — O(1)
void insertAfter(DListNode* pos, DListNode* node) {
    node->next = pos->next;
    node->prev = pos;
    pos->next->prev = node;
    pos->next = node;
}
```

---

## 6. Circular Linked List

The last node points back to the head (or in a doubly-circular list, `head->prev = tail`). Used in round-robin scheduling, Josephus problem.

```cpp
// Detect: tail->next == head
// Traversal must check "back to start" instead of nullptr
void traverse(ListNode* head) {
    if (!head) return;
    ListNode* cur = head;
    do {
        // process cur
        cur = cur->next;
    } while (cur != head);
}
```

---

## 7. LRU Cache — The Crown Jewel (LC #146)

**Requirement:** `get` and `put` in **O(1)**. Evict the **least recently used** item when full.

**Design:** HashMap (key → node) + Doubly Linked List (ordering by recency).
- HashMap gives O(1) lookup.
- DLL gives O(1) move-to-front and O(1) eviction-from-back.
- **Most recently used at front, least recently used at back.**

```mermaid
classDiagram
    class LRUCache {
        +unordered_map~int,Node*~ map
        +Node* head  (MRU sentinel)
        +Node* tail  (LRU sentinel)
        +int capacity
        +get(key) int
        +put(key, val) void
    }
    class Node {
        +int key
        +int val
        +Node* prev
        +Node* next
    }
    LRUCache --> Node : map points to nodes
```

```mermaid
flowchart LR
    Head["head<br/>(MRU side)"] <--> N1["key:3"] <--> N2["key:1"] <--> Tail["tail<br/>(LRU side)"]
    note["get/put move node next to head;<br/>eviction removes node before tail"]
```

```cpp
class LRUCache {
    struct Node {
        int key, val;
        Node *prev, *next;
        Node(int k, int v) : key(k), val(v), prev(nullptr), next(nullptr) {}
    };
    int cap;
    unordered_map<int, Node*> map;
    Node *head, *tail;   // sentinels

    void remove(Node* n) {
        n->prev->next = n->next;
        n->next->prev = n->prev;
    }
    void addFront(Node* n) {        // right after head
        n->next = head->next;
        n->prev = head;
        head->next->prev = n;
        head->next = n;
    }
public:
    LRUCache(int capacity) : cap(capacity) {
        head = new Node(0, 0);
        tail = new Node(0, 0);
        head->next = tail;
        tail->prev = head;
    }
    int get(int key) {
        if (map.find(key) == map.end()) return -1;
        Node* n = map[key];
        remove(n);
        addFront(n);               // mark as most recently used
        return n->val;
    }
    void put(int key, int value) {
        if (map.count(key)) {
            Node* n = map[key];
            n->val = value;
            remove(n);
            addFront(n);
            return;
        }
        if ((int)map.size() == cap) {       // evict LRU (node before tail)
            Node* lru = tail->prev;
            remove(lru);
            map.erase(lru->key);
            delete lru;
        }
        Node* n = new Node(key, value);
        map[key] = n;
        addFront(n);
    }
};
```

> **Why two sentinels?** `head` and `tail` dummy nodes mean `addFront`/`remove` never check for null — every real node always has a `prev` and `next`. This eliminates edge-case bugs.

> **C++ shortcut:** You can use `std::list` + `unordered_map<int, list<pair<int,int>>::iterator>` and `splice` to move nodes in O(1). But implementing the DLL by hand shows you understand the mechanism — interviewers prefer that.

---

## 8. LFU Cache (LC #460)

**Requirement:** Evict the **least frequently used**; break ties by least recently used. Still O(1).

**Design:** Two hash maps + a frequency-bucketed list structure.
- `keyNode`: key → node (holds val + freq).
- `freqList`: freq → doubly linked list of nodes with that frequency (ordered by recency within the bucket).
- `minFreq`: track the current minimum frequency for O(1) eviction.

```mermaid
flowchart TD
    subgraph FreqMap["freq → list of nodes (LRU order within bucket)"]
    F1["freq 1: [keyA] [keyB]"]
    F2["freq 2: [keyC]"]
    F3["freq 3: [keyD] [keyE]"]
    end
    Min["minFreq = 1"] -.evict from.-> F1
```

**On access (get/put existing):** remove node from its `freq` bucket, increment freq, append to `freq+1` bucket. If the emptied bucket was `minFreq` and is now empty, `minFreq++`.

**On insert when full:** evict the LRU node from the `minFreq` bucket, then insert new node at `freq=1`, set `minFreq=1`.

```cpp
class LFUCache {
    struct Node { int key, val, freq; };
    int cap, minFreq;
    unordered_map<int, list<Node>::iterator> keyNode;   // key → node iter
    unordered_map<int, list<Node>> freqList;            // freq → list (front=MRU)

    void touch(int key) {
        auto it = keyNode[key];
        int f = it->freq;
        Node nd = *it;
        freqList[f].erase(it);
        if (freqList[f].empty()) {
            freqList.erase(f);
            if (minFreq == f) minFreq++;
        }
        nd.freq++;
        freqList[nd.freq].push_front(nd);
        keyNode[key] = freqList[nd.freq].begin();
    }
public:
    LFUCache(int capacity) : cap(capacity), minFreq(0) {}

    int get(int key) {
        if (!keyNode.count(key)) return -1;
        int v = keyNode[key]->val;
        touch(key);
        return v;
    }
    void put(int key, int value) {
        if (cap == 0) return;
        if (keyNode.count(key)) {
            keyNode[key]->val = value;
            touch(key);
            return;
        }
        if ((int)keyNode.size() == cap) {           // evict LFU+LRU
            auto& lst = freqList[minFreq];
            keyNode.erase(lst.back().key);          // back = LRU in bucket
            lst.pop_back();
            if (lst.empty()) freqList.erase(minFreq);
        }
        freqList[1].push_front({key, value, 1});
        keyNode[key] = freqList[1].begin();
        minFreq = 1;
    }
};
```

> **The trick:** `minFreq` is only ever *reset to 1* on insert, or *incremented by 1* when its bucket empties. You never have to search for the new minimum — that's what keeps it O(1).

---

## 9. Clone List with Random Pointer (LC #138)

Each node has `next` **and** a `random` pointer to any node (or null). Clone the whole structure.

**Approach (O(1) extra space) — interweaving:**
1. Insert each clone right after its original: `A→A'→B→B'→...`.
2. Set clone randoms: `A'->random = A->random->next`.
3. Detach the two lists.

```mermaid
flowchart LR
    A["A"] --> Ac["A'"] --> B["B"] --> Bc["B'"] --> C["C"] --> Cc["C'"]
    note["Step 1: clone interleaved.<br/>Step 2: A'.random = A.random.next.<br/>Step 3: unzip the two lists."]
```

```cpp
Node* copyRandomList(Node* head) {
    if (!head) return nullptr;
    // 1. interleave clones
    for (Node* cur = head; cur; cur = cur->next->next) {
        Node* clone = new Node(cur->val);
        clone->next = cur->next;
        cur->next = clone;
    }
    // 2. assign randoms
    for (Node* cur = head; cur; cur = cur->next->next)
        if (cur->random) cur->next->random = cur->random->next;
    // 3. unzip
    Node* dummy = new Node(0);
    Node* copyTail = dummy;
    for (Node* cur = head; cur; cur = cur->next) {
        copyTail->next = cur->next;
        copyTail = copyTail->next;
        cur->next = cur->next->next;   // restore original
    }
    return dummy->next;
}
```

---

## 10. Complexity Recap

| Operation | Singly | Doubly |
|---|---|---|
| Access by index | O(n) | O(n) |
| Insert/delete at head | O(1) | O(1) |
| Insert/delete at tail | O(n)* | O(1) (with tail ptr) |
| Delete given node | O(n) (need prev) | O(1) |
| Reverse | O(n) | O(n) |

\* O(1) if you maintain a tail pointer for insertion, but deletion of tail in singly list is still O(n).

---

## Related Files
- Patterns: [Fast/Slow Pointers](../Patterns/09_Fast_Slow_Pointers.md), [In-Place LL Reversal](../Patterns/10_In_Place_LL_Reversal.md)
- Problems: [Linked Lists](../Problems/Linked_Lists/README.md), [LRU Cache](../Problems/Linked_Lists/LRU_Cache.md), [LFU Cache](../Problems/Linked_Lists/LFU_Cache.md)
