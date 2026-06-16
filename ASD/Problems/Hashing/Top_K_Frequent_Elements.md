# Top K Frequent Elements — LC #347

**Pattern:** Hash Map + Heap / Bucket Sort  
**Difficulty:** Medium  
**Companies:** Amazon, Meta, Google  
**Link:** [LeetCode #347](https://leetcode.com/problems/top-k-frequent-elements/)

---

## Problem Statement

Given an integer array `nums` and an integer `k`, return *the `k` most frequent elements*. You may return the answer in **any order**.

### Examples

**Example 1:**
```
Input: nums = [1,1,1,2,2,3], k = 2
Output: [1,2]
Explanation: 1 appears 3 times, 2 appears 2 times.
```

**Example 2:**
```
Input: nums = [1], k = 1
Output: [1]
```

### Constraints
- `1 <= nums.length <= 10⁵`
- `-10⁴ <= nums[i] <= 10⁴`
- `k` is in the range `[1, number of unique elements]`.
- The answer is **guaranteed to be unique**.

*Follow up:* Your algorithm's time complexity must be better than `O(n log n)`.

---

## Intuition

> **🔑 Hook: "Count first, then keep only the top k."**
> Step 1 is always the same: a frequency map. Step 2 is selecting the `k` biggest counts. Two classic ways: a **min-heap of size k** (O(N log k)) or **bucket sort by frequency** (O(N), since counts can't exceed N).

```
nums = [1,1,1,2,2,3]
freq  = {1:3, 2:2, 3:1}

Bucket sort by count (index = frequency):
 bucket[0] : -
 bucket[1] : [3]
 bucket[2] : [2]
 bucket[3] : [1]
          ↑ walk from the RIGHT (highest freq) collecting until we have k
          take 1 (freq3), take 2 (freq2) → [1,2] ✅
```

---

## Approach 1 — Min-Heap of size k, O(N log k)

> Keep only the k largest counts in a min-heap. The smallest of the top-k sits at the top; when the heap overflows, pop it.

```cpp
vector<int> topKFrequent(vector<int>& nums, int k) {
    unordered_map<int, int> freq;
    for (int x : nums) freq[x]++;                 // step 1: count

    // min-heap ordered by frequency (smallest freq on top)
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;
    for (auto& [num, cnt] : freq) {
        pq.push({cnt, num});
        if ((int)pq.size() > k) pq.pop();         // evict the least frequent
    }
    vector<int> res;
    while (!pq.empty()) { res.push_back(pq.top().second); pq.pop(); }
    return res;
}
```

## Approach 2 — Bucket Sort, O(N)

> A value's frequency is at most `n`, so index buckets by frequency and read from the high end.

```cpp
vector<int> topKFrequent(vector<int>& nums, int k) {
    unordered_map<int, int> freq;
    for (int x : nums) freq[x]++;

    vector<vector<int>> bucket(nums.size() + 1);  // bucket[f] = values with frequency f
    for (auto& [num, cnt] : freq) bucket[cnt].push_back(num);

    vector<int> res;
    for (int i = bucket.size() - 1; i >= 0 && (int)res.size() < k; i--)  // high freq first
        for (int x : bucket[i]) {
            res.push_back(x);
            if ((int)res.size() == k) break;       // got our k
        }
    return res;
}
```

### Dry Run (Bucket) — `nums=[1,1,1,2,2,3]`, `k=2`
```
freq={1:3,2:2,3:1}
bucket: [_, [3], [2], [1]]
i=3 → take 1 (res=[1])
i=2 → take 2 (res=[1,2], size==k) stop
return [1,2] ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Min-heap | O(N log k) | O(N) |
| Bucket sort | O(N) | O(N) |

---

## Similar Problems
- Top K Frequent Words (LC #692)
- Sort Characters By Frequency (LC #451)
- Kth Largest Element (LC #215)

---

## Related Patterns
- [Hashing](../../Patterns/05_Hashing.md)
- [Heap / Priority Queue](../../Patterns/28_Heap_Top_K.md)
