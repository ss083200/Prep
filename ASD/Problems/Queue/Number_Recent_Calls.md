# Number of Recent Calls — LC #933

**Pattern:** Queue  
**Difficulty:** Easy  
**Companies:** Google  
**Link:** [LeetCode #933](https://leetcode.com/problems/number-of-recent-calls/)

---

## Problem Statement

Implement `RecentCounter` that counts number of requests in the past 3000 milliseconds (including the new request).

---

## 🔑 Hook
> "Queue: add new timestamp, pop expired ones (< t-3000). Queue size = answer."

---

## Optimal — Queue — O(1) amortized

```cpp
class RecentCounter {
    queue<int> q;
public:
    int ping(int t) {
        q.push(t);
        while (q.front() < t - 3000)
            q.pop();
        return q.size();
    }
};
```

| Time | Space |
|------|-------|
| O(1) amortized (each element popped once) | O(3000) = O(1) |

## Related Patterns
- [Sliding Window](../../Patterns/02_Sliding_Window.md)
