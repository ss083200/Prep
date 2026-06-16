# IPO — LC #502

**Pattern:** Greedy + Two Heaps  
**Difficulty:** Hard  
**Companies:** Amazon, Google  
**Link:** [LeetCode #502](https://leetcode.com/problems/ipo/)

---

## Problem Statement

Given `k` projects you can do, each with capital requirement and profit. Starting with capital `w`, maximize final capital. Must finish one project before starting next.

### Examples

```
Input: k=2, w=0, profits=[1,2,3], capital=[0,1,1]
Output: 4  (do project0 profit=1 → w=1, then project2 profit=3 → w=4)
```

---

## 🔑 Hook
> "Two heaps: min-heap on capital (unlock projects), max-heap on profit (pick best). Unlock all affordable projects, then greedily pick highest profit."

---

## Approach 1 — Brute Force — O(K × N)

Each round, scan all projects to find best affordable one.

---

## Approach 2 — Sort + Max-Heap — O(N log N) ⭐

```cpp
int findMaximizedCapital(int k, int w, vector<int>& profits, vector<int>& capital) {
    int n = profits.size();
    vector<int> idx(n);
    iota(idx.begin(), idx.end(), 0);
    sort(idx.begin(), idx.end(), [&](int a, int b) {
        return capital[a] < capital[b];
    });
    
    priority_queue<int> maxProfit;  // Max-heap of available profits
    int ptr = 0;
    
    for (int i = 0; i < k; i++) {
        // Unlock all projects we can now afford
        while (ptr < n && capital[idx[ptr]] <= w) {
            maxProfit.push(profits[idx[ptr]]);
            ptr++;
        }
        
        if (maxProfit.empty()) break;  // No affordable projects
        
        w += maxProfit.top();  // Do most profitable
        maxProfit.pop();
    }
    
    return w;
}
```

| Time | Space |
|------|-------|
| O(N log N + K log N) | O(N) |

---

## Complexity Summary

| Approach | Time | Space |
|----------|------|-------|
| Brute force | O(K × N) | O(N) |
| Sort + Heap | O(N log N) | O(N) |

## Related Patterns
- [Greedy General](../../Patterns/36_Greedy_General.md)
- [Two Heaps](../../Patterns/29_Two_Heaps.md)
