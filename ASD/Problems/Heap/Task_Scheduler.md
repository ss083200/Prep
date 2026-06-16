# Task Scheduler — LC #621

**Pattern:** Heap / Greedy  
**Difficulty:** Medium  
**Companies:** Meta, Amazon, Google, Microsoft  
**Link:** [LeetCode #621](https://leetcode.com/problems/task-scheduler/)

---

## Problem Statement

Given tasks represented by characters and a cooldown interval `n`, find the minimum number of intervals needed to finish all tasks. Same tasks must have at least `n` intervals between them.

### Examples

```
Input: tasks = ["A","A","A","B","B","B"], n = 2
Output: 8
Explanation: A → B → idle → A → B → idle → A → B
```

---

## 🔑 Core Intuition

> "The most frequent task determines the answer. Think of it as creating 'frames' of size (n+1). The bottleneck = how many idle slots we need."

```
╔════════════════════════════════════════════════════════════╗
║  tasks = [A,A,A,B,B,B], n = 2                            ║
║                                                           ║
║  maxFreq = 3 (both A and B)                              ║
║  Frames: (maxFreq - 1) frames of size (n+1)             ║
║                                                           ║
║  Frame 1: [A] [B] [_]     ← size n+1 = 3               ║
║  Frame 2: [A] [B] [_]                                    ║
║  Frame 3: [A] [B]          ← last frame (just the maxes)║
║                                                           ║
║  Total = (maxFreq - 1) * (n + 1) + countMax             ║
║        = (3 - 1) * 3 + 2 = 8                            ║
║                                                           ║
║  BUT if tasks overflow frames, answer = tasks.size()     ║
╚════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Math / Greedy — O(N) ⭐ OPTIMAL

```cpp
int leastInterval(vector<char>& tasks, int n) {
    vector<int> freq(26, 0);
    for (char t : tasks) freq[t - 'A']++;
    
    int maxFreq = *max_element(freq.begin(), freq.end());
    int countMax = count(freq.begin(), freq.end(), maxFreq);
    
    // Formula: (maxFreq - 1) * (n + 1) + countMax
    // But never less than total tasks (when no idle needed)
    int result = (maxFreq - 1) * (n + 1) + countMax;
    return max(result, (int)tasks.size());
}
```

| Time | Space |
|------|-------|
| O(N) | O(1) — 26 chars |

---

## Approach 2 — Max-Heap + Queue (Simulation) — O(N log 26)

**Intuition:** Simulate round-robin. Always pick the task with highest remaining count. Use cooldown queue to track when tasks become available.

```cpp
int leastInterval(vector<char>& tasks, int n) {
    vector<int> freq(26, 0);
    for (char t : tasks) freq[t - 'A']++;
    
    priority_queue<int> maxHeap;  // Max counts
    for (int f : freq) if (f > 0) maxHeap.push(f);
    
    queue<pair<int,int>> cooldown;  // {remaining_count, available_at_time}
    int time = 0;
    
    while (!maxHeap.empty() || !cooldown.empty()) {
        time++;
        
        if (!maxHeap.empty()) {
            int cnt = maxHeap.top() - 1;  // Execute one instance
            maxHeap.pop();
            if (cnt > 0) cooldown.push({cnt, time + n});  // Cooldown until time + n
        }
        
        // Check if front of cooldown is ready
        if (!cooldown.empty() && cooldown.front().second == time) {
            maxHeap.push(cooldown.front().first);
            cooldown.pop();
        }
    }
    
    return time;
}
```

| Time | Space |
|------|-------|
| O(N * 26) or O(N) | O(26) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Math/Greedy | O(N) | O(1) | Formula-based ⭐ |
| Heap Simulation | O(N) | O(1) | Demonstrates logic clearly |

---

## Similar Problems
- [Rearrange String K Distance Apart (LC #358)](https://leetcode.com/problems/rearrange-string-k-distance-apart/)
- [Reorganize String (LC #767)](https://leetcode.com/problems/reorganize-string/)
