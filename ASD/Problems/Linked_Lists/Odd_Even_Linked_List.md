# Odd Even Linked List — LC #328

**Pattern:** Pointer Rearrangement  
**Difficulty:** Medium  
**Companies:** Amazon, Microsoft, Meta  
**Link:** [LeetCode #328](https://leetcode.com/problems/odd-even-linked-list/)

---

## Problem Statement

Given the `head` of a singly linked list, group all the nodes with **odd indices** together followed by the nodes with **even indices**, and return the reordered list.

The first node is considered **odd**, and the second node is **even**, and so on.

Note that the relative order inside both the even and odd groups should remain as it was in the input.

You must solve the problem in O(1) extra space complexity and O(n) time complexity.

### Examples

**Example 1:**
```
Input:  head = [1,2,3,4,5]
Output: [1,3,5,2,4]
```

```
Before: [1] → [2] → [3] → [4] → [5]
         odd  even  odd  even  odd

After:  [1] → [3] → [5] → [2] → [4]
        |--- odds ---|--- evens ---|
```

**Example 2:**
```
Input:  head = [2,1,3,5,6,4,7]
Output: [2,3,6,7,1,5,4]
```

### Constraints
- Number of nodes in range `[0, 10^4]`
- `-10^6 <= Node.val <= 10^6`

---

## Intuition

> **🔑 Hook: "Weave two chains — odds leapfrog evens, then stitch them together"**

Imagine splitting the list into two separate chains while traversing:
- **Odd chain:** nodes at positions 1, 3, 5, ...
- **Even chain:** nodes at positions 2, 4, 6, ...

Then attach the even chain after the odd chain.

The trick: maintain two pointers (`odd` and `even`) that leapfrog over each other. Each pointer skips one node at a time to grab the next node of its own parity.

```
╔═══════════════════════════════════════════════════════════════╗
║  THE LEAPFROG TECHNIQUE                                      ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  Initial:                                                     ║
║  [1] → [2] → [3] → [4] → [5] → NULL                        ║
║   ↑odd  ↑even                                                 ║
║         ↑evenHead (save this!)                                ║
║                                                               ║
║  Step 1: odd leapfrogs → odd.next = even.next                 ║
║  [1] ───────→ [3] → [4] → [5]   [2] (dangling for now)    ║
║                ↑odd                                            ║
║                                                               ║
║  Step 2: even leapfrogs → even.next = odd.next                ║
║  [2] ───────→ [4] → [5]          [1]→[3] (odd chain)       ║
║                ↑even                                           ║
║                                                               ║
║  Continue until even or even.next is NULL...                  ║
║                                                               ║
║  Final: Stitch odd chain to even chain                        ║
║  [1] → [3] → [5] → [2] → [4] → NULL                        ║
║  |--- odd chain ---| |-- even chain --|                       ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

### Why save `evenHead`?

Once we separate the chains, we lose the connection. We need `evenHead` to attach the even chain after the last odd node.

---

## Optimal — O(N) time, O(1) space

```cpp
ListNode* oddEvenList(ListNode* head) {
    if (!head) return nullptr;
    
    ListNode* odd = head;            // Pointer to current end of odd chain
    ListNode* even = head->next;     // Pointer to current end of even chain
    ListNode* evenHead = even;       // Save head of even chain for final stitch
    
    // Leapfrog: each pointer grabs the node after the other pointer
    while (even && even->next) {
        odd->next = even->next;      // Odd grabs next odd-indexed node
        odd = odd->next;             // Advance odd pointer
        even->next = odd->next;      // Even grabs next even-indexed node
        even = even->next;           // Advance even pointer
    }
    
    odd->next = evenHead;            // Stitch: attach even chain after odd chain
    return head;                     // Head unchanged (first node is odd)
}
```

---

## Dry Run — Visual

```
Input: [1] → [2] → [3] → [4] → [5] → NULL

┌───────────────────────────────────────────────────────────┐
│ Initial:                                                   │
│   odd = [1], even = [2], evenHead = [2]                    │
│                                                            │
│ Iteration 1:                                               │
│   odd.next = even.next = [3]                               │
│   odd = [3]                                                │
│   even.next = odd.next = [4]                               │
│   even = [4]                                               │
│                                                            │
│   Odd chain:  [1] → [3] → [5]...                          │
│   Even chain: [2] → [4] → [5]...                          │
│                                                            │
│ Iteration 2:                                               │
│   odd.next = even.next = [5]                               │
│   odd = [5]                                                │
│   even.next = odd.next = NULL                              │
│   even = NULL                                              │
│                                                            │
│   Odd chain:  [1] → [3] → [5]                             │
│   Even chain: [2] → [4] → NULL                            │
│                                                            │
│ Loop ends (even == NULL)                                   │
│                                                            │
│ Stitch: odd.next = evenHead                                │
│   [1] → [3] → [5] → [2] → [4] → NULL                     │
│                                                            │
│ Return head = [1] ✓                                       │
└───────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Leapfrog | O(N) | O(1) | Single pass, in-place rearrangement |

---

## Similar Problems
- [Partition List (LC #86)](https://leetcode.com/problems/partition-list/) — split by value
- [Sort List (LC #148)](https://leetcode.com/problems/sort-list/)
- [Split Linked List in Parts (LC #725)](https://leetcode.com/problems/split-linked-list-in-parts/)

## Related Patterns
- [In-Place Reversal](../../Patterns/11_In_Place_Reversal.md)
