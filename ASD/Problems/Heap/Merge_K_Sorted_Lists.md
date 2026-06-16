# Merge K Sorted Lists — LC #23

**Pattern:** Heap / Divide and Conquer  
**Difficulty:** Hard  
**Companies:** Amazon, Meta, Google, Microsoft, Apple  
**Link:** [LeetCode #23](https://leetcode.com/problems/merge-k-sorted-lists/)

---

## Problem Statement

You are given an array of `k` linked-lists, each sorted in ascending order. Merge all into one sorted linked-list.

### Examples

```
Input: lists = [[1,4,5],[1,3,4],[2,6]]
Output: [1,1,2,3,4,4,5,6]
```

---

## 🔑 Core Intuition

> "Compare heads of all K lists, pick smallest, advance that list's pointer. Min-heap makes the 'pick smallest' O(log K) instead of O(K)."

---

## Approach 1 — Brute Force (Collect + Sort) — O(N log N)

```cpp
ListNode* mergeKLists(vector<ListNode*>& lists) {
    vector<int> vals;
    for (auto list : lists)
        while (list) { vals.push_back(list->val); list = list->next; }
    
    sort(vals.begin(), vals.end());
    
    ListNode dummy(0);
    ListNode* curr = &dummy;
    for (int v : vals) { curr->next = new ListNode(v); curr = curr->next; }
    return dummy.next;
}
```

| Time | Space |
|------|-------|
| O(N log N) | O(N) |

---

## Approach 2 — Min-Heap — O(N log K) ⭐

```cpp
ListNode* mergeKLists(vector<ListNode*>& lists) {
    auto cmp = [](ListNode* a, ListNode* b) { return a->val > b->val; };
    priority_queue<ListNode*, vector<ListNode*>, decltype(cmp)> minHeap(cmp);
    
    // Push head of each non-empty list
    for (auto list : lists)
        if (list) minHeap.push(list);
    
    ListNode dummy(0);
    ListNode* curr = &dummy;
    
    while (!minHeap.empty()) {
        ListNode* smallest = minHeap.top(); minHeap.pop();
        curr->next = smallest;
        curr = curr->next;
        if (smallest->next) minHeap.push(smallest->next);
    }
    
    return dummy.next;
}
```

| Time | Space |
|------|-------|
| O(N log K) | O(K) heap |

---

## Approach 3 — Divide and Conquer — O(N log K)

**Intuition:** Merge lists pairwise (like merge sort). K lists → K/2 merges → K/4 → ... → 1.

```cpp
ListNode* mergeKLists(vector<ListNode*>& lists) {
    if (lists.empty()) return nullptr;
    return mergeDC(lists, 0, lists.size() - 1);
}

ListNode* mergeDC(vector<ListNode*>& lists, int lo, int hi) {
    if (lo == hi) return lists[lo];
    int mid = lo + (hi - lo) / 2;
    ListNode* left = mergeDC(lists, lo, mid);
    ListNode* right = mergeDC(lists, mid + 1, hi);
    return merge2(left, right);
}

ListNode* merge2(ListNode* a, ListNode* b) {
    ListNode dummy(0);
    ListNode* curr = &dummy;
    while (a && b) {
        if (a->val <= b->val) { curr->next = a; a = a->next; }
        else { curr->next = b; b = b->next; }
        curr = curr->next;
    }
    curr->next = a ? a : b;
    return dummy.next;
}
```

| Time | Space |
|------|-------|
| O(N log K) | O(log K) stack |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Collect + Sort | O(N log N) | O(N) | Simple but not optimal |
| Min-Heap | O(N log K) | O(K) | Optimal ⭐ |
| Divide & Conquer | O(N log K) | O(log K) | Best space |

---

## Similar Problems
- [Merge Two Sorted Lists (LC #21)](https://leetcode.com/problems/merge-two-sorted-lists/)
- [Smallest Range Covering K Lists (LC #632)](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/)
