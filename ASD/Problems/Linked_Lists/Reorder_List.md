# Reorder List — LC #143

**Pattern:** Fast & Slow Pointers + In-Place Reversal + Merge  
**Difficulty:** Medium  
**Companies:** Amazon, Meta, Microsoft, Google  
**Link:** [LeetCode #143](https://leetcode.com/problems/reorder-list/)

---

## Problem Statement

You are given the head of a singly linked-list:
```
L0 → L1 → ... → Ln-1 → Ln
```

Reorder the list to be on the following form:
```
L0 → Ln → L1 → Ln-1 → L2 → Ln-2 → ...
```

You may not modify the values in the list's nodes. Only nodes themselves may be changed.

### Examples

**Example 1:**
```
Input:  head = [1,2,3,4]
Output: [1,4,2,3]
```

```
Before: [1] → [2] → [3] → [4]
After:  [1] → [4] → [2] → [3]
```

**Example 2:**
```
Input:  head = [1,2,3,4,5]
Output: [1,5,2,4,3]
```

```
Before: [1] → [2] → [3] → [4] → [5]
After:  [1] → [5] → [2] → [4] → [3]
```

### Constraints
- Number of nodes is in range `[1, 5 * 10^4]`
- `1 <= Node.val <= 1000`

---

## Intuition

> **🔑 Hook: "Split in half, reverse the back half, then interleave like a zipper"**

The reordered list takes alternately from the front and back. Since we can't traverse backwards in a singly linked list, we:

1. **Find the middle** — split list into two halves
2. **Reverse the second half** — now we can traverse it forward (which was backward)
3. **Interleave/merge** — take one from first half, one from second half, repeat

```
╔═══════════════════════════════════════════════════════════════╗
║  THE THREE-STEP REORDER                                      ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  Original: [1] → [2] → [3] → [4] → [5]                     ║
║                                                               ║
║  Step 1: FIND MIDDLE (slow/fast)                             ║
║  [1] → [2] → [3] | [4] → [5]                               ║
║        first half    second half                              ║
║  slow stops at [3], cut: slow->next = NULL                   ║
║                                                               ║
║  Step 2: REVERSE SECOND HALF                                 ║
║  [4] → [5]  becomes  [5] → [4]                              ║
║                                                               ║
║  Step 3: INTERLEAVE                                          ║
║  l1: [1] → [2] → [3]                                        ║
║  l2: [5] → [4]                                               ║
║                                                               ║
║  Take l1[1], l2[5], l1[2], l2[4], l1[3]                      ║
║  Result: [1] → [5] → [2] → [4] → [3]                       ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

### The Interleave (Merge) Step in Detail

The tricky part is the merge. For each iteration:
1. Save `l1.next` and `l2.next` (they'll be overwritten)
2. Point `l1.next → l2` (insert l2 node after l1)
3. Point `l2.next → saved_l1_next` (l2 connects to rest of first half)
4. Advance: `l1 = saved_l1_next`, `l2 = saved_l2_next`

```
  Before interleave step:
  l1: [1] → [2] → [3] → NULL
  l2: [5] → [4] → NULL

  Iteration 1:
    t1 = l1.next = [2],  t2 = l2.next = [4]
    l1.next = l2:  [1] → [5]
    l2.next = t1:  [5] → [2]
    l1 = t1 = [2], l2 = t2 = [4]

    Chain so far: [1] → [5] → [2] → [3]

  Iteration 2:
    t1 = [3], t2 = NULL
    l1.next = l2:  [2] → [4]
    l2.next = t1:  [4] → [3]
    l1 = [3], l2 = NULL

    Chain so far: [1] → [5] → [2] → [4] → [3]

  l2 == NULL → STOP. Done!
```

---

## Optimal — O(N) time, O(1) space

```cpp
void reorderList(ListNode* head) {
    if (!head || !head->next) return;
    
    // STEP 1: Find the middle (slow ends at last node of first half)
    ListNode* slow = head;
    ListNode* fast = head;
    while (fast->next && fast->next->next) {
        slow = slow->next;
        fast = fast->next->next;
    }
    
    // STEP 2: Reverse the second half
    ListNode* prev = nullptr;
    ListNode* curr = slow->next;    // Start of second half
    slow->next = nullptr;           // Cut the list in two
    while (curr) {
        ListNode* next = curr->next;
        curr->next = prev;          // Reverse pointer
        prev = curr;
        curr = next;
    }
    // prev is now the head of the reversed second half
    
    // STEP 3: Interleave the two halves
    ListNode* l1 = head;            // First half
    ListNode* l2 = prev;            // Reversed second half
    while (l2) {
        ListNode* t1 = l1->next;    // Save next nodes
        ListNode* t2 = l2->next;
        l1->next = l2;              // l1 points to l2
        l2->next = t1;              // l2 points to l1's old next
        l1 = t1;                    // Advance l1
        l2 = t2;                    // Advance l2
    }
}
```

---

## Dry Run — Visual

```
Input: [1] → [2] → [3] → [4]

┌────────────────────────────────────────────────────────────┐
│ Step 1: Find middle                                         │
│   slow=[1], fast=[1]                                        │
│   After 1 step: slow=[2], fast=[3]                          │
│   fast->next->next = NULL → STOP                            │
│   slow = [2] (end of first half)                            │
│                                                             │
│ Step 2: Reverse from [3] onward                             │
│   curr = slow->next = [3], slow->next = NULL (cut)         │
│   First half: [1] → [2] → NULL                             │
│   Reverse [3]→[4]: becomes [4]→[3]→NULL                    │
│   prev = [4]                                                │
│                                                             │
│ Step 3: Interleave                                          │
│   l1 = [1], l2 = [4]                                       │
│                                                             │
│   Iter 1: t1=[2], t2=[3]                                   │
│     [1].next = [4], [4].next = [2]                          │
│     l1=[2], l2=[3]                                          │
│     Chain: [1]→[4]→[2]                                     │
│                                                             │
│   Iter 2: t1=NULL, t2=NULL                                  │
│     [2].next = [3], [3].next = NULL                         │
│     l1=NULL, l2=NULL                                        │
│     Chain: [1]→[4]→[2]→[3]                                 │
│                                                             │
│ Result: [1] → [4] → [2] → [3] ✓                           │
└────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Three-step (middle + reverse + interleave) | O(N) | O(1) | In-place, single pass each step |

---

## Similar Problems
- [Palindrome Linked List (LC #234)](https://leetcode.com/problems/palindrome-linked-list/) — same middle+reverse technique
- [Middle of the Linked List (LC #876)](https://leetcode.com/problems/middle-of-the-linked-list/)
- [Reverse Linked List (LC #206)](https://leetcode.com/problems/reverse-linked-list/)

## Related Patterns
- [Fast & Slow Pointers](../../Patterns/04_Fast_Slow_Pointers.md)
- [In-Place Reversal](../../Patterns/11_In_Place_Reversal.md)
