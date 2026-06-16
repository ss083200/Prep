# Boats to Save People — LC #881

**Pattern:** Two Pointers (Opposite) + Greedy  
**Difficulty:** Medium  
**Companies:** Google, Amazon  
**Link:** [LeetCode #881](https://leetcode.com/problems/boats-to-save-people/)

---

## Problem Statement

You are given an array `people` where `people[i]` is the weight of the `i`th person, and an **infinite number of boats** where each boat can carry a maximum weight of `limit`. Each boat carries at most **two** people at the same time, provided the sum of the weight of those people is at most `limit`.

Return the **minimum** number of boats to carry every given person.

### Examples

**Example 1:**
```
Input: people = [1, 2], limit = 3
Output: 1
Explanation: 1 boat (1, 2).
```

**Example 2:**
```
Input: people = [3, 2, 2, 1], limit = 3
Output: 3
Explanation: 3 boats (1, 2), (2), (3).
```

**Example 3:**
```
Input: people = [3, 5, 3, 4], limit = 5
Output: 4
Explanation: 4 boats (3), (5), (3), (4). No one can pair up.
```

### Constraints
- `1 <= people.length <= 5 × 10⁴`
- `1 <= people[i] <= limit <= 3 × 10⁴`

---

## Intuition

**Greedy insight:** To minimize boats, maximize pairings. The best strategy is to try pairing the lightest and heaviest remaining person:
- If they fit together → pair them (saves a boat).
- If they don't fit → the heaviest person must ride alone.

Sort the array, then use two pointers from both ends.

**Why this greedy works:** If the lightest person can't pair with the heaviest, then the heaviest can't pair with *anyone* (since everyone else is ≥ lightest). So heaviest must go alone. If they can pair, it's optimal to use the lightest as the partner (saves the lightest for "free" — any heavier partner for the lightest person would waste more capacity).

---

## Optimal — O(N log N) time

```cpp
int numRescueBoats(vector<int>& people, int limit) {
    sort(people.begin(), people.end());
    int l = 0, r = people.size() - 1, boats = 0;
    while (l <= r) {
        if (people[l] + people[r] <= limit) l++;  // pair lightest with heaviest
        r--;    // heaviest always takes a boat
        boats++;
    }
    return boats;
}
```

### Dry Run
```
people = [3, 2, 2, 1], limit = 3
After sort: [1, 2, 2, 3]
l=0, r=3

people[0]+people[3] = 1+3 = 4 > 3 → can't pair. r--, boats=1. [l=0, r=2]
people[0]+people[2] = 1+2 = 3 <= 3 → pair! l++, r--, boats=2. [l=1, r=1]
people[1]+people[1] = 2+2 = 4 > 3 → can't pair. r--, boats=3. [l=1, r=0]
l > r → done.

Total boats = 3 ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(N log N) | O(1) extra |

---

## Similar Problems
- Two Sum (sorted array variant)
- Assign Cookies (LC #455)

---

## Related Patterns
- [Two Pointers](../../Patterns/01_Two_Pointers.md)
- [Greedy (General)](../../Patterns/36_Greedy_General.md)
