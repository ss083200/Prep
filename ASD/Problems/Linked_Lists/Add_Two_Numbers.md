# Add Two Numbers — LC #2

**Pattern:** Linked List Simulation / Math  
**Difficulty:** Medium  
**Companies:** Amazon, Microsoft, Google, Meta, Apple  
**Link:** [LeetCode #2](https://leetcode.com/problems/add-two-numbers/)

---

## Problem Statement

You are given two **non-empty** linked lists representing two non-negative integers. The digits are stored in **reverse order**, and each of their nodes contains a single digit. Add the two numbers and return the sum as a linked list.

You may assume the two numbers do not contain any leading zero, except the number 0 itself.

### Examples

**Example 1:**
```
Input:  l1 = [2,4,3], l2 = [5,6,4]
Output: [7,0,8]
Explanation: 342 + 465 = 807.
```

```
  l1:  [2] → [4] → [3]       (represents 342)
  l2:  [5] → [6] → [4]       (represents 465)
  sum: [7] → [0] → [8]       (represents 807)
```

**Example 2:**
```
Input:  l1 = [0], l2 = [0]
Output: [0]
```

**Example 3:**
```
Input:  l1 = [9,9,9,9,9,9,9], l2 = [9,9,9,9]
Output: [8,9,9,9,0,0,0,1]
Explanation: 9999999 + 9999 = 10009998
```

### Constraints
- Number of nodes in each list is in range `[1, 100]`.
- `0 <= Node.val <= 9`
- Numbers represented do not have leading zeros (except 0 itself).

---

## Intuition

> **🔑 Hook: "Grade-school addition — add digits right-to-left, carry the overflow. The list is already reversed for us!"**

This is literally how you add numbers by hand:
- Add corresponding digits + any carry from the previous column
- If sum ≥ 10, carry 1 to the next column
- Keep going until both numbers and carry are exhausted

The key insight: **digits are stored in reverse order**, so the head is the ones place. This means we can process left-to-right through the list and we're automatically going from least significant to most significant digit — exactly the order we need for addition!

```
╔════════════════════════════════════════════════════════════╗
║  GRADE-SCHOOL ADDITION COLUMN BY COLUMN                    ║
╠════════════════════════════════════════════════════════════╣
║                                                            ║
║    342 + 465 = 807                                         ║
║                                                            ║
║    List representation (reversed):                         ║
║    l1: [2] → [4] → [3]    (ones, tens, hundreds)           ║
║    l2: [5] → [6] → [4]                                     ║
║                                                            ║
║    Column 1 (ones):    2 + 5 + 0(carry) = 7  → digit=7, carry=0║
║    Column 2 (tens):    4 + 6 + 0(carry) = 10 → digit=0, carry=1║
║    Column 3 (hundreds):3 + 4 + 1(carry) = 8  → digit=8, carry=0║
║                                                            ║
║    Result: [7] → [0] → [8]  →  807 ✓                       ║
║                                                            ║
║ ────────────────────────────────────────────────────────── ║
║                                                            ║
║  EDGE CASE — Different lengths + final carry:              ║
║  l1: [9] → [9]        (99)                                ║
║  l2: [1]              (1)                                  ║
║                                                            ║
║  Col 1: 9+1+0=10 → digit=0, carry=1                       ║
║  Col 2: 9+0+1=10 → digit=0, carry=1                       ║
║  Col 3: 0+0+1=1  → digit=1, carry=0                       ║
║                                                            ║
║  Result: [0] → [0] → [1]  →  100 ✓                        ║
║                                                            ║
╚════════════════════════════════════════════════════════════╝
```

### Why the loop condition `while (l1 || l2 || carry)` ?

- `l1`: there might be remaining digits in list 1
- `l2`: there might be remaining digits in list 2
- `carry`: even after both lists end, a final carry might produce a new digit (e.g., 99 + 1 = 100)

---

## Optimal — O(max(M,N)) time, O(max(M,N)) space

```cpp
ListNode* addTwoNumbers(ListNode* l1, ListNode* l2) {
    ListNode dummy(0);              // Dummy node to simplify list construction
    ListNode* curr = &dummy;        // Tail pointer for building result
    int carry = 0;                  // Carry from previous addition
    
    // Process until both lists are done AND no carry remains
    while (l1 || l2 || carry) {
        int sum = carry;            // Start with carry from last column
        
        if (l1) {                   // If l1 still has digits
            sum += l1->val;         // Add l1's current digit
            l1 = l1->next;          // Move to next digit
        }
        if (l2) {                   // If l2 still has digits
            sum += l2->val;         // Add l2's current digit
            l2 = l2->next;          // Move to next digit
        }
        
        carry = sum / 10;           // Carry for next column (0 or 1)
        curr->next = new ListNode(sum % 10);  // Create digit node (ones place of sum)
        curr = curr->next;          // Advance tail
    }
    
    return dummy.next;              // Skip dummy, return result head
}
```

---

## Dry Run — Visual

```
Input: l1 = [2,4,3], l2 = [5,6,4]    (342 + 465 = 807)

┌────────────────────────────────────────────────────────────┐
│ Iteration 1:                                               │
│   sum = 0(carry) + 2(l1) + 5(l2) = 7                       │
│   carry = 7/10 = 0,  digit = 7%10 = 7                      │
│   result: [D] → [7]                                        │
│   l1→[4], l2→[6]                                           │
│                                                             │
│ Iteration 2:                                               │
│   sum = 0 + 4 + 6 = 10                                     │
│   carry = 10/10 = 1,  digit = 10%10 = 0                    │
│   result: [D] → [7] → [0]                                  │
│   l1→[3], l2→[4]                                           │
│                                                             │
│ Iteration 3:                                               │
│   sum = 1(carry) + 3 + 4 = 8                               │
│   carry = 8/10 = 0,  digit = 8%10 = 8                      │
│   result: [D] → [7] → [0] → [8]                            │
│   l1=NULL, l2=NULL                                          │
│                                                             │
│ Loop ends (l1=NULL, l2=NULL, carry=0)                       │
│                                                             │
│ Return: [7] → [0] → [8]  (807) ✓                          │
└────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Iterative | O(max(M,N)) | O(max(M,N)) | New nodes for result |

---

## Similar Problems
- [Add Two Numbers II (LC #445)](https://leetcode.com/problems/add-two-numbers-ii/) — digits stored in normal order
- [Plus One (LC #66)](https://leetcode.com/problems/plus-one/) — array version
- [Multiply Strings (LC #43)](https://leetcode.com/problems/multiply-strings/)

## Related Patterns
- [Math/Simulation](../../Patterns/53_Math_Geometry.md)
