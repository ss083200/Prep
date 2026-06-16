# Rotate List — LC #61

**Pattern:** Linked List / Circular Technique  
**Difficulty:** Medium  
**Companies:** Amazon, Microsoft, Meta  
**Link:** [LeetCode #61](https://leetcode.com/problems/rotate-list/)

---

## Problem Statement

Given the `head` of a linked list, rotate the list to the right by `k` places.

### Examples

**Example 1:**
```
Input:  head = [1,2,3,4,5], k = 2
Output: [4,5,1,2,3]
```

```
Original: [1] → [2] → [3] → [4] → [5]
Rotate 1: [5] → [1] → [2] → [3] → [4]
Rotate 2: [4] → [5] → [1] → [2] → [3]
```

**Example 2:**
```
Input:  head = [0,1,2], k = 4
Output: [2,0,1]
Explanation: k=4 with length=3 is effectively k=1 rotation.
```

### Constraints
- Number of nodes in range `[0, 500]`
- `-100 <= Node.val <= 100`
- `0 <= k <= 2 * 10^9`

---

## Intuition

> **🔑 Hook: "Make it circular, walk to the new breaking point, then snip"**

Rotating right by `k` means: the last `k` nodes move to the front. Instead of physically moving nodes:

1. **Make the list circular** (connect tail to head)
2. **Find the new tail** (which is at position `len - k` from head)
3. **Snip** the circle at that point

```
╔═══════════════════════════════════════════════════════════════╗
║  THE CIRCULAR SNIP TECHNIQUE                                 ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  Input: [1] → [2] → [3] → [4] → [5],  k = 2                ║
║  len = 5, k % len = 2                                        ║
║                                                               ║
║  Step 1: Make circular (tail.next = head)                    ║
║                                                               ║
║       ┌─────────────────────────────┐                        ║
║       │                               │                        ║
║       v                               │                        ║
║      [1] → [2] → [3] → [4] → [5] ─┘                        ║
║                                                               ║
║  Step 2: Find new tail at position len-k = 5-2 = 3           ║
║    Walk 3-1=2 steps from head: head→[2]→[3]                  ║
║    newTail = [3]                                              ║
║    newHead = [3].next = [4]                                   ║
║                                                               ║
║  Step 3: Snip (newTail.next = NULL)                          ║
║                                                               ║
║      [4] → [5] → [1] → [2] → [3] → NULL                    ║
║       ↑newHead              ↑newTail                          ║
║                                                               ║
║  Result: [4,5,1,2,3] ✓                                      ║
║                                                               ║
║ ──────────────────────────────────────────────────────────── ║
║                                                               ║
║  KEY INSIGHT: k % len handles k > length                     ║
║  (rotating by len gives same list, so only remainder matters)║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

---

## Optimal — O(N) time, O(1) space

```cpp
ListNode* rotateRight(ListNode* head, int k) {
    if (!head || !head->next || k == 0) return head;
    
    // Step 1: Find length and tail
    int len = 1;
    ListNode* tail = head;
    while (tail->next) {
        tail = tail->next;
        len++;
    }
    
    // Reduce k (rotating by full length = no change)
    k %= len;
    if (k == 0) return head;  // No rotation needed
    
    // Step 2: Make circular
    tail->next = head;
    
    // Step 3: Find new tail (len - k steps from head)
    int stepsToNewTail = len - k;
    ListNode* newTail = head;
    for (int i = 1; i < stepsToNewTail; i++) {
        newTail = newTail->next;
    }
    
    // Step 4: Snip and return new head
    ListNode* newHead = newTail->next;  // Node after new tail = new head
    newTail->next = nullptr;            // Break the circle
    
    return newHead;
}
```

---

## Dry Run — Visual

```
Input: [1] → [2] → [3] → [4] → [5], k = 2

┌────────────────────────────────────────────────────────────┐
│ Step 1: Count length                                        │
│   len = 5, tail = [5]                                       │
│   k % 5 = 2 (rotation needed)                               │
│                                                             │
│ Step 2: Make circular: [5].next = [1]                       │
│   ...→[4]→[5]→[1]→[2]→[3]→[4]→...  (circle)               │
│                                                             │
│ Step 3: Find new tail                                       │
│   stepsToNewTail = 5 - 2 = 3                                │
│   Start at [1], walk 2 more steps: [1]→[2]→[3]             │
│   newTail = [3]                                             │
│                                                             │
│ Step 4: Snip                                                │
│   newHead = [3].next = [4]                                  │
│   [3].next = NULL                                           │
│                                                             │
│ Result: [4] → [5] → [1] → [2] → [3] → NULL  ✓            │
└────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Circular snip | O(N) | O(1) | Two traversals max |

---

## Similar Problems
- [Rotate Array (LC #189)](https://leetcode.com/problems/rotate-array/) — array version
- [Rotate Image (LC #48)](https://leetcode.com/problems/rotate-image/)

## Related Patterns
- [In-Place Reversal](../../Patterns/11_In_Place_Reversal.md)
