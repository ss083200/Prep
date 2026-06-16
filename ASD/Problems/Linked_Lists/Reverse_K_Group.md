# Reverse Nodes in k-Group — LC #25

**Pattern:** In-Place Reversal  
**Difficulty:** Hard  
**Companies:** Amazon, Microsoft, Google, Meta  
**Link:** [LeetCode #25](https://leetcode.com/problems/reverse-nodes-in-k-group/)

---

## Problem Statement

Given the `head` of a linked list, reverse the nodes of the list `k` at a time, and return the modified list.

`k` is a positive integer and is less than or equal to the length of the linked list. If the number of nodes is not a multiple of `k` then left-out nodes, in the end, should remain as it is.

You may not alter the values in the list's nodes, only nodes themselves may be changed.

### Examples

**Example 1:**
```
Input:  head = [1,2,3,4,5], k = 2
Output: [2,1,4,3,5]
```

```
[1,2,3,4,5]  k=2
[2,1] [4,3] [5]  (last group < k, not reversed)
```

**Example 2:**
```
Input:  head = [1,2,3,4,5], k = 3
Output: [3,2,1,4,5]
```

```
[1,2,3,4,5]  k=3
[3,2,1] [4,5]  (last group < k, not reversed)
```

### Constraints
- `1 <= k <= n <= 5000`
- `0 <= Node.val <= 1000`

---

## Intuition

> **🔑 Hook: "Process one window of k nodes at a time — check if k nodes exist, reverse them, then reconnect the group boundaries"**

This is repeated reversal with boundary management. The tricky parts:
1. **Check** if there are k nodes remaining (if not, don't reverse)
2. **Reverse** exactly k nodes (standard reversal)
3. **Reconnect**: the node before the group must point to the new head (was tail), and the new tail (was head) points to the next group

```
╔═══════════════════════════════════════════════════════════════╗
║  GROUP-BY-GROUP REVERSAL                                     ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  Input: [D] → [1] → [2] → [3] → [4] → [5] → NULL, k=2    ║
║          ↑groupPrev                                          ║
║                                                               ║
║  Find kth node from groupPrev (2 steps): kth = [2]           ║
║  groupNext = kth.next = [3]                                   ║
║                                                               ║
║  Reverse nodes between groupPrev and groupNext:              ║
║  Before: [D] → [1] → [2] → [3]...                          ║
║                                                               ║
║  Reversal (prev starts at groupNext = [3]):                  ║
║    [1].next = [3]? NO— reverse within group:                 ║
║    cur=[1]: [1].next = [3](groupNext), prev=[1], cur=[2]     ║
║    cur=[2]: [2].next = [1], prev=[2], cur=[3](==groupNext)   ║
║                                                               ║
║  After reverse: [D] → ?  [2] → [1] → [3] → [4] → [5]     ║
║  Reconnect:                                                  ║
║    tmp = groupPrev.next = [1] (will be new tail)             ║
║    groupPrev.next = kth = [2] (new head of group)            ║
║    groupPrev = tmp = [1] (for next iteration)                ║
║                                                               ║
║  State: [D] → [2] → [1] → [3] → [4] → [5]                 ║
║                      ↑groupPrev                               ║
║                                                               ║
║  Next iteration: kth = [4], reverse [3,4] → [4,3]           ║
║  State: [D] → [2] → [1] → [4] → [3] → [5]                 ║
║                                        ↑groupPrev            ║
║                                                               ║
║  Next: getKth returns NULL (only 1 node left) → BREAK       ║
║  Return: [2] → [1] → [4] → [3] → [5] ✓                    ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

### Key Variables
- `groupPrev`: the node BEFORE the current group (to reconnect after reversal)
- `kth`: the last node of the current k-group
- `groupNext`: the first node AFTER the k-group (reversal boundary)

---

## Optimal — O(N) time, O(1) space

```cpp
class Solution {
public:
    ListNode* reverseKGroup(ListNode* head, int k) {
        ListNode dummy(0, head);          // Dummy node before head
        ListNode* groupPrev = &dummy;     // Points to node before current group
        
        while (true) {
            // Check if k nodes exist from groupPrev
            ListNode* kth = getKth(groupPrev, k);
            if (!kth) break;              // Fewer than k nodes left → done
            
            ListNode* groupNext = kth->next;  // First node after the group
            
            // Reverse the k nodes: prev starts at groupNext (boundary)
            ListNode* prev = groupNext;
            ListNode* curr = groupPrev->next;  // First node in group
            while (curr != groupNext) {
                ListNode* next = curr->next;
                curr->next = prev;        // Reverse pointer
                prev = curr;
                curr = next;
            }
            
            // Reconnect: groupPrev should point to new group head (= kth)
            ListNode* tmp = groupPrev->next;  // Was first, now is last in group
            groupPrev->next = kth;            // groupPrev → new head (kth)
            groupPrev = tmp;                  // Move groupPrev to end of reversed group
        }
        
        return dummy.next;
    }
    
private:
    // Returns the kth node from curr, or nullptr if fewer than k nodes
    ListNode* getKth(ListNode* curr, int k) {
        while (curr && k > 0) {
            curr = curr->next;
            k--;
        }
        return curr;  // nullptr if we ran out of nodes
    }
};
```

---

## Dry Run — Visual

```
Input: [1] → [2] → [3] → [4] → [5], k = 3

┌────────────────────────────────────────────────────────────┐
│ Iteration 1:                                               │
│   groupPrev = [D], kth = getKth([D], 3) = [3]             │
│   groupNext = [4]                                           │
│                                                             │
│   Reverse [1,2,3] with boundary [4]:                        │
│     [1].next=[4], prev=[1], curr=[2]                        │
│     [2].next=[1], prev=[2], curr=[3]                        │
│     [3].next=[2], prev=[3], curr=[4]=groupNext → stop       │
│                                                             │
│   Reconnect:                                                │
│     tmp = [D].next = [1] (now tail of group)                │
│     [D].next = [3] (kth = new group head)                   │
│     groupPrev = [1]                                         │
│                                                             │
│   State: [D] → [3] → [2] → [1] → [4] → [5]               │
│                              ↑groupPrev                     │
│                                                             │
│ Iteration 2:                                               │
│   kth = getKth([1], 3) = ?                                 │
│   Walk 3: [1]→[4]→[5]→NULL... only 2 nodes, kth=NULL       │
│   BREAK — don't reverse last group                          │
│                                                             │
│ Result: [3] → [2] → [1] → [4] → [5] ✓                    │
└────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Iterative group reversal | O(N) | O(1) | Each node visited twice at most |

---

## Similar Problems
- [Reverse Linked List (LC #206)](https://leetcode.com/problems/reverse-linked-list/) — prerequisite
- [Reverse Linked List II (LC #92)](https://leetcode.com/problems/reverse-linked-list-ii/) — reverse a sublist
- [Swap Nodes in Pairs (LC #24)](https://leetcode.com/problems/swap-nodes-in-pairs/) — k=2 special case

## Related Patterns
- [In-Place Reversal](../../Patterns/11_In_Place_Reversal.md)
