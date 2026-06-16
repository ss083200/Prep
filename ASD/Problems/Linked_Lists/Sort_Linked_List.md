# Sort List — LC #148

**Pattern:** Merge Sort / Divide & Conquer  
**Difficulty:** Medium  
**Companies:** Amazon, Meta, Microsoft, Google  
**Link:** [LeetCode #148](https://leetcode.com/problems/sort-list/)

---

## Problem Statement

Given the `head` of a linked list, return the list after sorting it in **ascending order**.

### Examples

**Example 1:**
```
Input:  head = [4,2,1,3]
Output: [1,2,3,4]
```

**Example 2:**
```
Input:  head = [-1,5,3,4,0]
Output: [-1,0,3,4,5]
```

**Example 3:**
```
Input:  head = []
Output: []
```

### Constraints
- Number of nodes in range `[0, 5 * 10^4]`
- `-10^5 <= Node.val <= 10^5`

**Follow up:** Can you sort the linked list in O(n log n) time and O(1) memory (i.e. constant space)?

---

## Intuition

> **🔑 Hook: "Merge Sort is MADE for linked lists — splitting at middle is free (no shifting), merging is pointer manipulation"**

Why merge sort?
- **QuickSort** needs random access (bad for lists)
- **Merge Sort** only needs sequential access + merge — perfect for linked lists!
- Splitting at the middle: just use fast/slow pointers
- Merging two sorted halves: standard two-pointer merge

```
╔═══════════════════════════════════════════════════════════════╗
║  MERGE SORT ON LINKED LIST                                    ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  [4] → [2] → [1] → [3]                                     ║
║                                                               ║
║  Split (find middle):                                        ║
║  [4] → [2]    |    [1] → [3]                                ║
║                                                               ║
║  Recurse:                                                    ║
║  [4] | [2]         [1] | [3]                                 ║
║                                                               ║
║  Base case (single nodes) → merge back up:                   ║
║  merge([4],[2]) = [2]→[4]                                    ║
║  merge([1],[3]) = [1]→[3]                                    ║
║                                                               ║
║  Final merge:                                                 ║
║  merge([2]→[4], [1]→[3]) = [1]→[2]→[3]→[4]                 ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

### Why `fast = head->next` (not `fast = head`) for splitting?

For a 2-node list `[A]→[B]`, if `fast = head`, then after one step `slow=[B], fast=NULL`. We'd try to split at [B] which gives empty first half. Using `fast = head->next` ensures `slow` stays at [A], giving a clean split.

---

## Optimal — O(N log N) time, O(log N) space (recursion stack)

```cpp
class Solution {
public:
    ListNode* sortList(ListNode* head) {
        // Base case: 0 or 1 nodes are already sorted
        if (!head || !head->next) return head;
        
        // SPLIT: Find middle and cut
        ListNode* slow = head;
        ListNode* fast = head->next;  // Start fast one ahead for clean split
        while (fast && fast->next) {
            slow = slow->next;
            fast = fast->next->next;
        }
        ListNode* mid = slow->next;   // Start of second half
        slow->next = nullptr;         // Cut the list in two
        
        // RECURSE: Sort both halves
        ListNode* left = sortList(head);
        ListNode* right = sortList(mid);
        
        // MERGE: Combine sorted halves
        return merge(left, right);
    }
    
private:
    ListNode* merge(ListNode* l1, ListNode* l2) {
        ListNode dummy(0);
        ListNode* tail = &dummy;
        
        while (l1 && l2) {
            if (l1->val <= l2->val) {
                tail->next = l1;      // Take from left
                l1 = l1->next;
            } else {
                tail->next = l2;      // Take from right
                l2 = l2->next;
            }
            tail = tail->next;
        }
        
        tail->next = l1 ? l1 : l2;    // Attach remainder
        return dummy.next;
    }
};
```

---

## Dry Run — Visual

```
Input: [4] → [2] → [1] → [3]

┌───────────────────────────────────────────────────────────┐
│ Level 1: sortList([4,2,1,3])                                │
│   Split at middle: [4,2] and [1,3]                          │
│                                                              │
│ Level 2a: sortList([4,2])                                    │
│   Split: [4] and [2]                                         │
│   Both single nodes (base case)                              │
│   merge([4],[2]):                                            │
│     2 < 4 → take [2], then attach [4]                       │
│     Result: [2] → [4]                                       │
│                                                              │
│ Level 2b: sortList([1,3])                                    │
│   Split: [1] and [3]                                         │
│   merge([1],[3]):                                            │
│     1 < 3 → take [1], then attach [3]                       │
│     Result: [1] → [3]                                       │
│                                                              │
│ Level 1: merge([2,4], [1,3]):                                │
│   1 < 2 → take [1]                                          │
│   2 < 3 → take [2]                                          │
│   3 < 4 → take [3]                                          │
│   attach [4]                                                 │
│   Result: [1] → [2] → [3] → [4] ✓                         │
└───────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Recursive Merge Sort | O(N log N) | O(log N) | Recursion depth |
| Bottom-up Merge Sort | O(N log N) | O(1) | Iterative, but complex |

---

## Similar Problems
- [Merge Two Sorted Lists (LC #21)](https://leetcode.com/problems/merge-two-sorted-lists/) — the merge step
- [Sort Colors (LC #75)](https://leetcode.com/problems/sort-colors/)
- [Insertion Sort List (LC #147)](https://leetcode.com/problems/insertion-sort-list/)

## Related Patterns
- [Merge Sort](../../Patterns/16_Merge_Sort.md)
- [Fast & Slow Pointers](../../Patterns/04_Fast_Slow_Pointers.md)
