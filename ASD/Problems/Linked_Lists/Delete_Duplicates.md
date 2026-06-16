# Remove Duplicates from Sorted List — LC #83

**Pattern:** Linked List Traversal  
**Difficulty:** Easy  
**Companies:** Amazon, Microsoft, Meta  
**Link:** [LeetCode #83](https://leetcode.com/problems/remove-duplicates-from-sorted-list/)

---

## Problem Statement

Given the `head` of a sorted linked list, delete all duplicates such that each element appears only once. Return the linked list **sorted** as well.

### Examples

**Example 1:**
```
Input:  head = [1,1,2]
Output: [1,2]
```

```
Before: [1] → [1] → [2] → NULL
After:  [1] → [2] → NULL
```

**Example 2:**
```
Input:  head = [1,1,2,3,3]
Output: [1,2,3]
```

```
Before: [1] → [1] → [2] → [3] → [3] → NULL
After:  [1] → [2] → [3] → NULL
```

### Constraints
- Number of nodes in range `[0, 300]`
- `-100 <= Node.val <= 100`
- The list is guaranteed to be sorted in ascending order.

---

## Intuition

> **🔑 Hook: "Same as me? Skip. Different? Keep and move on."**

Since the list is **sorted**, duplicates are always adjacent. We just walk through:
- If `current.val == current.next.val` → skip the next node (bypass it)
- Otherwise → move to next node

The key subtlety: when we find a duplicate, we **don't advance** `curr`. Why? Because after skipping one duplicate, there might be MORE duplicates right after (e.g., three consecutive 1s).

```
╔═══════════════════════════════════════════════════════════╗
║  SKIP OR ADVANCE DECISION                                 ║
╠═══════════════════════════════════════════════════════════╣
║                                                           ║
║  [1] → [1] → [1] → [2] → [3] → [3] → NULL              ║
║   ↑curr                                                   ║
║                                                           ║
║  curr.val == curr.next.val (1==1)?                        ║
║  YES → skip: curr.next = curr.next.next                   ║
║                                                           ║
║  [1] → [1] → [2] → [3] → [3] → NULL                    ║
║   ↑curr  (still don't advance! check again)               ║
║                                                           ║
║  curr.val == curr.next.val (1==1)?                        ║
║  YES → skip again: curr.next = curr.next.next             ║
║                                                           ║
║  [1] → [2] → [3] → [3] → NULL                           ║
║   ↑curr                                                   ║
║                                                           ║
║  curr.val == curr.next.val (1==2)?                        ║
║  NO → advance: curr = curr.next                           ║
║                                                           ║
║  [1] → [2] → [3] → [3] → NULL                           ║
║          ↑curr                                            ║
║                                                           ║
║  ...continue until end                                    ║
╚═══════════════════════════════════════════════════════════╝
```

---

## Optimal — O(N) time, O(1) space

```cpp
ListNode* deleteDuplicates(ListNode* head) {
    ListNode* curr = head;
    
    while (curr && curr->next) {
        if (curr->val == curr->next->val) {
            // Duplicate found — skip the next node
            curr->next = curr->next->next;  // Bypass duplicate
            // DON'T advance curr — there may be more duplicates
        } else {
            // Different value — safe to move forward
            curr = curr->next;
        }
    }
    
    return head;  // Head never changes (first occurrence always kept)
}
```

---

## Dry Run — Visual

```
Input: [1] → [1] → [2] → [3] → [3] → NULL

┌───────────────────────────────────────────────────────┐
│ Step 1: curr=[1], curr.next=[1], 1==1 → SKIP          │
│   [1] → [2] → [3] → [3] → NULL                      │
│    ↑curr                                              │
│                                                       │
│ Step 2: curr=[1], curr.next=[2], 1≠2 → ADVANCE       │
│   [1] → [2] → [3] → [3] → NULL                      │
│          ↑curr                                        │
│                                                       │
│ Step 3: curr=[2], curr.next=[3], 2≠3 → ADVANCE       │
│   [1] → [2] → [3] → [3] → NULL                      │
│                 ↑curr                                  │
│                                                       │
│ Step 4: curr=[3], curr.next=[3], 3==3 → SKIP          │
│   [1] → [2] → [3] → NULL                            │
│                 ↑curr                                  │
│                                                       │
│ Step 5: curr=[3], curr.next=NULL → STOP               │
│                                                       │
│ Result: [1] → [2] → [3] → NULL ✓                    │
└───────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Iterative | O(N) | O(1) | Single pass, in-place |

---

## Similar Problems
- [Remove Duplicates from Sorted List II (LC #82)](https://leetcode.com/problems/remove-duplicates-from-sorted-list-ii/) — remove ALL nodes with duplicates
- [Remove Duplicates from Sorted Array (LC #26)](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)

## Related Patterns
- [Two Pointers](../../Patterns/01_Two_Pointers.md)
