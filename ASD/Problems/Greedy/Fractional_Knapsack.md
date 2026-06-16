# Fractional Knapsack — GFG

**Pattern:** Greedy (Value/Weight Ratio)  
**Difficulty:** Medium  
**Companies:** Amazon  
**Link:** [GeeksforGeeks](https://www.geeksforgeeks.org/problems/fractional-knapsack-1587115620/1)

---

## Problem Statement

Given weights and values of N items, and knapsack capacity W, maximize total value. You CAN take fractions of items.

### Examples

```
Input: W=50, items=[(60,10),(100,20),(120,30)]  (value,weight)
Output: 240.0  (take full item1 + full item2 + 2/3 of item3)
```

---

## 🔑 Hook
> "Sort by value/weight ratio descending. Take items greedily — full items first, then fraction of next. Unlike 0/1 knapsack, greedy works here because fractions are allowed."

---

## Approach 1 — Brute Force — O(2^N)

Try all subsets (doesn't even handle fractions well).

---

## Approach 2 — Greedy by Ratio — O(N log N) ⭐ OPTIMAL

```cpp
double fractionalKnapsack(int W, vector<pair<int,int>>& items) {
    // Sort by value/weight ratio descending
    sort(items.begin(), items.end(), [](auto& a, auto& b) {
        return (double)a.first / a.second > (double)b.first / b.second;
    });
    
    double totalValue = 0;
    int remaining = W;
    
    for (auto& [value, weight] : items) {
        if (weight <= remaining) {
            // Take full item
            totalValue += value;
            remaining -= weight;
        } else {
            // Take fraction
            totalValue += (double)value * remaining / weight;
            break;  // Knapsack full
        }
    }
    
    return totalValue;
}
```

| Time | Space |
|------|-------|
| O(N log N) | O(1) extra |

---

## Why Greedy Works

Fractional knapsack has the greedy-choice property: taking the item with highest value/weight ratio first is always optimal. Proof by exchange: any other choice can be improved by swapping in more of the highest-ratio item.

**Contrast with 0/1 Knapsack:** Can't take fractions → greedy fails → need DP.

---

## Complexity Summary

| Approach | Time | Space |
|----------|------|-------|
| Brute force | O(2^N) | O(N) |
| Greedy | O(N log N) | O(1) |

## Related Patterns
- [Greedy General](../../Patterns/36_Greedy_General.md)
- [Knapsack 0/1 (DP)](../../Patterns/45_DP_01_Knapsack.md)
