# IPO — LC #502

**Pattern:** Two Heaps / Greedy  
**Difficulty:** Hard  
**Companies:** Google, Amazon  
**Link:** [LeetCode #502](https://leetcode.com/problems/ipo/)

---

## Problem Statement

You have initial capital `w`. Pick at most `k` projects. Each project has profit and minimum capital needed. Maximize final capital.

### Examples

```
Input: k = 2, w = 0, profits = [1,2,3], capital = [0,1,1]
Output: 4
Explanation: Start with w=0, do project 0 (profit 1, need 0) → w=1
             Then do project 2 (profit 3, need 1) → w=4
```

---

## 🔑 Core Intuition

> "Greedy: at each step, among all affordable projects, pick the one with highest profit. Min-heap on capital to unlock projects, max-heap on profit to pick best."

---

## Approach — Two Heaps — O(N log N) ⭐

```cpp
int findMaximizedCapital(int k, int w, vector<int>& profits, vector<int>& capital) {
    int n = profits.size();
    
    // Pair (capital_needed, profit) sorted by capital
    vector<pair<int,int>> projects(n);
    for (int i = 0; i < n; i++) projects[i] = {capital[i], profits[i]};
    sort(projects.begin(), projects.end());
    
    priority_queue<int> maxProfit;  // Available projects' profits
    int idx = 0;
    
    for (int i = 0; i < k; i++) {
        // Unlock all projects we can now afford
        while (idx < n && projects[idx].first <= w) {
            maxProfit.push(projects[idx].second);
            idx++;
        }
        
        if (maxProfit.empty()) break;  // Can't afford any project
        
        w += maxProfit.top();  // Pick best available project
        maxProfit.pop();
    }
    
    return w;
}
```

| Time | Space |
|------|-------|
| O(N log N) | O(N) |

---

## Similar Problems
- [Find Median from Data Stream (LC #295)](https://leetcode.com/problems/find-median-from-data-stream/)
