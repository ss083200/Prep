# Minimum Platforms — GFG

**Pattern:** Sweep Line / Event-based  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [GeeksforGeeks](https://www.geeksforgeeks.org/problems/minimum-platforms-1587115620/1)

---

## Problem Statement

Given arrival and departure times of trains, find minimum platforms required so no train waits.

### Examples

```
Input: arr=[0900,0940,0950,1100,1500,1800], dep=[0910,1200,1120,1130,1900,2000]
Output: 3
```

---

## 🔑 Hook
> "Sort arrivals and departures separately. Two pointers: if next event is arrival, increment platforms; if departure, decrement. Track max."

---

## Approach 1 — Brute Force — O(N²)

For each train, count overlapping trains.

---

## Approach 2 — Sort + Two Pointers (Sweep Line) — O(N log N) ⭐

```cpp
int findPlatform(vector<int>& arr, vector<int>& dep, int n) {
    sort(arr.begin(), arr.end());
    sort(dep.begin(), dep.end());
    
    int platforms = 0, maxPlatforms = 0;
    int i = 0, j = 0;
    
    while (i < n) {
        if (arr[i] <= dep[j]) {
            platforms++;  // Train arrives
            i++;
        } else {
            platforms--;  // Train departs
            j++;
        }
        maxPlatforms = max(maxPlatforms, platforms);
    }
    
    return maxPlatforms;
}
```

| Time | Space |
|------|-------|
| O(N log N) | O(1) extra |

---

## Approach 3 — Event Array (if times bounded) — O(N + T)

```cpp
// If times are bounded [0, 2359]
int findPlatform(vector<int>& arr, vector<int>& dep, int n) {
    vector<int> events(2360, 0);
    for (int i = 0; i < n; i++) {
        events[arr[i]]++;
        events[dep[i] + 1]--;
    }
    int maxP = 0, curr = 0;
    for (int i = 0; i < 2360; i++) {
        curr += events[i];
        maxP = max(maxP, curr);
    }
    return maxP;
}
```

---

## Complexity Summary

| Approach | Time | Space |
|----------|------|-------|
| Brute force | O(N²) | O(1) |
| Sort + 2ptr | O(N log N) | O(1) |
| Event array | O(N + T) | O(T) |

## Related Patterns
- [Greedy Interval Scheduling](../../Patterns/35_Greedy_Interval_Scheduling.md)
