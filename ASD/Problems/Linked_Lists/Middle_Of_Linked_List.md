# Middle of the Linked List — LC #876

**Pattern:** Fast & Slow Pointers  
**Difficulty:** Easy  
**Companies:** Amazon, Microsoft, Meta, Google  
**Link:** [LeetCode #876](https://leetcode.com/problems/middle-of-the-linked-list/)

---

## Problem Statement

Given the `head` of a singly linked list, return the middle node of the linked list.

If there are two middle nodes, return **the second middle** node.

### Examples

**Example 1:**
```
Input:  head = [1,2,3,4,5]
Output: [3,4,5]
Explanation: The middle node of the list is node 3.
```

```
[1] → [2] → [3] → [4] → [5]
              ↑
           middle
```

**Example 2:**
```
Input:  head = [1,2,3,4,5,6]
Output: [4,5,6]
Explanation: Since the list has two middle nodes (3 and 4), we return the second one.
```

```
[1] → [2] → [3] → [4] → [5] → [6]
                    ↑
              second middle
```

### Constraints
- The number of nodes in the list is in the range `[1, 100]`.
- `1 <= Node.val <= 100`

---

## Intuition

> **🔑 Hook: "Tortoise reaches halfway when hare finishes the race"**

Imagine two runners on a track:
- **Slow** moves 1 step at a time
- **Fast** moves 2 steps at a time

When **fast** reaches the end (or falls off), **slow** is exactly at the middle!

Why? Because slow covers half the distance that fast covers. If fast travels the full length N, slow has traveled N/2 = middle.

```
╔══════════════════════════════════════════════════════╗
║  THE TORTOISE-HARE PRINCIPLE FOR MIDDLE             ║
╠══════════════════════════════════════════════════════╣
║                                                      ║
║  ODD LENGTH (5 nodes):                              ║
║                                                      ║
║  Start:  [1] → [2] → [3] → [4] → [5] → NULL       ║
║           ↑s    ↑f                                   ║
║           ↑s          ↑f                             ║  (not shown, combined below)
║                                                      ║
║  Step 1:  [1] → [2] → [3] → [4] → [5] → NULL      ║
║                  ↑s          ↑f                      ║
║                                                      ║
║  Step 2:  [1] → [2] → [3] → [4] → [5] → NULL      ║
║                         ↑s                ↑f         ║
║                                                      ║
║  fast->next = NULL → STOP                            ║
║  slow = [3] ✓ (middle!)                             ║
║                                                      ║
║ ─────────────────────────────────────────────────── ║
║                                                      ║
║  EVEN LENGTH (6 nodes):                             ║
║                                                      ║
║  Start:  [1] → [2] → [3] → [4] → [5] → [6] → NULL║
║           ↑s    ↑f                                   ║
║                                                      ║
║  Step 1:  [1] → [2] → [3] → [4] → [5] → [6] → NUL║
║                  ↑s          ↑f                      ║
║                                                      ║
║  Step 2:  [1] → [2] → [3] → [4] → [5] → [6] → NUL║
║                         ↑s                ↑f         ║
║                                                      ║
║  Step 3:  [1] → [2] → [3] → [4] → [5] → [6] → NUL║
║                                ↑s                ↑f  ║
║                                                      ║
║  fast = NULL → STOP                                  ║
║  slow = [4] ✓ (second middle!)                      ║
║                                                      ║
╚══════════════════════════════════════════════════════╝
```

### Why `while (fast && fast->next)` ?

- `fast` checks: if fast is NULL, we've gone past the end (even-length case)
- `fast->next` checks: if fast is at last node, we'd overshoot (odd-length case)

Both conditions stop slow at the correct middle.

### Variant: First middle for even-length?

If you want the **first** middle (node 3 instead of 4 for 6 nodes), initialize fast one step ahead:
```
ListNode *slow = head, *fast = head->next;
```

---

## Brute Force — Two Pass — O(N)

Count all nodes in first pass, then advance to `count/2` in second pass.

```cpp
ListNode* middleNode(ListNode* head) {
    // First pass: count nodes
    int count = 0;
    ListNode* curr = head;
    while (curr) {
        count++;
        curr = curr->next;
    }
    
    // Second pass: advance to middle
    curr = head;
    for (int i = 0; i < count / 2; i++) {
        curr = curr->next;
    }
    
    return curr;
}
```

---

## Optimal — Fast & Slow — O(N) time, O(1) space

```cpp
ListNode* middleNode(ListNode* head) {
    ListNode* slow = head;  // Moves 1 step per iteration
    ListNode* fast = head;  // Moves 2 steps per iteration
    
    // When fast reaches end, slow is at middle
    while (fast && fast->next) {
        slow = slow->next;         // Tortoise: 1 step
        fast = fast->next->next;   // Hare: 2 steps
    }
    
    return slow;  // Slow is at the middle (second middle for even-length)
}
```

---

## Dry Run — Visual

```
Input: [1] → [2] → [3] → [4] → [5]

┌─────────────────────────────────────────────────────┐
│ Initial:                                             │
│   [1] → [2] → [3] → [4] → [5] → NULL              │
│    ↑s                                                │
│    ↑f                                                │
│                                                      │
│ After Step 1: (slow+1, fast+2)                      │
│   [1] → [2] → [3] → [4] → [5] → NULL              │
│          ↑s                                          │
│                ↑f                                     │
│                                                      │
│ After Step 2: (slow+1, fast+2)                      │
│   [1] → [2] → [3] → [4] → [5] → NULL              │
│                 ↑s                                    │
│                              ↑f                       │
│                                                      │
│ Check: fast->next == NULL → STOP                    │
│ Return slow = node [3] ✓                            │
└─────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Two-pass count | O(N) | O(1) | Two traversals |
| Fast & Slow | O(N) | O(1) | Single traversal, elegant |

---

## Similar Problems
- [Linked List Cycle (LC #141)](https://leetcode.com/problems/linked-list-cycle/) — same fast/slow pattern
- [Palindrome Linked List (LC #234)](https://leetcode.com/problems/palindrome-linked-list/) — uses middle-finding as a step
- [Delete the Middle Node (LC #2095)](https://leetcode.com/problems/delete-the-middle-node-of-a-linked-list/)

## Related Patterns
- [Fast & Slow Pointers](../../Patterns/04_Fast_Slow_Pointers.md)
