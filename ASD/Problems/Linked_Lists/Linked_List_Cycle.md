# Linked List Cycle — LC #141 / #142

**Pattern:** Fast & Slow Pointers (Floyd's Cycle Detection)  
**Difficulty:** Easy (#141) / Medium (#142)  
**Companies:** Amazon, Microsoft, Meta, Apple, Goldman Sachs  
**Link:** [LeetCode #141](https://leetcode.com/problems/linked-list-cycle/) | [LeetCode #142](https://leetcode.com/problems/linked-list-cycle-ii/)

---

## Problem Statement

**LC #141 — Linked List Cycle:**  
Given `head`, the head of a linked list, determine if the linked list has a cycle in it.

There is a cycle in a linked list if there is some node in the list that can be reached again by continuously following the `next` pointer. Return `true` if there is a cycle, otherwise `false`.

**LC #142 — Linked List Cycle II:**  
Given the `head` of a linked list, return the node where the cycle begins. If there is no cycle, return `null`.

### Examples

**Example 1 (#141):**
```
Input:  head = [3,2,0,-4], pos = 1
Output: true
Explanation: There is a cycle where tail connects to node index 1.
```

```
[3] → [2] → [0] → [-4]
       ↑              │
       └──────────────┘
```

**Example 2 (#141):**
```
Input:  head = [1,2], pos = 0
Output: true
```

```
[1] → [2]
 ↑     │
 └─────┘
```

**Example 3 (#141):**
```
Input:  head = [1], pos = -1
Output: false (no cycle)
```

**Example 1 (#142):**
```
Input:  head = [3,2,0,-4], pos = 1
Output: node with value 2
Explanation: The cycle begins at the node with value 2.
```

### Constraints
- Number of nodes in the range `[0, 10^4]`
- `-10^5 <= Node.val <= 10^5`
- `pos` is `-1` or a valid index (not given as input, just for testing)

**Follow up:** Can you solve it using O(1) memory?

---

## Intuition

> **🔑 Hook: "Two runners on a circular track ALWAYS meet — then reset one to the start to find the entrance"**

### Part 1: Detecting the Cycle (Floyd's Tortoise and Hare)

Imagine a circular running track. If two runners start at the same point and one runs twice as fast, the fast runner will eventually **lap** the slow runner — they'll meet somewhere on the track.

For a linked list: if there IS a cycle, fast will enter it and keep looping. Slow will also enter. Since fast gains 1 node per step on slow, they **must** collide.

If there is NO cycle, fast hits NULL first → no collision possible.

```
╔═══════════════════════════════════════════════════════════╗
║  FLOYD'S CYCLE DETECTION                                  ║
╠═══════════════════════════════════════════════════════════╣
║                                                           ║
║  Straight part       Cycle                                ║
║  ─────────────      ┌─────────┐                          ║
║                     │         │                           ║
║  [a]→[b]→[c]→[d]→[e]→[f]→[g]→[h]                       ║
║                     ↑              │                       ║
║                     └──────────────┘                       ║
║                                                           ║
║  Let:  x = distance from head to cycle start (a→e = 4)   ║
║         c = cycle length (e→f→g→h→e = 4)                 ║
║         k = distance from cycle start to meeting point    ║
║                                                           ║
║  When they meet:                                          ║
║    slow traveled: x + k                                   ║
║    fast traveled: x + k + n*c  (n full laps extra)        ║
║    fast = 2 * slow:                                       ║
║      x + k + n*c = 2(x + k)                              ║
║      n*c = x + k                                          ║
║      x = n*c - k                                          ║
║                                                           ║
║  This means: distance from HEAD to cycle start            ║
║            = distance from MEETING POINT to cycle start   ║
║              (going forward around the cycle)              ║
║                                                           ║
╚═══════════════════════════════════════════════════════════╝
```

### Part 2: Finding the Cycle Start (#142)

After detecting collision at some meeting point inside the cycle:
- Reset **one pointer** to `head`
- Move **both** pointers at speed 1
- They meet at the **cycle entrance**!

**Why?** From the math above: `x = n*c - k`. Starting from head, you travel `x` steps to reach cycle start. Starting from the meeting point (which is `k` steps past cycle start), traveling `x = n*c - k` more steps also brings you to cycle start (you complete the remaining cycle and arrive at entrance).

```
  After meeting at point M:
  
  HEAD                       CYCLE START        M (meeting)
   ↓                            ↓               ↓
  [a] → [b] → [c] → [d] → [e] → [f] → [g] → [h]
                                ↑                    │
                                └────────────────────┘
  
  │←────── x steps ──────→│←── k ──→│
  
  Reset slow to HEAD, keep fast at M.
  Both move 1 step at a time.
  They meet at [e] = cycle start!
  
  slow: a→b→c→d→e  (x steps)
  fast: h→e         (c - k steps, but c - k = x mod c)
```

---

## Part 1: Detect Cycle — O(N) time, O(1) space

```cpp
bool hasCycle(ListNode* head) {
    ListNode* slow = head;  // Tortoise
    ListNode* fast = head;  // Hare
    
    while (fast && fast->next) {       // If no cycle, fast hits NULL
        slow = slow->next;             // Tortoise: 1 step
        fast = fast->next->next;       // Hare: 2 steps
        
        if (slow == fast) return true; // They collided → cycle exists!
    }
    
    return false;  // fast reached end → no cycle
}
```

---

## Part 2: Find Cycle Start — O(N) time, O(1) space

```cpp
ListNode* detectCycle(ListNode* head) {
    ListNode* slow = head;
    ListNode* fast = head;
    
    // Phase 1: Detect if cycle exists (find meeting point)
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        
        if (slow == fast) {
            // Phase 2: Find cycle entrance
            // Reset slow to head, keep fast at meeting point
            slow = head;
            
            // Move both at same speed — they'll meet at cycle start
            while (slow != fast) {
                slow = slow->next;  // From head: travels x steps
                fast = fast->next;  // From meeting: travels c-k steps = x steps to entrance
            }
            
            return slow;  // This is the cycle start node
        }
    }
    
    return nullptr;  // No cycle
}
```

---

## Brute Force — HashSet — O(N) time, O(N) space

```cpp
bool hasCycle(ListNode* head) {
    unordered_set<ListNode*> visited;  // Store addresses we've seen
    
    while (head) {
        if (visited.count(head)) return true;  // Seen before → cycle!
        visited.insert(head);                  // Mark as visited
        head = head->next;
    }
    
    return false;  // Reached NULL → no cycle
}
```

---

## Dry Run — Cycle Detection + Entrance Finding

```
Input: [3] → [2] → [0] → [-4] → (back to [2])

┌────────────────────────────────────────────────────────┐
│ The List (pos=1 means tail connects to index 1):       │
│                                                         │
│  [3] → [2] → [0] → [-4]                               │
│          ↑              │                               │
│          └──────────────┘                               │
│                                                         │
│ Phase 1: Detect Cycle                                   │
│                                                         │
│  Step 0: slow=[3], fast=[3]                            │
│                                                         │
│  Step 1: slow=[2], fast=[0]                            │
│    (slow: 3→2, fast: 3→2→0)                            │
│                                                         │
│  Step 2: slow=[0], fast=[2]                            │
│    (slow: 2→0, fast: 0→-4→2)                           │
│                                                         │
│  Step 3: slow=[-4], fast=[-4]                          │
│    (slow: 0→-4, fast: 2→0→-4)                          │
│                                                         │
│  slow == fast → CYCLE DETECTED at node [-4]            │
│                                                         │
│ Phase 2: Find Entrance                                  │
│  Reset slow = head = [3]                               │
│  fast stays at [-4]                                     │
│                                                         │
│  Step 1: slow=[2], fast=[2]                            │
│    (slow: 3→2, fast: -4→2)                              │
│                                                         │
│  slow == fast → CYCLE STARTS at node [2] ✓            │
└────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| HashSet | O(N) | O(N) | Simple but uses extra memory |
| Floyd's (detect) | O(N) | O(1) | At most N + C iterations |
| Floyd's (find start) | O(N) | O(1) | Phase 1 + Phase 2 = O(N) total |

**Why O(N) for Floyd's?** Slow never traverses more than N nodes in Phase 1. In Phase 2, both pointers travel at most `x + c` steps where `x + c ≤ N`.

---

## Similar Problems
- [Happy Number (LC #202)](https://leetcode.com/problems/happy-number/) — cycle detection in number sequence
- [Find the Duplicate Number (LC #287)](https://leetcode.com/problems/find-the-duplicate-number/) — Floyd's on array indices
- [Middle of Linked List (LC #876)](https://leetcode.com/problems/middle-of-the-linked-list/)

## Related Patterns
- [Fast & Slow Pointers](../../Patterns/04_Fast_Slow_Pointers.md)
