# Remove Nth Node From End of List — LC #19

**Pattern:** Two Pointers (Gap Technique)  
**Difficulty:** Medium  
**Companies:** Amazon, Meta, Microsoft, Google  
**Link:** [LeetCode #19](https://leetcode.com/problems/remove-nth-node-from-end-of-list/)

---

## Problem Statement

Given the `head` of a linked list, remove the `nth` node from the end of the list and return its head.

### Examples

**Example 1:**
```
Input:  head = [1,2,3,4,5], n = 2
Output: [1,2,3,5]
Explanation: Remove the 2nd node from the end (node 4).
```

```
Before: [1] → [2] → [3] → [4] → [5] → NULL
                             ↑
                        2nd from end

After:  [1] → [2] → [3] → [5] → NULL
```

**Example 2:**
```
Input:  head = [1], n = 1
Output: []
```

**Example 3:**
```
Input:  head = [1,2], n = 1
Output: [1]
```

### Constraints
- The number of nodes in the list is `sz`, where `1 <= sz <= 30`.
- `0 <= Node.val <= 100`
- `1 <= n <= sz`

**Follow up:** Could you do this in one pass?

---

## Intuition

> **🔑 Hook: "Create a gap of N between two pointers — when the leader hits the end, the follower is at the target"**

To find the Nth node from the end without knowing the total length: use a **gap** between two pointers.

1. Advance `fast` pointer **n+1** steps ahead of `slow`
2. Move both at the same speed
3. When `fast` hits NULL, `slow` is at the node **before** the target (so we can delete it)

Why n+1? Because we need `slow` to stop **one node before** the target to perform the deletion (`slow->next = slow->next->next`).

```
╔═══════════════════════════════════════════════════════════════╗
║  THE GAP TECHNIQUE                                            ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  Goal: Remove 2nd from end in [1,2,3,4,5]                    ║
║                                                               ║
║  Step 1: Create gap of n+1 = 3 between fast and slow         ║
║                                                               ║
║  [D] → [1] → [2] → [3] → [4] → [5] → NULL                 ║
║   ↑s                ↑f                                        ║
║   |←── 3 nodes ──→|                                          ║
║                                                               ║
║  Step 2: Move together until fast hits NULL                   ║
║                                                               ║
║  [D] → [1] → [2] → [3] → [4] → [5] → NULL                 ║
║                      ↑s                       ↑f              ║
║                                                               ║
║  Step 3: slow.next = slow.next.next (skip node [4])          ║
║                                                               ║
║  [D] → [1] → [2] → [3] ──→ [5] → NULL                      ║
║                      ↑s                                       ║
║                                                               ║
║  (D = dummy node to handle edge case of removing head)        ║
╚═══════════════════════════════════════════════════════════════╝
```

### Why use a dummy node?

If we need to remove the **head** itself (e.g., `[1], n=1`), there's no node before it. The dummy node provides a uniform predecessor so `slow->next = slow->next->next` always works.

---

## Two-Pass (Simple) — O(N) time, O(1) space

```cpp
ListNode* removeNthFromEnd(ListNode* head, int n) {
    // First pass: count total nodes
    int len = 0;
    ListNode* curr = head;
    while (curr) { len++; curr = curr->next; }
    
    // The node to remove is at position (len - n) from front (0-indexed)
    // We need to reach position (len - n - 1) to delete it
    if (len == n) return head->next;  // Remove head
    
    curr = head;
    for (int i = 0; i < len - n - 1; i++) curr = curr->next;
    curr->next = curr->next->next;  // Skip the target node
    
    return head;
}
```

---

## Optimal — One-Pass Gap Technique — O(N) time, O(1) space

```cpp
ListNode* removeNthFromEnd(ListNode* head, int n) {
    ListNode dummy(0, head);         // Dummy before head (handles removing head)
    ListNode* fast = &dummy;         // Fast pointer starts at dummy
    ListNode* slow = &dummy;         // Slow pointer starts at dummy
    
    // Advance fast n+1 steps ahead to create the gap
    for (int i = 0; i <= n; i++) {
        fast = fast->next;           // Fast is now n+1 ahead of slow
    }
    
    // Move both until fast reaches NULL
    while (fast) {
        slow = slow->next;           // Slow advances
        fast = fast->next;           // Fast advances (maintains gap)
    }
    
    // slow is now pointing to the node BEFORE the target
    slow->next = slow->next->next;   // Delete the nth-from-end node
    
    return dummy.next;               // Return actual head (might have changed)
}
```

---

## Dry Run — Visual

```
Input: [1] → [2] → [3] → [4] → [5], n = 2

┌────────────────────────────────────────────────────────────┐
│ Setup: Add dummy node                                       │
│   [D] → [1] → [2] → [3] → [4] → [5] → NULL               │
│    ↑s                                                       │
│    ↑f                                                       │
│                                                             │
│ Create gap (advance fast n+1=3 steps):                      │
│   i=0: fast = [1]                                           │
│   i=1: fast = [2]                                           │
│   i=2: fast = [3]                                           │
│                                                             │
│   [D] → [1] → [2] → [3] → [4] → [5] → NULL               │
│    ↑s                ↑f                                      │
│                                                             │
│ Move together until fast=NULL:                              │
│   Step 1: slow=[1], fast=[4]                                │
│   Step 2: slow=[2], fast=[5]                                │
│   Step 3: slow=[3], fast=NULL → STOP                        │
│                                                             │
│   [D] → [1] → [2] → [3] → [4] → [5] → NULL               │
│                        ↑s                       ↑f=NULL      │
│                                                             │
│ Delete: slow->next = slow->next->next                       │
│   [3]->next was [4], now points to [5]                      │
│                                                             │
│ Result: [D] → [1] → [2] → [3] → [5] → NULL                │
│ Return dummy.next = [1] → [2] → [3] → [5] ✓              │
└────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Two-pass | O(N) | O(1) | Count first, then traverse |
| One-pass gap | O(N) | O(1) | Single traversal with gap |

---

## Similar Problems
- [Remove Linked List Elements (LC #203)](https://leetcode.com/problems/remove-linked-list-elements/)
- [Delete the Middle Node (LC #2095)](https://leetcode.com/problems/delete-the-middle-node-of-a-linked-list/)
- [Swapping Nodes in a Linked List (LC #1721)](https://leetcode.com/problems/swapping-nodes-in-a-linked-list/)

## Related Patterns
- [Two Pointers](../../Patterns/01_Two_Pointers.md)
