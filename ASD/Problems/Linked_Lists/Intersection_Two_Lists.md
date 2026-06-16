# Intersection of Two Linked Lists — LC #160

**Pattern:** Two Pointers  
**Difficulty:** Easy  
**Companies:** Amazon, Microsoft, Meta, Google  
**Link:** [LeetCode #160](https://leetcode.com/problems/intersection-of-two-linked-lists/)

---

## Problem Statement

Given the heads of two singly linked-lists `headA` and `headB`, return the node at which the two lists intersect. If the two linked lists have no intersection at all, return `null`.

The linked lists must retain their original structure after the function returns.

### Examples

**Example 1:**
```
Input:  listA = [4,1,8,4,5], listB = [5,6,1,8,4,5], intersectVal = 8
Output: Reference of the node with value = 8
```

```
       [4] → [1] ↘
                    [8] → [4] → [5] → NULL
  [5] → [6] → [1] ↗
```

**Example 2:**
```
Input:  listA = [2,6,4], listB = [1,5], intersectVal = 0
Output: null (no intersection)
```

### Constraints
- `1 <= m, n <= 3 * 10^4`
- `1 <= Node.val <= 10^5`
- The lists are guaranteed not to have cycles.

**Follow up:** Could you write a solution that runs in O(m + n) time and use only O(1) memory?

---

## Intuition

> **🔑 Hook: "Two runners swap tracks — the length difference cancels out, and they meet at the junction"**

The challenge: list A and list B have **different lengths** before the intersection. If we just walk both from their heads, they'll be misaligned.

**The brilliant trick:** When pointer A reaches the end of list A, redirect it to the **head of list B** (and vice versa). After one swap, both pointers have traveled the same total distance, so they're aligned!

```
╔═══════════════════════════════════════════════════════════════╗
║  WHY THE TRACK-SWAP WORKS                                     ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  List A:  a1 → a2 → [C1] → [C2] → [C3] → NULL              ║
║           |── a ──|  |───── c ─────|                          ║
║                                                               ║
║  List B:  b1 → b2 → b3 → [C1] → [C2] → [C3] → NULL        ║
║           |──── b ───|    |───── c ─────|                     ║
║                                                               ║
║  Pointer A travels: a + c + b  (A's path, then B's prefix)  ║
║  Pointer B travels: b + c + a  (B's path, then A's prefix)  ║
║                                                               ║
║  a + c + b  ==  b + c + a   (addition is commutative!)       ║
║                                                               ║
║  After the swap, both arrive at the intersection              ║
║  simultaneously!                                              ║
║                                                               ║
║ ──────────────────────────────────────────────────────────── ║
║                                                               ║
║  NO INTERSECTION case:                                        ║
║  Both travel a + b + 0 = b + a + 0                           ║
║  They both reach NULL at the same time → return NULL          ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

### Visual: The Two-Track Swap

```
  Pointer A's journey:         Pointer B's journey:
  ─────────────────────        ─────────────────────
  a1 → a2 → C1 → C2 →        b1 → b2 → b3 → C1 →
  C3 → NULL →                  C2 → C3 → NULL →
  (switch to headB)             (switch to headA)
  b1 → b2 → b3 → [C1]  ←     a1 → a2 → [C1]  ←  MEET HERE!
          ↑                           ↑
     Both arrive at C1 on the same step!
```

---

## Brute Force — HashSet — O(N+M) time, O(N) space

```cpp
ListNode* getIntersectionNode(ListNode* headA, ListNode* headB) {
    unordered_set<ListNode*> visited;
    
    // Store all nodes of list A
    while (headA) {
        visited.insert(headA);
        headA = headA->next;
    }
    
    // Find first node of list B that's in the set
    while (headB) {
        if (visited.count(headB)) return headB;  // Intersection!
        headB = headB->next;
    }
    
    return nullptr;  // No intersection
}
```

---

## Optimal — Two-Pointer Track Swap — O(N+M) time, O(1) space

```cpp
ListNode* getIntersectionNode(ListNode* headA, ListNode* headB) {
    ListNode* a = headA;  // Pointer for list A
    ListNode* b = headB;  // Pointer for list B
    
    // When a reaches NULL, redirect to headB (and vice versa)
    // They'll meet at intersection or both reach NULL together
    while (a != b) {
        a = a ? a->next : headB;  // End of A? Jump to B's head
        b = b ? b->next : headA;  // End of B? Jump to A's head
    }
    
    return a;  // Either the intersection node, or NULL
}
```

**Why this terminates:** Each pointer makes at most 2 passes (one full traversal of each list). If no intersection, both hit NULL on the same step.

---

## Dry Run — Visual

```
Input:
  A: [4] → [1] → [8] → [4] → [5] → NULL    (len=5)
  B: [5] → [6] → [1] → [8] → [4] → [5] → NULL  (len=6)
  Intersection at node [8]

┌────────────────────────────────────────────────────────────┐
│ Step 1: a=[4], b=[5]  → a≠b                               │
│ Step 2: a=[1], b=[6]  → a≠b                               │
│ Step 3: a=[8], b=[1]  → a≠b                               │
│ Step 4: a=[4], b=[8]  → a≠b                               │
│ Step 5: a=[5], b=[4]  → a≠b                               │
│ Step 6: a=NULL→headB=[5], b=[5] → a≠b                     │
│ Step 7: a=[6], b=NULL→headA=[4]  → a≠b                    │
│ Step 8: a=[1], b=[1]  → a≠b (different nodes!)            │
│ Step 9: a=[8], b=[8]  → a==b ✓ FOUND!                    │
│                                                             │
│ Return node [8] — the intersection point.                  │
│                                                             │
│ Verification:                                               │
│   Pointer A traveled: 4→1→8→4→5→NULL→5→6→1→[8] = 9 steps │
│   Pointer B traveled: 5→6→1→8→4→5→NULL→4→1→[8] = 9 steps │
│   Both traveled exactly 9 steps ✓                          │
└────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| HashSet | O(N+M) | O(N) | Store one list in set |
| Two-Pointer Swap | O(N+M) | O(1) | At most 2 traversals each |

---

## Similar Problems
- [Linked List Cycle II (LC #142)](https://leetcode.com/problems/linked-list-cycle-ii/) — finding a meeting point
- [Minimum Index Sum of Two Lists (LC #599)](https://leetcode.com/problems/minimum-index-sum-of-two-lists/)

## Related Patterns
- [Two Pointers](../../Patterns/01_Two_Pointers.md)
