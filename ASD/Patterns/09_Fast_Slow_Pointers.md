# 09 — Fast & Slow Pointers (Floyd's Tortoise and Hare)

> **Recognize me when:** you need to detect a **cycle**, find a **cycle's start**, locate the **middle** of a linked list, or find a **repeated state** in a sequence of function iterations — all in **O(1) extra space**. Brute force uses a hash set (O(n) space); two pointers at different speeds need none.

---

## The Idea

Move `slow` one step and `fast` two steps. In a cycle, `fast` laps `slow` and they collide. With no cycle, `fast` reaches the end.

```mermaid
flowchart LR
    A((1)) --> B((2)) --> C((3)) --> D((4)) --> E((5))
    E --> C
    note["slow +1, fast +2. Inside the loop fast gains 1 step/iteration on slow → they meet."]
```

---

## Cycle Detection (LC #141)

```cpp
bool hasCycle(ListNode* head) {
    ListNode *slow = head, *fast = head;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) return true;    // collision → cycle
    }
    return false;                          // fast hit null → no cycle
}
```

---

## Finding the Cycle Start (LC #142)

After the meeting point, reset one pointer to `head` and advance **both one step at a time**; they meet at the cycle's entrance.

```cpp
ListNode* detectCycle(ListNode* head) {
    ListNode *slow = head, *fast = head;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) {                       // phase 1: find meeting point
            ListNode* p = head;
            while (p != slow) {                   // phase 2: find entrance
                p = p->next;
                slow = slow->next;
            }
            return p;
        }
    }
    return nullptr;
}
```

```mermaid
flowchart LR
    note["Let L = dist to cycle start, C = cycle length.<br/>At meeting, slow travelled L+k, fast 2(L+k) ⇒ extra L+k is a multiple of C.<br/>So walking L from head and L from meeting both land on the cycle start."]
```

> **The math:** distance from head to cycle start equals distance from the meeting point to the cycle start (mod cycle length). That's why resetting one pointer to head and stepping both by 1 converges at the entrance.

---

## Finding the Middle (LC #876)

When `fast` reaches the end, `slow` is at the middle.

```cpp
ListNode* middleNode(ListNode* head) {
    ListNode *slow = head, *fast = head;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
    }
    return slow;                           // for even length → second middle
}
```

---

## Beyond Lists — Happy Number (LC #202) & Find Duplicate (LC #287)

The technique works on **any deterministic next-state function**, not just linked lists:

```cpp
// Happy Number: next = sum of squares of digits; cycle ≠ 1 means unhappy
bool isHappy(int n) {
    auto getNext = [](int num) {
        int sumOfSquares = 0;
        while (num > 0) {
            int digit = num % 10;
            sumOfSquares += digit * digit;
            num /= 10;
        }
        return sumOfSquares;
    };

    int slow = n, fast = getNext(n);
    while (fast != 1 && slow != fast) {
        slow = getNext(slow);
        fast = getNext(getNext(fast));
    }
    return fast == 1;
}
```

> **Find the Duplicate Number (LC #287):** treat `a[i]` as a "next pointer" (`i → a[i]`). A duplicate value creates a cycle; Floyd's finds its entrance = the duplicate, in O(1) space without modifying the array.

---

## Recognition Signals

- "Detect a cycle / find where the cycle begins" in a linked list.
- "Find the middle node" in one pass.
- "Determine if a sequence eventually repeats" (happy number, function iteration).
- "Find the duplicate" when values map indices to indices.
- Required **O(1) space** (no hash set allowed).

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Middle of the Linked List (LC #876) | Easy | Middle |
| Linked List Cycle (LC #141) | Easy | Detection |
| Happy Number (LC #202) | Easy | State cycle |
| Linked List Cycle II (LC #142) | Medium | Cycle start |
| Find the Duplicate Number (LC #287) | Medium | Index-as-pointer cycle |
| Palindrome Linked List (LC #234) | Easy | Middle + reverse |
| Reorder List (LC #143) | Medium | Middle + reverse + merge |

---

## Related Files
- Patterns: [In-Place LL Reversal](10_In_Place_LL_Reversal.md), [Cyclic Sort](05_Cyclic_Sort.md)
- Concepts: [Linked Lists](../Concepts/Linked_Lists.md)
- Problems: [Linked Lists](../Problems/Linked_Lists/README.md)
