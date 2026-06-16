# Merge Two Sorted Lists — LC #21

**Pattern:** Two Pointers / Linked List Basics  
**Difficulty:** Easy  
**Companies:** Amazon, Microsoft, Google, Meta, Apple  
**Link:** [LeetCode #21](https://leetcode.com/problems/merge-two-sorted-lists/)

---

## Problem Statement

You are given the heads of two sorted linked lists `list1` and `list2`.

Merge the two lists into one **sorted** list. The list should be made by splicing together the nodes of the first two lists.

Return the head of the merged linked list.

### Examples

**Example 1:**
```
Input:  list1 = [1,2,4], list2 = [1,3,4]
Output: [1,1,2,3,4,4]
```

```
  list1:  [1] → [2] → [4]
  list2:  [1] → [3] → [4]
  merged: [1] → [1] → [2] → [3] → [4] → [4]
```

**Example 2:**
```
Input:  list1 = [], list2 = []
Output: []
```

**Example 3:**
```
Input:  list1 = [], list2 = [0]
Output: [0]
```

### Constraints
- The number of nodes in both lists is in the range `[0, 50]`.
- `-100 <= Node.val <= 100`
- Both `list1` and `list2` are sorted in **non-decreasing** order.

---

## Intuition

> **🔑 Hook: "Zipper merge — always pick the smaller card, dummy node avoids edge cases"**

Think of it like merging two sorted piles of playing cards into one sorted pile:
- Look at the top card of each pile
- Take the smaller one and put it in the output pile
- Repeat until one pile is empty, then dump the rest

The **dummy node** trick eliminates the "which list has the smaller head?" edge case — you don't need to figure out the merged head separately.

```
╔═══════════════════════════════════════════════════════════════╗
║  THE ZIPPER MERGE                                             ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  list1:   [1] → [2] → [4] → NULL                            ║
║            ↑l1                                                ║
║                                                               ║
║  list2:   [1] → [3] → [4] → NULL                            ║
║            ↑l2                                                ║
║                                                               ║
║  merged:  [dummy] →                                           ║
║                ↑tail                                          ║
║                                                               ║
║  Compare l1.val (1) vs l2.val (1): l1 ≤ l2, take l1         ║
║                                                               ║
║  [dummy] → [1] →                                             ║
║                ↑tail                                          ║
║  list1: [2] → [4]     list2: [1] → [3] → [4]               ║
║          ↑l1                   ↑l2                            ║
║                                                               ║
║  Compare 2 vs 1: take l2                                      ║
║  [dummy] → [1] → [1] →                                      ║
║                       ↑tail                                   ║
║                                                               ║
║  Compare 2 vs 3: take l1                                      ║
║  [dummy] → [1] → [1] → [2] →                                ║
║                              ↑tail                            ║
║                                                               ║
║  Continue... until one list is exhausted                       ║
║  Attach remainder of the other list.                          ║
║                                                               ║
║  Final: [dummy] → [1] → [1] → [2] → [3] → [4] → [4]       ║
║         Return dummy.next = [1]                               ║
╚═══════════════════════════════════════════════════════════════╝
```

### Why use a dummy node?

Without it, you'd need special logic to determine the head:
```cpp
// WITHOUT dummy — ugly edge case handling
if (!l1) return l2;
if (!l2) return l1;
ListNode* head;
if (l1->val <= l2->val) { head = l1; l1 = l1->next; }
else { head = l2; l2 = l2->next; }
// then start the main loop...
```

With a dummy node, the loop handles everything uniformly. The real head is simply `dummy.next`.

---

## Iterative — O(N+M) time, O(1) space

```cpp
ListNode* mergeTwoLists(ListNode* list1, ListNode* list2) {
    ListNode dummy(0);          // Dummy node — avoids null-head edge cases
    ListNode* tail = &dummy;    // Tail pointer builds the merged list
    
    // Compare heads of both lists, attach smaller one
    while (list1 && list2) {
        if (list1->val <= list2->val) {
            tail->next = list1;     // Attach list1's node
            list1 = list1->next;    // Advance list1
        } else {
            tail->next = list2;     // Attach list2's node
            list2 = list2->next;    // Advance list2
        }
        tail = tail->next;          // Move tail forward
    }
    
    // One list is exhausted — attach the remainder of the other
    // (it's already sorted, so no further merging needed)
    tail->next = list1 ? list1 : list2;
    
    return dummy.next;  // Skip dummy, return actual merged head
}
```

---

## Recursive — O(N+M) time, O(N+M) space (call stack)

```cpp
ListNode* mergeTwoLists(ListNode* list1, ListNode* list2) {
    // Base cases: if one list is empty, the other is the answer
    if (!list1) return list2;
    if (!list2) return list1;
    
    // Pick the smaller head, then recursively merge the rest
    if (list1->val <= list2->val) {
        list1->next = mergeTwoLists(list1->next, list2);  // list1 is head, merge rest
        return list1;
    } else {
        list2->next = mergeTwoLists(list1, list2->next);  // list2 is head, merge rest
        return list2;
    }
}
```

---

## Dry Run — Iterative (Visual)

```
Input: list1 = [1,2,4], list2 = [1,3,4]

┌────────────────────────────────────────────────────────────┐
│ Initial:                                                    │
│   l1 = [1]→[2]→[4]→NULL                                   │
│   l2 = [1]→[3]→[4]→NULL                                   │
│   dummy→NULL, tail=dummy                                    │
│                                                             │
│ Step 1: l1.val(1) ≤ l2.val(1) → take l1                   │
│   dummy→[1], tail=[1], l1=[2]→[4]                          │
│                                                             │
│ Step 2: l1.val(2) > l2.val(1) → take l2                   │
│   dummy→[1]→[1], tail=[1], l2=[3]→[4]                     │
│                                                             │
│ Step 3: l1.val(2) < l2.val(3) → take l1                   │
│   dummy→[1]→[1]→[2], tail=[2], l1=[4]                     │
│                                                             │
│ Step 4: l1.val(4) > l2.val(3) → take l2                   │
│   dummy→[1]→[1]→[2]→[3], tail=[3], l2=[4]                 │
│                                                             │
│ Step 5: l1.val(4) ≤ l2.val(4) → take l1                   │
│   dummy→[1]→[1]→[2]→[3]→[4], tail=[4], l1=NULL           │
│                                                             │
│ Loop ends (l1==NULL). Attach remainder:                     │
│   tail->next = l2 = [4]                                    │
│                                                             │
│ Final: dummy→[1]→[1]→[2]→[3]→[4]→[4]→NULL                │
│ Return dummy.next = [1] ✓                                  │
└────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Iterative | O(N+M) | O(1) | Only rearranges pointers |
| Recursive | O(N+M) | O(N+M) | Call stack depth |

---

## Similar Problems
- [Merge k Sorted Lists (LC #23)](https://leetcode.com/problems/merge-k-sorted-lists/) — generalized version
- [Sort List (LC #148)](https://leetcode.com/problems/sort-list/) — uses merge sort with this as merge step
- [Merge Sorted Array (LC #88)](https://leetcode.com/problems/merge-sorted-array/) — array version

## Related Patterns
- [Two Pointers](../../Patterns/01_Two_Pointers.md)
- [Merge Intervals](../../Patterns/07_Merge_Intervals.md)
