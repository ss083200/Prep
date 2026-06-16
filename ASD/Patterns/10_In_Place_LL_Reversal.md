# 10 — In-Place Linked List Reversal

> **Recognize me when:** you must **reverse** a linked list (whole, a sublist, or in K-sized groups) **without extra space**. The brute-force copy-to-array approach is O(n) space; pointer rewiring does it in O(1) space with the classic three-pointer "dance."

---

## The Core Move — The Three-Pointer Dance

To reverse, repeatedly flip each node's `next` to point backward, carrying `prev`, `cur`, and a saved `next`.

```mermaid
flowchart LR
    note["nxt = cur->next  (save)<br/>cur->next = prev   (reverse the link)<br/>prev = cur         (advance prev)<br/>cur = nxt          (advance cur)"]
```

```mermaid
flowchart LR
    subgraph Before
    p1["prev=null"] x1["cur=1"] --> x2["2"] --> x3["3"]
    end
    subgraph After-one-step
    a1["1"] --> anull["null"]
    a2["prev=1, cur=2"]
    end
```

---

## Reverse Entire List (LC #206)

```cpp
ListNode* reverseList(ListNode* head) {
    ListNode* prev = nullptr;
    ListNode* cur = head;
    while (cur) {
        ListNode* nxt = cur->next;   // 1. save next
        cur->next = prev;            // 2. reverse pointer
        prev = cur;                  // 3. advance prev
        cur = nxt;                   // 4. advance cur
    }
    return prev;                     // new head
}
```

Recursive form (O(n) stack):

```cpp
ListNode* reverseRec(ListNode* head) {
    if (!head || !head->next) return head;
    ListNode* newHead = reverseRec(head->next);
    head->next->next = head;         // make the next node point back
    head->next = nullptr;
    return newHead;
}
```

---

## Reverse a Sublist [left, right] (LC #92)

Use a **dummy node** so reversing from position 1 has no special case. Walk to the node before `left`, then splice a reversed segment back in.

```cpp
ListNode* reverseBetween(ListNode* head, int left, int right) {
    ListNode dummy(0); dummy.next = head;
    ListNode* prev = &dummy;
    for (int i = 0; i < left - 1; i++) prev = prev->next;  // node before 'left'
    ListNode* cur = prev->next;
    for (int i = 0; i < right - left; i++) {               // head-insertion
        ListNode* nxt = cur->next;
        cur->next = nxt->next;
        nxt->next = prev->next;
        prev->next = nxt;
    }
    return dummy.next;
}
```

```mermaid
flowchart LR
    note["Repeatedly take the node after 'cur' and move it to the front of the segment.<br/>'prev' anchors the segment start; 'cur' stays as the tail."]
```

> **Dummy node trick:** prepend a sentinel so operations touching the real head (reverse from position 1, delete head) don't need a special branch. Return `dummy.next`.

---

## Reverse in K-Groups (LC #25)

Reverse each consecutive block of K nodes; leftover tail (< K) stays as-is.

```cpp
ListNode* reverseKGroup(ListNode* head, int k) {
    // check there are at least k nodes
    ListNode* node = head;
    for (int i = 0; i < k; i++) {
        if (!node) return head;      // fewer than k → leave unchanged
        node = node->next;
    }
    // reverse first k nodes
    ListNode* prev = reverseKGroup(node, k);   // recursively handle the rest
    ListNode* cur = head;
    for (int i = 0; i < k; i++) {
        ListNode* nxt = cur->next;
        cur->next = prev;
        prev = cur;
        cur = nxt;
    }
    return prev;                     // new head of this group
}
```

```mermaid
flowchart TD
    Check{"≥ k nodes remaining?"}
    Check -->|no| Keep["return head unchanged"]
    Check -->|yes| Rev["reverse k nodes, recurse on remainder, link"]
```

---

## Recognition Signals

- "Reverse the linked list" (whole / between positions / in K-groups).
- "Reorder list" / "swap nodes in pairs" → localized reversal.
- "Palindrome linked list" → reverse second half, compare.
- "Add two numbers stored in forward order" → reverse, add, reverse back.
- Required **O(1) space** (no array copy).

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Reverse Linked List (LC #206) | Easy | Whole list |
| Swap Nodes in Pairs (LC #24) | Medium | K=2 groups |
| Reverse Linked List II (LC #92) | Medium | Sublist + dummy |
| Reorder List (LC #143) | Medium | Middle + reverse + merge |
| Rotate List (LC #61) | Medium | Find tail, relink |
| Reverse Nodes in k-Group (LC #25) | Hard | K-group |

---

## Related Files
- Patterns: [Fast & Slow Pointers](09_Fast_Slow_Pointers.md)
- Concepts: [Linked Lists](../Concepts/Linked_Lists.md)
- Problems: [Linked Lists](../Problems/Linked_Lists/README.md)
