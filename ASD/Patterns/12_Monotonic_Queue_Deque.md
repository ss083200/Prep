# 12 — Monotonic Queue / Deque

> **Recognize me when:** you need the **max or min of every sliding window** (or a window-constrained running extreme) in O(n). Brute force recomputes each window in O(nk); a monotonic deque maintains the answer in **O(n)** total — each element enters and leaves the deque once.

---

## The Idea

Keep a **double-ended queue** of indices whose values are monotonic. For a sliding-window **maximum**, keep the deque **decreasing**: the front is always the current window's max. Two maintenance rules:

1. **Pop the back** while it's smaller than the incoming element (it can never be a future max while the new, larger, more-recent element exists).
2. **Pop the front** if it has slid out of the window.

```mermaid
flowchart LR
    note["Deque holds indices, values DECREASING front→back.<br/>Front = window max. New bigger element kills smaller backs."]
```

```mermaid
flowchart TD
    In["element a[i] arrives"] --> B["pop back while a[back] <= a[i]"]
    B --> P["push i to back"]
    P --> F["pop front if front <= i - k (out of window)"]
    F --> R["if window formed: record a[front] as window max"]
```

---

## Template — Sliding Window Maximum (LC #239)

```cpp
vector<int> maxSlidingWindow(vector<int>& a, int k) {
    deque<int> dq;                       // indices, values decreasing
    vector<int> res;
    for (int i = 0; i < (int)a.size(); i++) {
        // 1. maintain decreasing order
        while (!dq.empty() && a[dq.back()] <= a[i]) dq.pop_back();
        dq.push_back(i);
        // 2. drop indices outside the window
        if (dq.front() <= i - k) dq.pop_front();
        // 3. record once the first full window is reached
        if (i >= k - 1) res.push_back(a[dq.front()]);
    }
    return res;
}
```

> **Front = answer:** because the deque is kept decreasing, the front index always holds the window's maximum. For a sliding-window **minimum**, flip the comparison to keep it increasing (`a[dq.back()] >= a[i]`).

---

## Why Not a Heap?

A max-heap also gives window maxima but in O(n log k) and needs lazy deletion of stale entries. The deque is O(n) and simpler when the window slides by exactly one each step.

| Approach | Time | Notes |
|---|---|---|
| Brute force | O(nk) | recompute each window |
| Max-heap | O(n log k) | needs stale-entry handling |
| **Monotonic deque** | **O(n)** | each index pushed/popped once |

---

## Generalization — Constrained Subarray DP

The deque also optimizes DP transitions of the form `dp[i] = a[i] + max(dp[j])` for `j` in a window `[i-k, i-1]` (e.g. **Jump Game VI**, **Constrained Subsequence Sum**, LC #1696/#1425). The deque holds candidate `dp[j]` values, kept decreasing, so the best reachable predecessor is at the front in O(1).

```cpp
// Constrained Subsequence Sum (LC #1425): max sum subsequence,
// consecutive picks at most k apart.
int constrainedSubsetSum(vector<int>& nums, int k) {
    int n = nums.size();
    vector<long long> dp(n);
    deque<int> window;  // indices of candidates, dp values kept in decreasing order
    long long bestSum = LLONG_MIN;

    for (int i = 0; i < n; i++) {
        // Remove elements that have slid out of the window [i-k, i-1]
        if (!window.empty() && window.front() < i - k) {
            window.pop_front();
        }

        // Best predecessor value in window (or 0 if better to start fresh)
        long long bestPredecessor = 0;
        if (!window.empty()) {
            bestPredecessor = max(0LL, dp[window.front()]);
        }

        dp[i] = nums[i] + bestPredecessor;
        bestSum = max(bestSum, dp[i]);

        // Maintain decreasing order: remove smaller dp values from back
        while (!window.empty() && dp[window.back()] <= dp[i]) {
            window.pop_back();
        }
        window.push_back(i);
    }

    return bestSum;
}
```

---

## Recognition Signals

- "Maximum/minimum of every window of size k."
- "Sliding window median" → two heaps instead (see [Two Heaps](29_Two_Heaps.md)).
- DP where `dp[i]` depends on `max/min(dp[j])` over a bounded preceding window.
- "Shortest subarray with sum ≥ K" (LC #862) → monotonic deque on prefix sums.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Sliding Window Maximum (LC #239) | Hard | Decreasing deque |
| Shortest Subarray with Sum ≥ K (LC #862) | Hard | Deque on prefix sums |
| Jump Game VI (LC #1696) | Medium | DP + deque |
| Constrained Subsequence Sum (LC #1425) | Hard | DP + deque |
| Sliding Window Minimum | Medium | Increasing deque |

---

## Related Files
- Patterns: [Monotonic Stack](11_Monotonic_Stack.md), [Sliding Window](02_Sliding_Window.md), [Two Heaps](29_Two_Heaps.md)
- Concepts: [Stacks & Queues](../Concepts/Stacks_and_Queues.md)
- Problems: [Queue](../Problems/Queue/README.md)
