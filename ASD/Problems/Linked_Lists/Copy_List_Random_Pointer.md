# Copy List with Random Pointer — LC #138

**Pattern:** Hashing / Interweave Technique  
**Difficulty:** Medium  
**Companies:** Amazon, Microsoft, Meta, Google  
**Link:** [LeetCode #138](https://leetcode.com/problems/copy-list-with-random-pointer/)

---

## Problem Statement

A linked list of length `n` is given such that each node contains an additional random pointer, which could point to any node in the list, or `null`.

Construct a **deep copy** of the list. The deep copy should consist of exactly `n` brand new nodes, where each new node has its value set to the value of its corresponding original node. Both the `next` and `random` pointer of the new nodes should point to new nodes in the copied list (not original nodes).

Return the head of the copied linked list.

### Examples

**Example 1:**
```
Input:  head = [[7,null],[13,0],[11,4],[10,2],[1,0]]
Output: [[7,null],[13,0],[11,4],[10,2],[1,0]]
```

```
Original:
  [7] → [13] → [11] → [10] → [1] → NULL
   │      │       │       │      │
   ↓      ↓       ↓       ↓      ↓
  NULL    [7]    [1]    [11]   [7]     (random pointers)
```

### Constraints
- `0 <= n <= 1000`
- `-10^4 <= Node.val <= 10^4`
- `random` is `null` or pointing to a node in the linked list.

---

## Intuition

> **🔑 Hook: "The hard part is mapping old random pointers to new nodes. HashMap solves it directly; Interweaving is the O(1)-space trick."**

The `next` pointer is easy to clone (just iterate). The challenge is `random` — it can point anywhere, and we need the copy to point to the **corresponding copy node**, not the original.

### Approach 1: HashMap

Create a mapping: `original node → copy node`. Then for each original, set `copy.next` and `copy.random` using the map.

### Approach 2: Interweave (O(1) space)

Instead of a HashMap, **embed copies right next to originals**:

```
╔═══════════════════════════════════════════════════════════════╗
║  THE INTERWEAVE TECHNIQUE (3 passes)                         ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  Original: [A] → [B] → [C] → NULL                           ║
║                                                               ║
║  Pass 1: INSERT COPIES (interweave)                          ║
║  [A] → [A'] → [B] → [B'] → [C] → [C'] → NULL             ║
║                                                               ║
║  Pass 2: SET RANDOM POINTERS                                 ║
║  If A.random = C, then A'.random = C.next = C'              ║
║  (The copy is always right after the original!)              ║
║                                                               ║
║  Pass 3: SEPARATE the two lists                              ║
║  Original: [A] → [B] → [C] → NULL                           ║
║  Copy:     [A'] → [B'] → [C'] → NULL                        ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

The genius: after interweaving, `original.next` IS the copy of that original. So `copy.random = original.random.next`!

---

## Approach 1: HashMap — O(N) time, O(N) space

```cpp
Node* copyRandomList(Node* head) {
    if (!head) return nullptr;
    
    unordered_map<Node*, Node*> mp;  // original → copy mapping
    
    // Pass 1: Create all copy nodes
    Node* cur = head;
    while (cur) {
        mp[cur] = new Node(cur->val);  // Create copy with same value
        cur = cur->next;
    }
    
    // Pass 2: Set next and random pointers using the map
    cur = head;
    while (cur) {
        mp[cur]->next = mp[cur->next];      // copy.next = copy of original.next
        mp[cur]->random = mp[cur->random];  // copy.random = copy of original.random
        cur = cur->next;
    }
    
    return mp[head];  // Return copy of head
}
```

---

## Approach 2: Interweave — O(N) time, O(1) space

```cpp
Node* copyRandomList(Node* head) {
    if (!head) return nullptr;
    
    // PASS 1: Create copies interleaved with originals
    // A → A' → B → B' → C → C' → ...
    Node* cur = head;
    while (cur) {
        Node* copy = new Node(cur->val);  // Create copy node
        copy->next = cur->next;           // Copy points to original's next
        cur->next = copy;                 // Original points to its copy
        cur = copy->next;                 // Jump to next original
    }
    
    // PASS 2: Set random pointers for copies
    cur = head;
    while (cur) {
        if (cur->random) {
            // cur->next is the copy of cur
            // cur->random->next is the copy of cur->random
            cur->next->random = cur->random->next;
        }
        cur = cur->next->next;  // Jump to next original (skip copy)
    }
    
    // PASS 3: Separate the interleaved list into original + copy
    Node dummy(0);
    Node* tail = &dummy;  // Build the copy list
    cur = head;
    while (cur) {
        tail->next = cur->next;       // Append copy to result
        tail = tail->next;
        cur->next = cur->next->next;  // Restore original's next
        cur = cur->next;              // Move to next original
    }
    
    return dummy.next;
}
```

---

## Dry Run — Interweave Visual

```
Original: [7] → [13] → [11] → NULL
           │      │       │
          NULL   [7]    [11]   (random)

┌─────────────────────────────────────────────────────────────┐
│ Pass 1 (Interweave):                                         │
│   [7]→[7']→[13]→[13']→[11]→[11']→NULL                      │
│                                                              │
│ Pass 2 (Set random):                                         │
│   [7].random = NULL → [7'].random = NULL                    │
│   [13].random = [7] → [13'].random = [7].next = [7']        │
│   [11].random = [11] → [11'].random = [11].next = [11']     │
│                                                              │
│ Pass 3 (Separate):                                           │
│   Original: [7] → [13] → [11] → NULL (restored)             │
│   Copy:     [7'] → [13'] → [11'] → NULL                     │
│             with correct random pointers ✓                   │
└─────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| HashMap | O(N) | O(N) | Map stores N entries |
| Interweave | O(N) | O(1) | No extra data structures (only new nodes) |

---

## Similar Problems
- [Clone Graph (LC #133)](https://leetcode.com/problems/clone-graph/) — same concept for graphs
- [Clone Binary Tree with Random Pointer (LC #1485)](https://leetcode.com/problems/clone-binary-tree-with-random-pointer/)

## Related Patterns
- [Hashing](../../Patterns/05_Hashing.md)
