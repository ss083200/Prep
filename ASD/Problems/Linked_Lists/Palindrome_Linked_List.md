# Palindrome Linked List — LC #234

**Pattern:** Fast & Slow Pointers + In-Place Reversal  
**Difficulty:** Easy  
**Companies:** Amazon, Meta, Microsoft, Google  
**Link:** [LeetCode #234](https://leetcode.com/problems/palindrome-linked-list/)

---

## Problem Statement

Given the `head` of a singly linked list, return `true` if it is a palindrome or `false` otherwise.

### Examples

**Example 1:**
```
Input:  head = [1,2,2,1]
Output: true
```

```
[1] → [2] → [2] → [1]
 palindrome ✓
```

**Example 2:**
```
Input:  head = [1,2]
Output: false
```

### Constraints
- The number of nodes is in the range `[1, 10^5]`.
- `0 <= Node.val <= 9`

**Follow up:** Could you do it in O(n) time and O(1) space?

---

## Intuition

> **🔑 Hook: "Find the middle, reverse the back half, then compare front and back like holding a mirror"**

A palindrome reads the same forwards and backwards. For a linked list (no random access), we can't just compare index `i` with index `n-1-i`. Instead:

1. **Find the middle** — fast/slow pointer
2. **Reverse the second half** — now both halves start from their respective ends
3. **Compare node by node** — walk both halves simultaneously

```
╔═══════════════════════════════════════════════════════════════╗
║  THE MIRROR TECHNIQUE                                         ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  Original:  [1] → [2] → [3] → [2] → [1]                    ║
║                                                               ║
║  Step 1: Find middle (slow stops at [3])                     ║
║                                                               ║
║  Step 2: Reverse from [3] onward:                            ║
║                                                               ║
║     First half:   [1] → [2] → [3]                           ║
║     Second half:  [1] → [2] → [3]  (was [3]←[2]←[1])       ║
║                    ↑reversed                                  ║
║                                                               ║
║  Step 3: Compare:                                             ║
║     left=[1], right=[1]  ✓                                   ║
║     left=[2], right=[2]  ✓                                   ║
║     right reaches NULL → palindrome!                          ║
║                                                               ║
║ ──────────────────────────────────────────────────────────── ║
║                                                               ║
║  EVEN LENGTH example: [1] → [2] → [2] → [1]                ║
║                                                               ║
║  Middle (slow): [2] (second of two middles)                  ║
║  Reverse from slow: [1] → [2]                                ║
║                                                               ║
║  Compare:                                                     ║
║    First half:  [1] → [2] → ...                             ║
║    Rev 2nd:     [1] → [2] → NULL                            ║
║    [1]==[1] ✓, [2]==[2] ✓ → palindrome!                    ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

### Why does this work for both odd and even lengths?

- **Odd (5 nodes):** middle node is shared, doesn't need comparison
- **Even (4 nodes):** slow lands at start of second half, perfect split

The reversed second half is always ≤ first half in length, so comparison stops when the reversed half runs out.

---

## Brute Force — Stack — O(N) time, O(N) space

```cpp
bool isPalindrome(ListNode* head) {
    vector<int> vals;  // Store all values
    ListNode* curr = head;
    while (curr) {
        vals.push_back(curr->val);
        curr = curr->next;
    }
    // Check if the array of values is a palindrome
    int l = 0, r = vals.size() - 1;
    while (l < r) {
        if (vals[l++] != vals[r--]) return false;
    }
    return true;
}
```

---

## Optimal — Reverse Second Half — O(N) time, O(1) space

```cpp
bool isPalindrome(ListNode* head) {
    // Step 1: Find the middle using fast/slow
    ListNode* slow = head;
    ListNode* fast = head;
    while (fast && fast->next) {
        slow = slow->next;          // slow ends at middle (or start of 2nd half)
        fast = fast->next->next;
    }
    
    // Step 2: Reverse the second half starting from slow
    ListNode* prev = nullptr;
    while (slow) {
        ListNode* next = slow->next;
        slow->next = prev;          // Flip the arrow
        prev = slow;                // prev advances
        slow = next;                // slow advances
    }
    // Now prev = head of reversed second half
    
    // Step 3: Compare first half with reversed second half
    ListNode* left = head;          // Start of first half
    ListNode* right = prev;         // Start of reversed second half
    while (right) {                 // right is shorter or equal
        if (left->val != right->val) return false;  // Mismatch → not palindrome
        left = left->next;
        right = right->next;
    }
    
    return true;  // All matched → palindrome!
}
```

---

## Dry Run — Visual

```
Input: [1] → [2] → [2] → [1]

┌────────────────────────────────────────────────────────────┐
│ Step 1: Find Middle                                         │
│   [1] → [2] → [2] → [1] → NULL                            │
│    ↑s         ↑f          (start)                           │
│         ↑s              ↑f (after 1 step)                   │
│               ↑s              fast=NULL (after 2 steps)     │
│                                                             │
│   slow = [2] (second node with value 2, the 3rd node)      │
│                                                             │
│ Step 2: Reverse from slow                                   │
│   Before: [2] → [1] → NULL                                 │
│   After:  NULL ← [2] ← [1]                                 │
│   prev = [1] (node with val 1, was the tail)                │
│                                                             │
│   The list is now:                                          │
│   First half:  [1] → [2] → [2] (2 still points to old next)│
│   Rev half:    [1] → [2] → NULL                            │
│                 ↑prev                                        │
│                                                             │
│ Step 3: Compare                                             │
│   left=[1], right=[1]: 1==1 ✓                              │
│   left=[2], right=[2]: 2==2 ✓                              │
│   right=NULL → STOP                                         │
│                                                             │
│   Return true ✓                                            │
└────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Stack/Array | O(N) | O(N) | Copy all values |
| Reverse 2nd half | O(N) | O(1) | Modifies list (can restore) |

---

## Similar Problems
- [Reverse Linked List (LC #206)](https://leetcode.com/problems/reverse-linked-list/)
- [Middle of the Linked List (LC #876)](https://leetcode.com/problems/middle-of-the-linked-list/)
- [Valid Palindrome (LC #125)](https://leetcode.com/problems/valid-palindrome/) — string version

## Related Patterns
- [Fast & Slow Pointers](../../Patterns/04_Fast_Slow_Pointers.md)
- [In-Place Reversal](../../Patterns/11_In_Place_Reversal.md)
