# Merge K Sorted Lists — LC #23

**Pattern:** K-Way Merge / Heap  
**Difficulty:** Hard  
**Companies:** Amazon, Google, Meta, Microsoft, Apple  
**Link:** [LeetCode #23](https://leetcode.com/problems/merge-k-sorted-lists/)

---

## Problem Statement

You are given an array of `k` linked-lists `lists`, each linked-list is sorted in ascending order.

Merge all the linked-lists into one sorted linked-list and return it.

### Examples

**Example 1:**
```
Input:  lists = [[1,4,5],[1,3,4],[2,6]]
Output: [1,1,2,3,4,4,5,6]
```

```
list 0: [1] → [4] → [5]
list 1: [1] → [3] → [4]
list 2: [2] → [6]

merged: [1] → [1] → [2] → [3] → [4] → [4] → [5] → [6]
```

**Example 2:**
```
Input:  lists = []
Output: []
```

### Constraints
- `k == lists.length`
- `0 <= k <= 10^4`
- `0 <= lists[i].length <= 500`
- `-10^4 <= lists[i][j] <= 10^4`
- Each `lists[i]` is sorted in ascending order.
- Sum of all `lists[i].length` ≤ `10^4`

---

## Intuition

> **🔑 Hook: "Min-heap always gives you the smallest head among k lists — pop it, push its successor"**

We have k sorted lists. At each step, the next element in the merged result is the **smallest** current head among all k lists. A min-heap gives us that in O(log k).

```
╔═══════════════════════════════════════════════════════════════╗
║  MIN-HEAP K-WAY MERGE                                        ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  lists[0]: [1] → [4] → [5]                                  ║
║  lists[1]: [1] → [3] → [4]                                  ║
║  lists[2]: [2] → [6]                                         ║
║                                                               ║
║  Min-Heap (stores current head of each list):                 ║
║  Initial: {1, 1, 2}  (heads of all 3 lists)                  ║
║                                                               ║
║  Pop min=1 (list 0), push its next=4:  heap={1, 2, 4}        ║
║  Pop min=1 (list 1), push its next=3:  heap={2, 4, 3}        ║
║  Pop min=2 (list 2), push its next=6:  heap={3, 4, 6}        ║
║  Pop min=3 (list 1), push its next=4:  heap={4, 4, 6}        ║
║  Pop min=4 (list 0), push its next=5:  heap={4, 6, 5}        ║
║  Pop min=4 (list 1), no next:          heap={5, 6}           ║
║  Pop min=5 (list 0), no next:          heap={6}              ║
║  Pop min=6 (list 2), no next:          heap={}               ║
║                                                               ║
║  Result: 1 → 1 → 2 → 3 → 4 → 4 → 5 → 6 ✓                  ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

### Alternative: Divide & Conquer

Instead of a heap, pair up lists and merge them two at a time, like a tournament bracket:

```
  Round 1: merge(list0, list2), merge(list1, ___)  → 2 lists
  Round 2: merge(result0, result1)                  → 1 list
  
  Same O(N log k) but avoids heap overhead.
```

---

## Approach 1: Min-Heap — O(N log k) time, O(k) space

```cpp
ListNode* mergeKLists(vector<ListNode*>& lists) {
    // Min-heap: compare by node value
    auto cmp = [](ListNode* a, ListNode* b) {
        return a->val > b->val;  // Greater = min-heap in C++ priority_queue
    };
    priority_queue<ListNode*, vector<ListNode*>, decltype(cmp)> pq(cmp);
    
    // Push the head of each non-empty list into the heap
    for (auto* l : lists) {
        if (l) pq.push(l);  // Only push non-null heads
    }
    
    ListNode dummy(0);
    ListNode* tail = &dummy;  // Build result with tail pointer
    
    while (!pq.empty()) {
        ListNode* node = pq.top();  // Get smallest current head
        pq.pop();
        
        tail->next = node;          // Append to result
        tail = tail->next;
        
        if (node->next) {           // Push this node's successor
            pq.push(node->next);
        }
    }
    
    return dummy.next;
}
```

---

## Approach 2: Divide & Conquer — O(N log k) time, O(1) space

```cpp
class Solution {
public:
    ListNode* mergeKLists(vector<ListNode*>& lists) {
        if (lists.empty()) return nullptr;
        int n = lists.size();
        
        // Repeatedly merge pairs until only one list remains
        while (n > 1) {
            for (int i = 0; i < n / 2; i++) {
                // Merge list[i] with its mirror partner list[n-1-i]
                lists[i] = mergeTwoLists(lists[i], lists[n - 1 - i]);
            }
            n = (n + 1) / 2;  // Halve the number of lists (round up)
        }
        
        return lists[0];
    }
    
private:
    ListNode* mergeTwoLists(ListNode* l1, ListNode* l2) {
        ListNode dummy(0);
        ListNode* tail = &dummy;
        while (l1 && l2) {
            if (l1->val <= l2->val) { tail->next = l1; l1 = l1->next; }
            else { tail->next = l2; l2 = l2->next; }
            tail = tail->next;
        }
        tail->next = l1 ? l1 : l2;
        return dummy.next;
    }
};
```

---

## Dry Run — Min-Heap Visual

```
Input: lists = [[1,4,5], [1,3,4], [2,6]]

┌────────────────────────────────────────────────────────────┐
│ Initial heap: push heads [1], [1], [2]                      │
│ Heap state: {1(list0), 1(list1), 2(list2)}                  │
│                                                             │
│ Step 1: pop 1(list0), result=[1], push 4                    │
│   heap: {1(l1), 2(l2), 4(l0)}                              │
│                                                             │
│ Step 2: pop 1(list1), result=[1,1], push 3                  │
│   heap: {2(l2), 3(l1), 4(l0)}                              │
│                                                             │
│ Step 3: pop 2(list2), result=[1,1,2], push 6                │
│   heap: {3(l1), 4(l0), 6(l2)}                              │
│                                                             │
│ Step 4: pop 3(list1), result=[1,1,2,3], push 4              │
│   heap: {4(l0), 4(l1), 6(l2)}                              │
│                                                             │
│ Step 5: pop 4(list0), result=[1,1,2,3,4], push 5            │
│   heap: {4(l1), 5(l0), 6(l2)}                              │
│                                                             │
│ Step 6: pop 4(list1), result=[1,1,2,3,4,4], no next         │
│   heap: {5(l0), 6(l2)}                                     │
│                                                             │
│ Step 7: pop 5(list0), result=[1,1,2,3,4,4,5], no next       │
│   heap: {6(l2)}                                             │
│                                                             │
│ Step 8: pop 6(list2), result=[1,1,2,3,4,4,5,6], no next     │
│   heap: {}                                                  │
│                                                             │
│ Return: [1]→[1]→[2]→[3]→[4]→[4]→[5]→[6] ✓                  │
└────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Min-Heap | O(N log k) | O(k) | Heap holds at most k elements |
| Divide & Conquer | O(N log k) | O(1)* | *O(log k) if recursive |
| Brute Force (merge one-by-one) | O(Nk) | O(1) | k-1 merge passes |

Where N = total number of nodes across all lists, k = number of lists.

---

## Similar Problems
- [Merge Two Sorted Lists (LC #21)](https://leetcode.com/problems/merge-two-sorted-lists/) — base case
- [Ugly Number II (LC #264)](https://leetcode.com/problems/ugly-number-ii/) — multi-way merge concept
- [Smallest Range Covering Elements from K Lists (LC #632)](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/)

## Related Patterns
- [K-Way Merge](../../Patterns/12_K_Way_Merge.md)
- [Heap / Priority Queue](../../Patterns/28_Heap_Top_K.md)
