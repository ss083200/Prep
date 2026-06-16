# Design Hit Counter — LC #362

**Pattern:** Queue / Circular Buffer  
**Difficulty:** Medium  
**Companies:** Google, Amazon  
**Link:** [LeetCode #362](https://leetcode.com/problems/design-hit-counter/)

---

## Problem Statement

Design a hit counter that counts hits in the past 5 minutes (300 seconds). Calls may come out of order.

---

## 🔑 Hook
> "Queue of timestamps: on getHits, pop expired (> 300s ago). Or use circular buffer of size 300 with timestamps."

---

## Approach 1 — Queue — O(1) amortized hit, O(N) getHits worst

```cpp
class HitCounter {
    queue<int> hits;
public:
    void hit(int timestamp) {
        hits.push(timestamp);
    }
    
    int getHits(int timestamp) {
        while (!hits.empty() && hits.front() <= timestamp - 300)
            hits.pop();
        return hits.size();
    }
};
```

| Time | Space |
|------|-------|
| hit: O(1), getHits: O(N) worst | O(N) |

---

## Approach 2 — Circular Buffer — O(1) all ops ⭐

```cpp
class HitCounter {
    vector<int> times, counts;
public:
    HitCounter() : times(300, 0), counts(300, 0) {}
    
    void hit(int timestamp) {
        int idx = timestamp % 300;
        if (times[idx] != timestamp) {
            times[idx] = timestamp;  // New time slot
            counts[idx] = 1;
        } else {
            counts[idx]++;  // Same second, multiple hits
        }
    }
    
    int getHits(int timestamp) {
        int total = 0;
        for (int i = 0; i < 300; i++) {
            if (timestamp - times[i] < 300)
                total += counts[i];
        }
        return total;
    }
};
```

| Time | Space |
|------|-------|
| hit: O(1), getHits: O(300) = O(1) | O(300) = O(1) |

---

## Complexity Summary

| Approach | hit | getHits | Space |
|----------|-----|---------|-------|
| Queue | O(1) | O(N) | O(N) |
| Circular buffer | O(1) | O(1) | O(1) |

## Related Patterns
- [Design](../../Patterns/30_Design.md)
