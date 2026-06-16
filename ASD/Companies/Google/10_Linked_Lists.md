# Google — Linked Lists (10 Problems)

---

## Core Patterns to Master

```
╔══════════════════════════════════════════════════════════════════╗
║  LINKED LIST TOOLKIT:                                           ║
║                                                                  ║
║  1. Dummy head node    → avoids edge cases for head changes     ║
║  2. Fast/slow pointers → cycle detection, find middle          ║
║  3. Reverse in place   → prev/curr/next dance                  ║
║  4. Merge technique    → two pointers, O(1) space              ║
║  5. Length difference  → find intersection                      ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Problem 1: Reverse Linked List (LC #206) ⭐⭐⭐⭐⭐

**Frequency:** Warm-up for every Google linked list interview

### Problem
Reverse a singly linked list. Return the new head.

**Example:**
```
Input:  1 → 2 → 3 → 4 → 5 → NULL
Output: 5 → 4 → 3 → 2 → 1 → NULL
```

### Intuition
> "Three-pointer dance: prev tracks reversed tail, curr moves forward, next saves the next node before we overwrite curr→next."

```
╔══════════════════════════════════════════════════════════════╗
║  prev=NULL   curr=1   next=2                                ║
║  NULL ← 1   2 → 3 → ...   (curr→next = prev)              ║
║                                                              ║
║  prev=1   curr=2   next=3                                   ║
║  NULL ← 1 ← 2   3 → ...                                    ║
║                                                              ║
║  Continue until curr = NULL, return prev                    ║
╚══════════════════════════════════════════════════════════════╝
```

### Approach 1: Iterative O(N) — O(1) space ⭐
```cpp
ListNode* reverseList(ListNode* head) {
    ListNode *prev = nullptr, *curr = head;
    while (curr) {
        ListNode* next = curr->next;
        curr->next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}
```

### Approach 2: Recursive O(N) — O(N) stack
```cpp
ListNode* reverseList(ListNode* head) {
    if (!head || !head->next) return head;
    ListNode* newHead = reverseList(head->next);
    head->next->next = head;
    head->next = nullptr;
    return newHead;
}
```

| Approach | Time | Space |
|----------|------|-------|
| Iterative | O(N) | O(1) ⭐ |
| Recursive | O(N) | O(N) |

**Follow-ups:**
- Reverse in groups of k (LC #25)
- Reverse between positions i and j (LC #92)
- **Similar:** Palindrome Linked List (check by reversing second half)

---

## Problem 2: Linked List Cycle II (LC #142) ⭐⭐⭐⭐⭐

**Frequency:** Classic Google — Floyd's Cycle Detection

### Problem
Find the START NODE of a cycle in a linked list. Return null if no cycle.

**Example:**
```
3 → 2 → 0 → -4
    ↑_________↑   cycle starts at node with value 2
```

### Intuition
> "Phase 1: Floyd's tortoise and hare — detect meeting point inside cycle. Phase 2: Math! The distance from head to cycle start = distance from meeting point to cycle start. Move one pointer to head, advance both one step at a time."

```
╔══════════════════════════════════════════════════════════════════╗
║  WHY Phase 2 works (the math):                                  ║
║                                                                  ║
║  Let: F = head to cycle start                                    ║
║       a = cycle start to meeting point                          ║
║       C = cycle length                                           ║
║                                                                  ║
║  When they meet: slow traveled F+a                              ║
║                  fast traveled F+a+nC (n full cycles extra)     ║
║  Fast = 2×slow: F+a+nC = 2(F+a)                                ║
║  → F = nC - a = distance from meeting to cycle start           ║
║                                                                  ║
║  So: one pointer at head, one at meeting point                  ║
║  Both move at speed 1 → they meet at CYCLE START               ║
╚══════════════════════════════════════════════════════════════════╝
```

```cpp
ListNode* detectCycle(ListNode* head) {
    ListNode *slow = head, *fast = head;
    
    // Phase 1: Detect meeting point
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) break;
    }
    if (!fast || !fast->next) return nullptr;  // No cycle
    
    // Phase 2: Find cycle start
    slow = head;
    while (slow != fast) {
        slow = slow->next;
        fast = fast->next;
    }
    return slow;
}
```

| Time: O(N) | Space: O(1) |

**Similar:** LC #141 (just detect cycle — stop at phase 1)

---

## Problem 3: Merge Two Sorted Lists (LC #21) ⭐⭐⭐⭐

### Problem
Merge two sorted linked lists. Return the head of the merged list.

**Example:**
```
Input:  1 → 3 → 5,   2 → 4 → 6
Output: 1 → 2 → 3 → 4 → 5 → 6
```

### Intuition
> "Dummy head to avoid edge cases. Compare list1 and list2 heads — whichever is smaller, append to result and advance that pointer."

```cpp
ListNode* mergeTwoLists(ListNode* l1, ListNode* l2) {
    ListNode dummy(0);
    ListNode* tail = &dummy;
    
    while (l1 && l2) {
        if (l1->val <= l2->val) { tail->next = l1; l1 = l1->next; }
        else { tail->next = l2; l2 = l2->next; }
        tail = tail->next;
    }
    tail->next = l1 ? l1 : l2;  // Append remaining
    return dummy.next;
}
```

| Time: O(M+N) | Space: O(1) |

---

## Problem 4: Remove Nth Node From End (LC #19) ⭐⭐⭐⭐

### Problem
Remove the nth node from the end of the list in one pass.

**Example:**
```
Input: 1 → 2 → 3 → 4 → 5, n=2
Output: 1 → 2 → 3 → 5   (removed node 4)
```

### Intuition
> "Two pointers, n apart. When fast reaches end, slow is at the node BEFORE the target."

```
╔══════════════════════════════════════════════════════════════╗
║  n=2: [dummy] → 1 → 2 → 3 → 4 → 5 → NULL                 ║
║                                                              ║
║  Advance fast n+1 steps (so slow lands at prev of target):  ║
║  fast at index 2: dummy → 1 → [2] → 3 → 4 → 5             ║
║  slow at dummy                                              ║
║                                                              ║
║  Advance both until fast = NULL:                            ║
║  slow lands at 3, fast at NULL                             ║
║  slow→next = slow→next→next  (skip node 4)                ║
╚══════════════════════════════════════════════════════════════╝
```

```cpp
ListNode* removeNthFromEnd(ListNode* head, int n) {
    ListNode dummy(0, head);
    ListNode *fast = &dummy, *slow = &dummy;
    
    for (int i = 0; i <= n; i++) fast = fast->next;  // Advance n+1
    while (fast) { slow = slow->next; fast = fast->next; }
    slow->next = slow->next->next;
    return dummy.next;
}
```

| Time: O(N) | Space: O(1) — one pass |

---

## Problem 5: Copy List with Random Pointer (LC #138) ⭐⭐⭐⭐⭐

**Frequency:** Very frequently asked at Google

### Problem
Deep copy a linked list where each node has a next and a random pointer.

### Intuition
> "HashMap: original node → cloned node. Two passes: first create all clones, second set next/random pointers."

```
╔══════════════════════════════════════════════════════════════╗
║  WHY HashMap approach works:                                 ║
║                                                              ║
║  Random pointers can point to ANY node (even forward).      ║
║  We need all clones to EXIST before we can set pointers.    ║
║                                                              ║
║  Alternative O(1) space: Interleave old and new nodes,      ║
║  then set random, then separate the two lists.              ║
╚══════════════════════════════════════════════════════════════╝
```

### Approach 1: HashMap O(N) space
```cpp
Node* copyRandomList(Node* head) {
    if (!head) return nullptr;
    unordered_map<Node*, Node*> cloned;
    
    Node* curr = head;
    while (curr) { cloned[curr] = new Node(curr->val); curr = curr->next; }
    
    curr = head;
    while (curr) {
        cloned[curr]->next   = cloned[curr->next];
        cloned[curr]->random = cloned[curr->random];
        curr = curr->next;
    }
    return cloned[head];
}
```

### Approach 2: Interleaving O(1) space ⭐
```cpp
Node* copyRandomList(Node* head) {
    if (!head) return nullptr;
    
    // Step 1: A→B→C  becomes  A→A'→B→B'→C→C'
    Node* curr = head;
    while (curr) {
        Node* copy = new Node(curr->val);
        copy->next = curr->next;
        curr->next = copy;
        curr = copy->next;
    }
    
    // Step 2: Set random pointers
    curr = head;
    while (curr) {
        if (curr->random) curr->next->random = curr->random->next;
        curr = curr->next->next;
    }
    
    // Step 3: Separate the two lists
    Node dummy(0); Node* tail = &dummy;
    curr = head;
    while (curr) {
        tail->next = curr->next;
        tail = tail->next;
        curr->next = tail->next;
        curr = curr->next;
    }
    return dummy.next;
}
```

| Approach | Time | Space |
|----------|------|-------|
| HashMap | O(N) | O(N) |
| Interleaving | O(N) | O(1) ⭐ |

---

## Problem 6: Sort List (LC #148) ⭐⭐⭐⭐

### Intuition
> "Merge Sort on linked list. (1) Find middle with slow/fast pointers. (2) Split into two halves. (3) Recursively sort each. (4) Merge. O(N log N) time, O(log N) stack space."

```cpp
ListNode* sortList(ListNode* head) {
    if (!head || !head->next) return head;
    
    // Find middle
    ListNode *slow = head, *fast = head->next;
    while (fast && fast->next) { slow = slow->next; fast = fast->next->next; }
    
    ListNode* mid = slow->next;
    slow->next = nullptr;  // Split
    
    ListNode* left = sortList(head);
    ListNode* right = sortList(mid);
    return merge(left, right);
}

