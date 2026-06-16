# Candy — LC #135

**Pattern:** Two-pass Greedy  
**Difficulty:** Hard  
**Companies:** Amazon, Google  
**Link:** [LeetCode #135](https://leetcode.com/problems/candy/)

---

## Problem Statement

`n` children in a line with ratings. Distribute candies so: each child gets ≥1, children with higher rating than neighbors get more. Return minimum total candies.

### Examples

```
Input: ratings = [1,0,2]   Output: 5  (candies: [2,1,2])
Input: ratings = [1,2,2]   Output: 4  (candies: [1,2,1])
```

---

## 🔑 Hook
> "Two-pass: left→right (satisfy left neighbor constraint), right→left (satisfy right neighbor). Take max of both passes."

---

## Approach 1 — Brute Force (Iterate until stable) — O(N²)

Keep adjusting until no violations. Multiple passes.

---

## Approach 2 — Two-pass Greedy — O(N) ⭐ OPTIMAL

```cpp
int candy(vector<int>& ratings) {
    int n = ratings.size();
    vector<int> candies(n, 1);  // Everyone gets at least 1
    
    // Left → Right: if rating higher than left neighbor, give more
    for (int i = 1; i < n; i++) {
        if (ratings[i] > ratings[i-1])
            candies[i] = candies[i-1] + 1;
    }
    
    // Right → Left: if rating higher than right neighbor, ensure more
    for (int i = n - 2; i >= 0; i--) {
        if (ratings[i] > ratings[i+1])
            candies[i] = max(candies[i], candies[i+1] + 1);
    }
    
    return accumulate(candies.begin(), candies.end(), 0);
}
```

```
ratings:  [1, 2, 87, 87, 87, 2, 1]
L→R pass: [1, 2, 3,  1,  1,  1, 1]
R→L pass: [1, 2, 3,  1,  3,  2, 1]  (max of both)
Total = 13
```

| Time | Space |
|------|-------|
| O(N) | O(N) |

---

## Approach 3 — Single Pass O(1) Space — O(N)

Track ascending/descending slopes. More complex but O(1) extra space.

```cpp
int candy(vector<int>& ratings) {
    int n = ratings.size(), total = 1;
    int up = 0, down = 0, peak = 0;
    
    for (int i = 1; i < n; i++) {
        if (ratings[i] > ratings[i-1]) {
            up++; down = 0; peak = up;
            total += up + 1;
        } else if (ratings[i] < ratings[i-1]) {
            up = 0; down++;
            total += down + (down > peak ? 1 : 0);
        } else {
            up = 0; down = 0; peak = 0;
            total += 1;
        }
    }
    return total;
}
```

| Time | Space |
|------|-------|
| O(N) | O(1) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute force | O(N²) | O(N) | Repeat until stable |
| Two-pass | O(N) | O(N) | Clean and intuitive |
| Slope counting | O(N) | O(1) | Harder to understand |

## Related Patterns
- [Greedy General](../../Patterns/36_Greedy_General.md)
