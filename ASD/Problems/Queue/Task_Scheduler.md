# Task Scheduler — LC #621

**Pattern:** Greedy + Queue / Math  
**Difficulty:** Medium  
**Companies:** Meta, Amazon, Google, Microsoft  
**Link:** [LeetCode #621](https://leetcode.com/problems/task-scheduler/)

---

## Problem Statement

Given array of tasks (chars) and cooldown n: same task must have at least n intervals between executions. Find minimum intervals to complete all tasks (can insert idle).

### Examples

```
Input: tasks=["A","A","A","B","B","B"], n=2
Output: 8  (A B _ A B _ A B)
```

---

## 🔑 Hook
> "Math approach: most frequent task defines the frame. Formula: (maxFreq-1)*(n+1) + countOfMaxFreq. Take max with total tasks (no idle needed case)."

---

## Approach 1 — Simulation with Max-Heap + Queue — O(N log 26)

```cpp
int leastInterval(vector<char>& tasks, int n) {
    vector<int> freq(26, 0);
    for (char t : tasks) freq[t - 'A']++;
    
    priority_queue<int> pq;  // Max-heap of remaining counts
    for (int f : freq) if (f > 0) pq.push(f);
    
    int time = 0;
    queue<pair<int,int>> cooldown;  // {remaining_count, available_at}
    
    while (!pq.empty() || !cooldown.empty()) {
        time++;
        
        if (!pq.empty()) {
            int cnt = pq.top() - 1; pq.pop();
            if (cnt > 0) cooldown.push({cnt, time + n});
        }
        
        if (!cooldown.empty() && cooldown.front().second == time) {
            pq.push(cooldown.front().first);
            cooldown.pop();
        }
    }
    return time;
}
```

| Time | Space |
|------|-------|
| O(N) (at most 26 in heap) | O(26) |

---

## Approach 2 — Math Formula — O(N) ⭐ OPTIMAL

```
Frame visualization (most frequent = A with freq 3, n=2):
A _ _ | A _ _ | A
^---^ = n+1 slots per frame
(maxFreq-1) frames + last partial frame

Last frame has `countOfMaxFreq` tasks.
```

```cpp
int leastInterval(vector<char>& tasks, int n) {
    vector<int> freq(26, 0);
    for (char t : tasks) freq[t - 'A']++;
    
    int maxFreq = *max_element(freq.begin(), freq.end());
    int countMax = count(freq.begin(), freq.end(), maxFreq);
    
    // Formula: (maxFreq-1) * (n+1) + countMax
    // But if many tasks fill all gaps, answer = total tasks
    int formulaResult = (maxFreq - 1) * (n + 1) + countMax;
    
    return max(formulaResult, (int)tasks.size());
}
```

| Time | Space |
|------|-------|
| O(N) | O(1) |

---

## Visual Dry Run

```
tasks = [A,A,A,B,B,B], n=2
maxFreq=3, countMax=2 (A and B both have freq 3)

Frame: A B _ | A B _ | A B
       (n+1=3)  (n+1=3)  (countMax=2)

Formula: (3-1)*(2+1) + 2 = 6 + 2 = 8 ✓
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Heap simulation | O(N) | O(1) | Simulates each time slot |
| Math | O(N) | O(1) | Direct formula, optimal |

## Related Patterns
- [Greedy](../../Patterns/36_Greedy_General.md)
- [Heap/Priority Queue](../../Patterns/28_Heap.md)