ListNode* merge(ListNode* l1, ListNode* l2) {
    ListNode dummy(0); ListNode* tail = &dummy;
    while (l1 && l2) {
        if (l1->val <= l2->val) { tail->next = l1; l1 = l1->next; }
        else { tail->next = l2; l2 = l2->next; }
        tail = tail->next;
    }
    tail->next = l1 ? l1 : l2;
    return dummy.next;
}
```

| Time: O(N log N) | Space: O(log N) stack |

**Follow-up:** Can you do O(1) space? → Bottom-up merge sort (skip splitting, merge windows of 1, 2, 4, 8...)

---

## Problem 7: Add Two Numbers (LC #2) ⭐⭐⭐

### Problem
Two numbers stored in REVERSE order as linked lists. Return their sum as a linked list.

**Example:**
```
Input:  [2,4,3] + [5,6,4]    (342 + 465 = 807)
Output: [7,0,8]
```

```cpp
ListNode* addTwoNumbers(ListNode* l1, ListNode* l2) {
    ListNode dummy(0); ListNode* tail = &dummy;
    int carry = 0;
    
    while (l1 || l2 || carry) {
        int sum = carry;
        if (l1) { sum += l1->val; l1 = l1->next; }
        if (l2) { sum += l2->val; l2 = l2->next; }
        carry = sum / 10;
        tail->next = new ListNode(sum % 10);
        tail = tail->next;
    }
    return dummy.next;
}
```

---

## Problem 8: Intersection of Two Linked Lists (LC #160) ⭐⭐⭐

### Intuition
> "Both pointers travel the same total distance (A + B). When they switch to the other list, they're guaranteed to meet at intersection (or both reach null if no intersection)."

```
╔══════════════════════════════════════════════════════════════╗
║  List A: a1 → a2 → c1 → c2 → c3                           ║
║  List B: b1 → b2 → b3 → c1 → c2 → c3                      ║
║                                                              ║
║  pA: a1→a2→c1→c2→c3→b1→b2→b3→[c1]                        ║
║  pB: b1→b2→b3→c1→c2→c3→a1→a2→[c1]                        ║
║       Both travel len(A) + len(B) before meeting at c1      ║
╚══════════════════════════════════════════════════════════════╝
```

```cpp
ListNode* getIntersectionNode(ListNode* headA, ListNode* headB) {
    ListNode *pA = headA, *pB = headB;
    while (pA != pB) {
        pA = pA ? pA->next : headB;
        pB = pB ? pB->next : headA;
    }
    return pA;
}
```

| Time: O(M+N) | Space: O(1) |

---

## Problem 9: Reorder List (LC #143) ⭐⭐⭐⭐

### Problem
Reorder: L0 → L1 → ... → Ln  becomes  L0 → Ln → L1 → Ln-1 → ...

**Example:**
```
Input:  1 → 2 → 3 → 4 → 5
Output: 1 → 5 → 2 → 4 → 3
```

### Intuition
> "Three steps: (1) Find middle. (2) Reverse second half. (3) Interleave first and reversed second half."

```cpp
void reorderList(ListNode* head) {
    if (!head || !head->next) return;
    
    // Step 1: Find middle
    ListNode *slow = head, *fast = head;
    while (fast->next && fast->next->next) { slow = slow->next; fast = fast->next->next; }
    
    // Step 2: Reverse second half
    ListNode *prev = nullptr, *curr = slow->next;
    slow->next = nullptr;
    while (curr) { ListNode* next = curr->next; curr->next = prev; prev = curr; curr = next; }
    
    // Step 3: Interleave
    ListNode *l1 = head, *l2 = prev;
    while (l2) {
        ListNode *next1 = l1->next, *next2 = l2->next;
        l1->next = l2; l2->next = next1;
        l1 = next1; l2 = next2;
    }
}
```

---

## Problem 10: LRU Cache (LC #146) — Linked List Component ⭐⭐⭐⭐⭐

*Note: Full solution in `06_Design_Stack_Heap.md`. This highlights the linked list aspect.*

### Why Doubly Linked List Enables O(1) LRU:

```
╔══════════════════════════════════════════════════════════════════╗
║  Operations needed for LRU eviction:                            ║
║  1. Move any node to front (mark as MRU): O(1)                 ║
║  2. Remove from back (evict LRU): O(1)                         ║
║  3. Remove from middle (when key re-accessed): O(1)            ║
║                                                                  ║
║  Singly LL: remove from middle needs O(N) scan for prev node   ║
║  Doubly LL: node stores prev → remove is O(1)                  ║
║                                                                  ║
║  HashMap(key → Node*) gives O(1) access to any node directly   ║
║  COMBINATION: O(1) get + O(1) put (amortized)                  ║
╚══════════════════════════════════════════════════════════════════╝
```

**Bonus — Reverse Linked List in K-Groups (LC #25) ⭐⭐⭐⭐⭐**

```cpp
ListNode* reverseKGroup(ListNode* head, int k) {
    // Check if k nodes exist
    ListNode* curr = head;
    int count = 0;
    while (curr && count < k) { curr = curr->next; count++; }
    if (count < k) return head;  // Less than k nodes left
    
    // Reverse k nodes
    ListNode *prev = nullptr, *node = head;
    for (int i = 0; i < k; i++) {
        ListNode* next = node->next;
        node->next = prev;
        prev = node;
        node = next;
    }
    // head is now the tail of reversed group; recurse for rest
    head->next = reverseKGroup(curr, k);
    return prev;
}
```

---

## 🧠 Linked List Pattern Summary

| Problem | Key Pattern |
|---------|-------------|
| Reverse LL | Three-pointer iterative |
| Find middle | Slow/fast (fast reaches end, slow at middle) |
| Cycle detection | Floyd's — two speeds meet in cycle |
| Cycle start | Floyd's Phase 2 — math proof |
| Nth from end | Two pointers, n apart |
| Merge sorted | Dummy head + advance smaller |
| Intersection | Equal path lengths (A+B) |
| Deep copy | HashMap or interleaving |
| Sort | Merge sort (find middle + recurse) |
