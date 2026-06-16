# Partition List — LC #86

**Pattern:** Two Pointers / Linked List Rearrangement  
**Difficulty:** Medium  
**Companies:** Microsoft, Amazon  
**Link:** [LeetCode #86](https://leetcode.com/problems/partition-list/)

---

## Problem Statement

Given the `head` of a linked list and a value `x`, partition it such that all nodes **less than** `x` come before nodes **greater than or equal to** `x`.

You should **preserve the original relative order** of the nodes in each of the two partitions.

### Examples

**Example 1:**
```
Input:  head = [1,4,3,2,5,2], x = 3
Output: [1,2,2,4,3,5]
```

```
Original: [1] → [4] → [3] → [2] → [5] → [2]
           <3    ≥3    ≥3    <3    ≥3    <3

Partitioned: [1] → [2] → [2] → [4] → [3] → [5]
             |--- < 3 ---|--- >= 3 ---|
```

**Example 2:**
```
Input:  head = [2,1], x = 2
Output: [1,2]
```

### Constraints
- Number of nodes in range `[0, 200]`
- `-100 <= Node.val <= 100`
- `-200 <= x <= 200`

---

## Intuition

> **🔑 Hook: "Two buckets — toss nodes into 'less' or 'greater-equal', then stitch the buckets"**

Don't rearrange nodes in-place (messy). Instead, build **two separate chains** as you scan:
- **Less chain:** all nodes with `val < x`
- **Greater-or-equal chain:** all nodes with `val >= x`

Then connect the tail of 'less' to the head of 'greater'. Done!

```
╔════════════════════════════════════════════════════════════╗
║  THE TWO-BUCKET TECHNIQUE                                  ║
╠════════════════════════════════════════════════════════════╣
║                                                            ║
║  x = 3                                                     ║
║  Scan: [1] [4] [3] [2] [5] [2]                             ║
║         <3  ≥3  ≥3  <3  ≥3  <3                              ║
║                                                            ║
║  Less bucket:     [Ld] → [1] → [2] → [2]                 ║
║  Greater bucket:  [Gd] → [4] → [3] → [5]                 ║
║                                                            ║
║  Stitch: less_tail.next = greater_head                     ║
║          greater_tail.next = NULL                           ║
║                                                            ║
║  Result: [1] → [2] → [2] → [4] → [3] → [5] → NULL      ║
║                                                            ║
╚════════════════════════════════════════════════════════════╝
```

### Critical: Set `greater->next = nullptr`!

The last node in the greater chain might still point to some earlier node (from its original position). If you don't null-terminate it, you get a cycle.

---

## Optimal — O(N) time, O(1) space

```cpp
ListNode* partition(ListNode* head, int x) {
    ListNode lessHead(0), greaterHead(0);   // Dummy heads for two chains
    ListNode* less = &lessHead;             // Tail of "less" chain
    ListNode* greater = &greaterHead;       // Tail of "greater-or-equal" chain
    
    while (head) {
        if (head->val < x) {
            less->next = head;              // Append to less chain
            less = less->next;
        } else {
            greater->next = head;           // Append to greater chain
            greater = greater->next;
        }
        head = head->next;                  // Move to next original node
    }
    
    greater->next = nullptr;                // CRITICAL: null-terminate greater chain
    less->next = greaterHead.next;          // Stitch: less chain → greater chain
    
    return lessHead.next;                   // Skip dummy, return merged result
}
```

---

## Dry Run — Visual

```
Input: [1] → [4] → [3] → [2] → [5] → [2], x = 3

┌────────────────────────────────────────────────────────────┐
│ Processing each node:                                       │
│                                                             │
│ Node [1]: 1 < 3 → less chain                              │
│   less:    [Ld] → [1]                                      │
│   greater: [Gd]                                             │
│                                                             │
│ Node [4]: 4 ≥ 3 → greater chain                           │
│   less:    [Ld] → [1]                                      │
│   greater: [Gd] → [4]                                      │
│                                                             │
│ Node [3]: 3 ≥ 3 → greater chain                           │
│   less:    [Ld] → [1]                                      │
│   greater: [Gd] → [4] → [3]                                │
│                                                             │
│ Node [2]: 2 < 3 → less chain                              │
│   less:    [Ld] → [1] → [2]                                │
│   greater: [Gd] → [4] → [3]                                │
│                                                             │
│ Node [5]: 5 ≥ 3 → greater chain                           │
│   less:    [Ld] → [1] → [2]                                │
│   greater: [Gd] → [4] → [3] → [5]                          │
│                                                             │
│ Node [2]: 2 < 3 → less chain                              │
│   less:    [Ld] → [1] → [2] → [2]                          │
│   greater: [Gd] → [4] → [3] → [5]                          │
│                                                             │
│ Stitch: [2].next = [4], [5].next = NULL                     │
│ Result: [1] → [2] → [2] → [4] → [3] → [5] → NULL ✓      │
└────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Two-bucket | O(N) | O(1) | Re-uses existing nodes, just rearranges pointers |

---

## Similar Problems
- [Odd Even Linked List (LC #328)](https://leetcode.com/problems/odd-even-linked-list/) — split by position
- [Sort Colors (LC #75)](https://leetcode.com/problems/sort-colors/) — array partition

## Related Patterns
- [Two Pointers](../../Patterns/01_Two_Pointers.md)
