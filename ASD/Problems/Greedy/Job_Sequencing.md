# Job Sequencing — GFG

**Pattern:** Greedy + DSU  
**Difficulty:** Hard  
**Companies:** Amazon, De Shaw  
**Link:** [GeeksforGeeks](https://www.geeksforgeeks.org/problems/job-sequencing-problem-1587115620/1)

---

## Problem Statement

Given N jobs with deadlines and profits, each job takes 1 unit of time. Schedule jobs to maximize profit (each job must finish by its deadline).

### Examples

```
Input: jobs=[(1,4,20),(2,1,10),(3,1,40),(4,1,30)]  (id, deadline, profit)
Output: 2 jobs, profit=60 (job3 at slot 1, job1 at slot 4...wait)
Actually: job3(deadline=1,profit=40) at slot1, job1(deadline=4,profit=20) at slot4 → not standard
Correct: sort by profit desc, greedily assign latest free slot ≤ deadline
```

---

## 🔑 Hook
> "Sort by profit descending. For each job, assign it to the latest available slot ≤ its deadline. Use DSU for O(α(N)) slot finding."

---

## Approach 1 — Sort + Linear Scan — O(N × D)

```cpp
pair<int,int> jobSequencing(vector<array<int,3>>& jobs) {
    // Sort by profit descending
    sort(jobs.begin(), jobs.end(), [](auto& a, auto& b) {
        return a[2] > b[2];
    });
    
    int maxDeadline = 0;
    for (auto& j : jobs) maxDeadline = max(maxDeadline, j[1]);
    
    vector<bool> slot(maxDeadline + 1, false);
    int count = 0, profit = 0;
    
    for (auto& [id, deadline, p] : jobs) {
        // Find latest free slot <= deadline
        for (int s = deadline; s >= 1; s--) {
            if (!slot[s]) {
                slot[s] = true;
                count++;
                profit += p;
                break;
            }
        }
    }
    
    return {count, profit};
}
```

| Time | Space |
|------|-------|
| O(N × D) | O(D) |

---

## Approach 2 — DSU for Slot Finding — O(N log N + N × α(D)) ⭐

```cpp
vector<int> parent;

int find(int x) {
    return parent[x] == x ? x : parent[x] = find(parent[x]);
}

pair<int,int> jobSequencing(vector<array<int,3>>& jobs) {
    sort(jobs.begin(), jobs.end(), [](auto& a, auto& b) {
        return a[2] > b[2];
    });
    
    int maxD = 0;
    for (auto& j : jobs) maxD = max(maxD, j[1]);
    
    parent.resize(maxD + 1);
    iota(parent.begin(), parent.end(), 0);  // parent[i] = i
    
    int count = 0, profit = 0;
    
    for (auto& [id, deadline, p] : jobs) {
        int slot = find(deadline);  // Find latest free slot ≤ deadline
        if (slot > 0) {
            parent[slot] = slot - 1;  // Mark slot used, point to previous
            count++;
            profit += p;
        }
    }
    
    return {count, profit};
}
```

| Time | Space |
|------|-------|
| O(N log N + N × α(D)) ≈ O(N log N) | O(D) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Linear scan | O(N × D) | O(D) | Simple |
| DSU | O(N log N) | O(D) | Amortized near-O(1) slot find |

## Related Patterns
- [Greedy General](../../Patterns/36_Greedy_General.md)
- [Union Find / DSU](../../Patterns/21_Union_Find_DSU.md)
