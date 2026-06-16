# Reverse Linked List — LC #206

**Pattern:** In-Place Reversal of Linked List  
**Difficulty:** Easy  
**Companies:** Amazon, Microsoft, Meta, Apple, Google  
**Link:** [LeetCode #206](https://leetcode.com/problems/reverse-linked-list/)

---

## Problem Statement

Given the `head` of a singly linked list, reverse the list, and return the reversed list.

### Examples

**Example 1:**
```
Input:  head = [1,2,3,4,5]
Output: [5,4,3,2,1]
```

**Example 2:**
```
Input:  head = [1,2]
Output: [2,1]
```

**Example 3:**
```
Input:  head = []
Output: []
```

### Constraints
- The number of nodes in the list is in the range `[0, 5000]`.
- `-5000 <= Node.val <= 5000`

**Follow up:** A linked list can be reversed either iteratively or recursively. Could you implement both?

---

## Intuition

> **🔑 Hook: "Three-hand juggle — save next, flip arrow, step forward"**

Think of a chain of people holding hands facing right. To reverse the chain, you need each person to:
1. Remember who was next (save the link before breaking it)
2. Turn around and grab the person behind them (flip the arrow)
3. Move the "window" forward

You maintain **three pointers** that slide through the list:

```
BEFORE:
  NULL ← [1] ← [2]    [3] → [4] → [5] → NULL
          ↑prev  ↑curr  ↑next
          (done)  (flip!) (saved)

The "flip" operation: curr->next = prev
Then slide all three pointers one step right.
```

### The Key Insight — Iterative

At any moment, the list is split into two parts:
- **Left part:** already reversed (anchored by `prev`)
- **Right part:** still original (starts at `curr`)

Each iteration moves one node from the right part to the left part.

```
Step-by-step pointer dance:

  Initial:    prev=NULL   curr=1   (next not yet saved)

  ┌─────────────────────────────────────────────────┐
  │  NULL   [1] → [2] → [3] → [4] → [5] → NULL    │
  │   ↑p    ↑c                                      │
  │                                                  │
  │  Step 1: next = curr->next  (save [2])           │
  │          curr->next = prev  (1→NULL)             │
  │          prev = curr        (prev→[1])           │
  │          curr = next        (curr→[2])           │
  │                                                  │
  │  NULL ← [1]   [2] → [3] → [4] → [5] → NULL    │
  │          ↑p    ↑c                                │
  │                                                  │
  │  Step 2: next = [3], 2→1, prev→[2], curr→[3]   │
  │                                                  │
  │  NULL ← [1] ← [2]   [3] → [4] → [5] → NULL    │
  │                ↑p     ↑c                         │
  │                                                  │
  │  ...continue until curr == NULL                  │
  │                                                  │
  │  NULL ← [1] ← [2] ← [3] ← [4] ← [5]   NULL   │
  │                                    ↑p     ↑c    │
  │  Return prev = [5] (new head)                    │
  └─────────────────────────────────────────────────┘
```

### The Key Insight — Recursive

The recursive approach trusts that `reverseList(head->next)` already reversed the sublist from node 2 onwards. After that call, `head->next` is now the **tail** of the reversed sublist. So we just append `head` at the end:

```
reverseList([1]→[2]→[3]→[4]→[5])

  Recurse down to base case [5], return [5] as newHead.
  
  Unwinding at node [4]:
    [4]->next is [5], which is the tail of reversed part
    [5]->next = [4]   (head->next->next = head)
    [4]->next = NULL   (head->next = nullptr)
    
    Result: [5] → [4] → NULL
    
  Unwinding at node [3]:
    [3]->next is [4], which is the tail of [5]→[4]
    [4]->next = [3]
    [3]->next = NULL
    
    Result: [5] → [4] → [3] → NULL
    
  ...until we unwind all the way to [1]
  
  Final: [5] → [4] → [3] → [2] → [1] → NULL
```

---

## Approach 1: Iterative — O(N) time, O(1) space

```cpp
ListNode* reverseList(ListNode* head) {
    ListNode* prev = nullptr;  // Will become the new head
    ListNode* curr = head;     // Current node we're processing
    
    while (curr) {
        ListNode* next = curr->next;  // Save next before we break the link
        curr->next = prev;            // FLIP: point current backward
        prev = curr;                  // Advance prev to current
        curr = next;                  // Advance current to saved next
    }
    
    return prev;  // prev is now at the last node = new head
}
```

---

## Approach 2: Recursive — O(N) time, O(N) space (call stack)

```cpp
ListNode* reverseList(ListNode* head) {
    // Base case: empty list or single node
    if (!head || !head->next) return head;
    
    // Recursively reverse everything after head
    ListNode* newHead = reverseList(head->next);
    
    // head->next is the TAIL of the reversed sublist
    // Make it point back to head
    head->next->next = head;  // The node after head now points TO head
    head->next = nullptr;     // head becomes the new tail → points to NULL
    
    return newHead;  // newHead stays the same through all unwinding
}
```

---

## Dry Run — Iterative (Visual)

```
Input: [1] → [2] → [3] → NULL

┌───────────────────────────────────────────────────────┐
│ Initial State:                                         │
│   prev = NULL                                          │
│   curr = [1] → [2] → [3] → NULL                      │
│                                                        │
│ Iteration 1:                                           │
│   next = [2]                                           │
│   [1].next = NULL  (was [2])                           │
│   prev = [1], curr = [2]                               │
│                                                        │
│   NULL ← [1]    [2] → [3] → NULL                     │
│           ↑p     ↑c                                    │
│                                                        │
│ Iteration 2:                                           │
│   next = [3]                                           │
│   [2].next = [1]  (was [3])                            │
│   prev = [2], curr = [3]                               │
│                                                        │
│   NULL ← [1] ← [2]    [3] → NULL                     │
│                  ↑p     ↑c                             │
│                                                        │
│ Iteration 3:                                           │
│   next = NULL                                          │
│   [3].next = [2]  (was NULL)                           │
│   prev = [3], curr = NULL                              │
│                                                        │
│   NULL ← [1] ← [2] ← [3]    NULL                     │
│                        ↑p      ↑c                      │
│                                                        │
│ Loop ends (curr == NULL). Return prev = [3].           │
│ Result: [3] → [2] → [1] → NULL  ✓                    │
└───────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Iterative | O(N) | O(1) | Single pass, constant extra space |
| Recursive | O(N) | O(N) | Call stack depth = N |

---

## Similar Problems
- [Reverse Linked List II (LC #92)](https://leetcode.com/problems/reverse-linked-list-ii/) — reverse a sublist
- [Reverse Nodes in k-Group (LC #25)](https://leetcode.com/problems/reverse-nodes-in-k-group/)
- [Palindrome Linked List (LC #234)](https://leetcode.com/problems/palindrome-linked-list/)

## Related Patterns
- [In-Place Reversal](../../Patterns/11_In_Place_Reversal.md)
