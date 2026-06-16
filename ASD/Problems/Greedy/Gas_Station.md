# Gas Station — LC #134

**Pattern:** Greedy (Circular)  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #134](https://leetcode.com/problems/gas-station/)

---

## Problem Statement

`n` gas stations in a circle. Station `i` has `gas[i]` fuel and costs `cost[i]` to reach next. Find starting station to complete the circuit, or -1 if impossible.

### Examples

```
Input: gas=[1,2,3,4,5], cost=[3,4,5,1,2]   Output: 3
Input: gas=[2,3,4], cost=[3,4,3]            Output: -1
```

---

## 🔑 Hook
> "If total gas ≥ total cost, solution exists. Start from the station AFTER where running sum hits minimum (that's where deficit is largest, so starting there avoids it)."

---

## Approach 1 — Brute Force — O(N²)

Try each station as start, simulate circuit.

```cpp
int canCompleteCircuit(vector<int>& gas, vector<int>& cost) {
    int n = gas.size();
    for (int start = 0; start < n; start++) {
        int tank = 0;
        bool valid = true;
        for (int j = 0; j < n; j++) {
            int idx = (start + j) % n;
            tank += gas[idx] - cost[idx];
            if (tank < 0) { valid = false; break; }
        }
        if (valid) return start;
    }
    return -1;
}
```

| Time | Space |
|------|-------|
| O(N²) | O(1) |

---

## Approach 2 — Greedy (Single Pass) — O(N) ⭐ OPTIMAL

**Key insights:**
1. If `sum(gas) < sum(cost)` → impossible
2. If tank goes negative at station i when starting from `start`, then no station between `start` and `i` can work → reset start to `i+1`

```cpp
int canCompleteCircuit(vector<int>& gas, vector<int>& cost) {
    int totalSurplus = 0;   // Total gas - total cost
    int currentTank = 0;    // Running tank from current start
    int start = 0;          // Candidate starting station
    
    for (int i = 0; i < gas.size(); i++) {
        int diff = gas[i] - cost[i];
        totalSurplus += diff;
        currentTank += diff;
        
        if (currentTank < 0) {
            // Can't reach i+1 from current start
            // Reset: try starting from i+1
            start = i + 1;
            currentTank = 0;
        }
    }
    
    // If total surplus >= 0, solution exists and it's 'start'
    return totalSurplus >= 0 ? start : -1;
}
```

| Time | Space |
|------|-------|
| O(N) | O(1) |

---

## Visual Dry Run — gas=[1,2,3,4,5], cost=[3,4,5,1,2]

```
diff = [-2, -2, -2, 3, 3]  (gas[i] - cost[i])
totalSurplus = 0 (sum of diff = 0 ≥ 0, so answer exists)

i=0: currentTank=-2 < 0 → start=1, reset=0
i=1: currentTank=-2 < 0 → start=2, reset=0
i=2: currentTank=-2 < 0 → start=3, reset=0
i=3: currentTank=3 ≥ 0 → continue
i=4: currentTank=6 ≥ 0 → continue

Answer: start=3 ✓
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute force | O(N²) | O(1) | Try all starts |
| Greedy | O(N) | O(1) | Reset on deficit |

---

## Similar Problems
- [Circular Array Loop (LC #457)](https://leetcode.com/problems/circular-array-loop/)

## Related Patterns
- [Greedy General](../../Patterns/36_Greedy_General.md)
